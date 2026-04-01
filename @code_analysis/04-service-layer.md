# 服务层技术分析

## 概述
服务层是 Claude Code 的业务逻辑层，提供各种核心服务，包括 API 通信、上下文压缩、工具执行、遥测等功能。

## 核心服务模块

### 1. API 服务 (src/services/api/)
#### claude.ts - Claude API 客户端
主要功能：
- **流式 API 调用**：处理 Claude API 的 HTTP 流式响应
- **错误分类**：将 API 错误分为可重试和不可重试类型
- **重试逻辑**：实现指数退避重试机制

**关键技术**：
```typescript
class ClaudeAPIClient {
  async sendMessage(
    messages: Message[],
    tools: Tool[],
    options: APIOptions
  ): AsyncGenerator<APIEvent> {
    // 1. 准备请求
    const request = this.prepareRequest(messages, tools, options);
    
    // 2. 执行带重试的请求
    for (let attempt = 1; attempt <= maxAttempts; attempt++) {
      try {
        const response = await fetch(request);
        yield* this.processStream(response);
        return;
      } catch (error) {
        if (!this.shouldRetry(error) || attempt === maxAttempts) {
          throw error;
        }
        await this.delay(this.calculateBackoff(attempt));
      }
    }
  }
}
```

#### errors.ts - 错误分类
将 API 错误分为不同类型：
- **可重试错误**：速率限制、临时网络故障
- **不可重试错误**：权限问题、无效请求
- **上下文错误**：令牌超限、提示过长

#### withRetry.ts - 重试逻辑
实现智能重试策略：
```typescript
async function withRetry<T>(
  operation: () => Promise<T>,
  options: RetryOptions
): Promise<T> {
  let lastError: Error;
  
  for (let attempt = 0; attempt <= options.maxRetries; attempt++) {
    try {
      return await operation();
    } catch (error) {
      lastError = error;
      
      if (!isRetryableError(error) || attempt === options.maxRetries) {
        break;
      }
      
      const delay = calculateBackoff(attempt, options);
      await sleep(delay);
    }
  }
  
  throw lastError;
}
```

#### bootstrap.ts - 引导数据获取
获取应用启动所需的初始数据：
- 用户配置
- 功能标记
- 远程设置

#### filesApi.ts - 文件 API 服务
处理文件上传和下载：
- **文件解析**：解析文件规范
- **下载管理**：并行下载和多部分下载
- **进度跟踪**：实时下载进度

### 2. 压缩服务 (src/services/compact/)
#### autoCompact.ts - 自动压缩
监控上下文令牌使用情况，自动触发压缩：
```typescript
interface AutoCompactTrackingState {
  tokenCount: number;
  lastCompactTime: number;
  compactCount: number;
  warningState: TokenWarningState;
}

function calculateTokenWarningState(
  tokenCount: number,
  limit: number
): TokenWarningState {
  const percentage = (tokenCount / limit) * 100;
  
  if (percentage >= 90) return TokenWarningState.Critical;
  if (percentage >= 75) return TokenWarningState.Warning;
  if (percentage >= 50) return TokenWarningState.Info;
  return TokenWarningState.Normal;
}
```

#### compact.ts - 压缩执行
执行实际的上下文压缩：
```typescript
async function buildPostCompactMessages(
  messages: Message[],
  compactBoundary: CompactBoundaryMessage
): Promise<Message[]> {
  // 1. 获取压缩边界后的消息
  const { older, recent } = getMessagesAfterCompactBoundary(messages);
  
  // 2. 压缩旧消息
  const compactedSummary = await compactMessages(older);
  
  // 3. 构建新消息数组
  return [
    ...compactedSummary,
    compactBoundary,
    ...recent
  ];
}
```

#### reactiveCompact.ts - 响应式压缩（功能标记）
更智能的压缩策略，考虑消息相关性。

#### snipCompact.ts - 片段压缩（功能标记）
移除僵尸消息和过时标记。

### 3. MCP 服务 (src/services/mcp/)
#### MCP 连接管理
管理 MCP 服务器连接的生命周期：
```typescript
class MCPConnectionManager {
  private connections: Map<string, MCPServerConnection> = new Map();
  
  async connect(config: McpServerConfig): Promise<MCPServerConnection> {
    const connection = await this.createConnection(config);
    this.connections.set(config.id, connection);
    
    // 初始化连接
    await connection.initialize();
    
    // 列出工具
    const tools = await connection.listTools();
    this.registerTools(tools, config.id);
    
    return connection;
  }
}
```

#### 服务器发现
从设置中读取 MCP 服务器配置：
- **stdio**：生成子进程
- **sse**：HTTP EventSource
- **http**：可流式 HTTP
- **ws**：WebSocket
- **sdk**：进程内传输

#### 工具注册
将 MCP 工具注册到 Claude Code：
```typescript
function registerMcpTool(
  tool: McpToolDefinition,
  serverId: string
): Tool<any, any, any> {
  return buildTool({
    name: `mcp__${serverId}__${tool.name}`,
    description: tool.description,
    schema: tool.inputSchema,
    
    async call(input: any): Promise<any> {
      const connection = getConnection(serverId);
      return await connection.callTool(tool.name, input);
    }
  });
}
```

#### officialRegistry.ts - 官方注册表
预取官方 MCP 服务器的 URL 配置。

#### types.ts - 类型定义
定义 MCP 相关的类型接口。

### 4. 工具执行服务 (src/services/tools/)
#### StreamingToolExecutor.ts - 流式工具执行器
并行执行工具并流式返回结果：
```typescript
class StreamingToolExecutor {
  async *execute(
    toolUses: ToolUse[],
    context: ToolExecutionContext
  ): AsyncGenerator<ToolResultEvent> {
    // 1. 按并发安全性分区
    const { concurrentSafe, serial } = this.partitionByConcurrency(toolUses);
    
    // 2. 开始并行执行
    const concurrentPromises = concurrentSafe.map(
      toolUse => this.executeSingleWithStreaming(toolUse, context)
    );
    
    // 3. 流式产出结果
    for (const promise of concurrentPromises) {
      for await (const event of promise) {
        yield event;
      }
    }
    
    // 4. 串行执行
    for (const toolUse of serial) {
      for await (const event of this.executeSingleWithStreaming(toolUse, context)) {
        yield event;
      }
    }
  }
}
```

#### toolOrchestration.ts - 工具编排
管理工具执行的编排逻辑：
- **依赖分析**：确定工具执行顺序
- **资源分配**：分配系统资源
- **进度跟踪**：监控执行进度

### 5. 遥测服务 (src/services/analytics/)
#### growthbook.ts - 功能标记管理
集成 GrowthBook 进行功能标记管理：
```typescript
class GrowthBookManager {
  private growthbook: GrowthBook | null = null;
  
  async initialize(userId: string): Promise<void> {
    this.growthbook = new GrowthBook({
      apiHost: 'https://cdn.growthbook.io',
      clientKey: process.env.GROWTHBOOK_CLIENT_KEY,
      trackingCallback: (experiment, result) => {
        this.logExperimentAssignment(experiment, result);
      }
    });
    
    await this.growthbook.loadFeatures();
    this.growthbook.setAttributes({ userId, environment: process.env.NODE_ENV });
  }
  
  isFeatureEnabled(featureKey: string): boolean {
    return this.growthbook?.isOn(featureKey) ?? false;
  }
}
```

#### 遥测收集
收集和分析使用数据：
- **事件跟踪**：用户操作和系统事件
- **性能指标**：API 延迟、工具执行时间
- **错误报告**：崩溃和异常信息

#### 隐私保护
实施隐私保护措施：
- **匿名化**：移除个人身份信息
- **数据最小化**：仅收集必要数据
- **用户控制**：提供数据控制选项

### 6. 插件服务 (src/services/plugins/)
#### 插件加载器
动态加载和管理插件：
```typescript
class PluginLoader {
  private plugins: Map<string, Plugin> = new Map();
  
  async loadPlugin(path: string): Promise<Plugin> {
    // 1. 验证插件
    await this.validatePlugin(path);
    
    // 2. 加载模块
    const module = await import(path);
    
    // 3. 初始化插件
    const plugin = module.default;
    await plugin.init?.(this.createPluginContext());
    
    // 4. 注册插件
    this.plugins.set(plugin.name, plugin);
    this.registerPluginTools(plugin);
    
    return plugin;
  }
}
```

#### 插件生命周期管理
管理插件的加载、初始化和卸载。

### 7. 设置同步服务 (src/services/settingsSync/)
#### 跨设备同步
同步设置和状态跨设备：
- **冲突解决**：处理设置冲突
- **增量同步**：仅同步更改
- **离线支持**：离线时缓存更改

#### 设置验证
验证设置的完整性和安全性。

## 服务架构模式

### 1. 依赖注入模式
```typescript
class ServiceContainer {
  private services: Map<Function, any> = new Map();
  
  register<T>(serviceClass: new (...args: any[]) => T, instance: T): void {
    this.services.set(serviceClass, instance);
  }
  
  get<T>(serviceClass: new (...args: any[]) => T): T {
    const instance = this.services.get(serviceClass);
    if (!instance) {
      throw new Error(`Service ${serviceClass.name} not registered`);
    }
    return instance;
  }
}

// 使用示例
const container = new ServiceContainer();
container.register(ClaudeAPIClient, new ClaudeAPIClient(config));
container.register(MCPConnectionManager, new MCPConnectionManager());

const apiClient = container.get(ClaudeAPIClient);
```

### 2. 观察者模式
```typescript
class ServiceEventEmitter {
  private listeners: Map<string, Set<EventListener>> = new Map();
  
  emit(event: string, data?: any): void {
    const listeners = this.listeners.get(event);
    if (listeners) {
      listeners.forEach(listener => listener(data));
    }
  }
  
  on(event: string, listener: EventListener): () => void {
    if (!this.listeners.has(event)) {
      this.listeners.set(event, new Set());
    }
    this.listeners.get(event)!.add(listener);
    
    return () => this.off(event, listener);
  }
  
  off(event: string, listener: EventListener): void {
    const listeners = this.listeners.get(event);
    if (listeners) {
      listeners.delete(listener);
    }
  }
}
```

### 3. 工厂模式
```typescript
class ServiceFactory {
  static createService<T extends Service>(
    serviceType: ServiceType,
    config: ServiceConfig
  ): T {
    switch (serviceType) {
      case ServiceType.API:
        return new ClaudeAPIClient(config) as T;
      case ServiceType.MCP:
        return new MCPConnectionManager(config) as T;
      case ServiceType.Analytics:
        return new AnalyticsService(config) as T;
      default:
        throw new Error(`Unknown service type: ${serviceType}`);
    }
  }
}
```

### 4. 策略模式
```typescript
interface CompressionStrategy {
  compress(messages: Message[]): Promise<Message[]>;
  shouldCompress(tokenCount: number): boolean;
}

class AutoCompressionStrategy implements CompressionStrategy {
  async compress(messages: Message[]): Promise<Message[]> {
    // 自动压缩实现
  }
  
  shouldCompress(tokenCount: number): boolean {
    return tokenCount > AUTO_COMPACT_THRESHOLD;
  }
}

class ManualCompressionStrategy implements CompressionStrategy {
  async compress(messages: Message[]): Promise<Message[]> {
    // 手动压缩实现
  }
  
  shouldCompress(tokenCount: number): boolean {
    return false; // 总是返回 false，因为这是手动策略
  }
}
```

## 服务生命周期管理

### 1. 初始化阶段
```typescript
class ServiceInitializer {
  async initializeServices(): Promise<void> {
    const services = [
      this.initializeAPIService(),
      this.initializeMCPService(),
      this.initializeAnalyticsService(),
      this.initializePluginService(),
    ];
    
    // 并行初始化
    await Promise.all(services);
    
    // 验证初始化状态
    await this.validateServices();
  }
  
  private async initializeAPIService(): Promise<void> {
    this.apiService = new ClaudeAPIClient();
    await this.apiService.initialize();
  }
}
```

### 2. 运行阶段
```typescript
class ServiceRuntime {
  private isRunning = false;
  
  async start(): Promise<void> {
    if (this.isRunning) {
      return;
    }
    
    this.isRunning = true;
    
    // 启动所有服务
    await this.startBackgroundServices();
    await this.startEventListeners();
    await this.startHealthChecks();
  }
  
  async stop(): Promise<void> {
    if (!this.isRunning) {
      return;
    }
    
    this.isRunning = false;
    
    // 优雅停止服务
    await this.stopEventListeners();
    await this.stopBackgroundServices();
    await this.cleanupResources();
  }
}
```

### 3. 清理阶段
```typescript
class ServiceCleanup {
  async cleanup(): Promise<void> {
    // 清理连接
    await this.cleanupConnections();
    
    // 清理缓存
    await this.cleanupCaches();
    
    // 清理临时文件
    await this.cleanupTempFiles();
    
    // 关闭日志
    await this.closeLogs();
  }
}
```

## 错误处理与恢复

### 1. 服务错误分类
```typescript
enum ServiceErrorType {
  InitializationFailed = 'initialization_failed',
  ConnectionLost = 'connection_lost',
  ResourceExhausted = 'resource_exhausted',
  ConfigurationError = 'configuration_error',
  DependencyFailed = 'dependency_failed',
}
```

### 2. 错误恢复策略
```typescript
class ServiceErrorRecovery {
  async recoverFromError(
    error: ServiceError,
    service: Service
  ): Promise<RecoveryResult> {
    switch (error.type) {
      case ServiceErrorType.ConnectionLost:
        return await this.recoverConnection(service);
        
      case ServiceErrorType.ResourceExhausted:
        return await this.recoverResources(service);
        
      case ServiceErrorType.ConfigurationError:
        return await this.recoverConfiguration(service);
        
      default:
        return { success: false, requiresRestart: true };
    }
  }
  
  private async recoverConnection(service: Service): Promise<RecoveryResult> {
    try {
      await service.reconnect();
      return { success: true, requiresRestart: false };
    } catch (reconnectError) {
      return { success: false, requiresRestart: true };
    }
  }
}
```

### 3. 熔断器模式
```typescript
class CircuitBreaker {
  private state: CircuitState = CircuitState.Closed;
  private failureCount = 0;
  private lastFailureTime: number | null = null;
  
  async execute<T>(operation: () => Promise<T>): Promise<T> {
    if (this.state === CircuitState.Open) {
      if (this.shouldTryReset()) {
        this.state = CircuitState.HalfOpen;
      } else {
        throw new CircuitBreakerOpenError();
      }
    }
    
    try {
      const result = await operation();
      this.onSuccess();
      return result;
    } catch (error) {
      this.onFailure();
      throw error;
    }
  }
  
  private onSuccess(): void {
    this.failureCount = 0;
    this.state = CircuitState.Closed;
  }
  
  private onFailure(): void {
    this.failureCount++;
    this.lastFailureTime = Date.now();
    
    if (this.failureCount >= FAILURE_THRESHOLD) {
      this.state = CircuitState.Open;
    }
  }
}
```

## 性能优化

### 1. 缓存策略
```typescript
class ServiceCache {
  private cache: Map<string, CacheEntry> = new Map();
  
  async getOrCompute<T>(
    key: string,
    compute: () => Promise<T>,
    options: CacheOptions
  ): Promise<T> {
    const entry = this.cache.get(key);
    
    if (entry && !this.isExpired(entry, options.ttl)) {
      return entry.value as T;
    }
    
    const value = await compute();
    this.cache.set(key, {
      value,
      timestamp: Date.now(),
      ttl: options.ttl
    });
    
    // 清理过期条目
    this.cleanupExpired();
    
    return value;
  }
}
```

### 2. 批量处理
```typescript
class BatchProcessor {
  private queue: Array<{ item: any, resolve: Function, reject: Function }> = [];
  private processing = false;
  private timer: NodeJS.Timeout | null = null;
  
  enqueue<T>(item: any): Promise<T> {
    return new Promise((resolve, reject) => {
      this.queue.push({ item, resolve, reject });
      
      if (!this.processing) {
        this.scheduleProcessing();
      }
    });
  }
  
  private scheduleProcessing(): void {
    if (this.timer) {
      clearTimeout(this.timer);
    }
    
    this.timer = setTimeout(() => {
      this.processBatch();
    }, BATCH_DELAY);
  }
  
  private async processBatch(): Promise<void> {
    if (this.processing || this.queue.length === 0) {
      return;
    }
    
    this.processing = true;
    
    try {
      const batch = this.queue.splice(0, BATCH_SIZE);
      const results = await this.processItems(batch.map(b => b.item));
      
      batch.forEach((b, i) => {
        b.resolve(results[i]);
      });
    } catch (error) {
      batch.forEach(b => {
        b.reject(error);
      });
    } finally {
      this.processing = false;
      
      if (this.queue.length > 0) {
        this.scheduleProcessing();
      }
    }
  }
}
```

### 3. 连接池
```typescript
class ConnectionPool {
  private pool: Array<Connection> = [];
  private waiting: Array<{ resolve: Function, reject: Function }> = [];
  
  async getConnection(): Promise<Connection> {
    // 尝试从池中获取可用连接
    const connection = this.pool.find(c => c.isIdle());
    if (connection) {
      connection.markAsBusy();
      return connection;
    }
    
    // 如果池未满，创建新连接
    if (this.pool.length < MAX_POOL_SIZE) {
      const newConnection = await this.createConnection();
      newConnection.markAsBusy();
      this.pool.push(newConnection);
      return newConnection;
    }
    
    // 等待可用连接
    return new Promise((resolve, reject) => {
      this.waiting.push({ resolve, reject });
    });
  }
  
  releaseConnection(connection: Connection): void {
    connection.markAsIdle();
    
    // 如果有等待的请求，分配连接
    if (this.waiting.length > 0) {
      const { resolve } = this.waiting.shift()!;
      connection.markAsBusy();
      resolve(connection);
    }
  }
}
```

## 监控与调试

### 1. 服务健康检查
```typescript
class ServiceHealthChecker {
  async checkHealth(): Promise<HealthStatus> {
    const checks = [
      this.checkAPIService(),
      this.checkMCPService(),
      this.checkDatabase(),
      this.checkMemory(),
    ];
    
    const results = await Promise.all(checks);
    
    return {
      status: results.every(r => r.healthy) ? 'healthy' : 'unhealthy',
      checks: results,
      timestamp: Date.now()
    };
  }
  
  private async checkAPIService(): Promise<HealthCheckResult> {
    try {
      const startTime = Date.now();
      await this.apiService.ping();
      const latency = Date.now() - startTime;
      
      return {
        name: 'api_service',
        healthy: true,
        latency,
        details: { version: this.apiService.getVersion() }
      };
    } catch (error) {
      return {
        name: 'api_service',
        healthy: false,
        error: error.message,
        details: { errorType: error.constructor.name }
      };
    }
  }
}
```

### 2. 性能监控
```typescript
class ServicePerformanceMonitor {
  private metrics: Map<string, PerformanceMetrics> = new Map();
  
  recordMetric(
    service: string,
    operation: string,
    duration: number,
    success: boolean
  ): void {
    const key = `${service}.${operation}`;
    let metric = this.metrics.get(key);
    
    if (!metric) {
      metric = {
        count: 0,
        totalDuration: 0,
        successes: 0,
        failures: 0,
        lastUpdated: Date.now()
      };
      this.metrics.set(key, metric);
    }
    
    metric.count++;
    metric.totalDuration += duration;
    
    if (success) {
      metric.successes++;
    } else {
      metric.failures++;
    }
    
    metric.lastUpdated = Date.now();
  }
  
  getMetrics(): PerformanceReport {
    const report: PerformanceReport = {
      services: {},
      overall: {
        totalOperations: 0,
        averageLatency: 0,
        successRate: 0
      }
    };
    
    let totalDuration = 0;
    let totalOperations = 0;
    let totalSuccesses = 0;
    
    for (const [key, metric] of this.metrics) {
      const [service, operation] = key.split('.');
      
      if (!report.services[service]) {
        report.services[service] = {};
      }
      
      report.services[service][operation] = {
        count: metric.count,
        averageDuration: metric.totalDuration / metric.count,
        successRate: metric.successes / metric.count
      };
      
      totalDuration += metric.totalDuration;
      totalOperations += metric.count;
      totalSuccesses += metric.successes;
    }
    
    report.overall.totalOperations = totalOperations;
    report.overall.averageLatency = totalDuration / totalOperations;
    report.overall.successRate = totalSuccesses / totalOperations;
    
    return report;
  }
}
```

### 3. 分布式追踪
```typescript
class DistributedTracer {
  private currentTrace: TraceContext | null = null;
  
  startTrace(operation: string): TraceContext {
    const traceId = generateTraceId();
    const spanId = generateSpanId();
    
    this.currentTrace = {
      traceId,
      spanId,
      operation,
      startTime: Date.now(),
      parentSpanId: this.currentTrace?.spanId,
      tags: {}
    };
    
    return this.currentTrace;
  }
  
  addTag(key: string, value: any): void {
    if (this.currentTrace) {
      this.currentTrace.tags[key] = value;
    }
  }
  
  endTrace(): TraceResult {
    if (!this.currentTrace) {
      throw new Error('No active trace');
    }
    
    const trace = this.currentTrace;
    trace.endTime = Date.now();
    trace.duration = trace.endTime - trace.startTime;
    
    // 发送追踪数据
    this.sendTrace(trace);
    
    this.currentTrace = trace.parentSpanId ? 
      this.findTraceBySpanId(trace.parentSpanId) : null;
    
    return trace;
  }
}
```

## 安全考虑

### 1. API 密钥管理
```typescript
class APIKeyManager {
  private keys: Map<string, APIKey> = new Map();
  
  async getKey(service: string): Promise<string> {
    let key = this.keys.get(service);
    
    if (!key || key.isExpired()) {
      key = await this.refreshKey(service);
      this.keys.set(service, key);
    }
    
    return key.value;
  }
  
  private async refreshKey(service: string): Promise<APIKey> {
    // 从安全存储获取密钥
    const value = await this.secureStorage.get(`api_key_${service}`);
    
    return {
      value,
      expiresAt: Date.now() + KEY_TTL,
      lastRefreshed: Date.now()
    };
  }
}
```

### 2. 请求签名
```typescript
class RequestSigner {
  async signRequest(
    method: string,
    url: string,
    body?: any,
    headers?: Record<string, string>
  ): Promise<Record<string, string>> {
    const timestamp = Date.now().toString();
    const nonce = generateNonce();
    const bodyHash = await this.hashBody(body);
    
    const stringToSign = [
      method,
      url,
      timestamp,
      nonce,
      bodyHash
    ].join('\n');
    
    const signature = await this.signString(stringToSign);
    
    return {
      ...headers,
      'X-Timestamp': timestamp,
      'X-Nonce': nonce,
      'X-Body-Hash': bodyHash,
      'X-Signature': signature
    };
  }
}
```

### 3. 速率限制
```typescript
class RateLimiter {
  private requests: Map<string, number[]> = new Map();
  
  async checkLimit(key: string, limit: number, windowMs: number): Promise<boolean> {
    const now = Date.now();
    const windowStart = now - windowMs;
    
    let requests = this.requests.get(key) || [];
    
    // 清理旧请求
    requests = requests.filter(time => time > windowStart);
    
    if (requests.length >= limit) {
      return false;
    }
    
    requests.push(now);
    this.requests.set(key, requests);
    
    return true;
  }
  
  async waitForLimit(
    key: string,
    limit: number,
    windowMs: number
  ): Promise<void> {
    while (!await this.checkLimit(key, limit, windowMs)) {
      const nextAvailable = this.getNextAvailableTime(key, limit, windowMs);
      const waitTime = nextAvailable - Date.now();
      
      if (waitTime > 0) {
        await sleep(waitTime);
      }
    }
  }
}
```

## 可扩展性设计

### 1. 服务插件系统
```typescript
interface ServicePlugin {
  name: string;
  version: string;
  
  // 生命周期钩子
  onInitialize?(container: ServiceContainer): Promise<void>;
  onStart?(): Promise<void>;
  onStop?(): Promise<void>;
  
  // 服务扩展
  extendAPIService?(apiService: ClaudeAPIClient): Promise<void>;
  extendMCPService?(mcpService: MCPConnectionManager): Promise<void>;
  
  // 配置扩展
  getConfigSchema?(): JSONSchema;
}
```

### 2. 配置驱动服务
```typescript
class ConfigDrivenService {
  private config: ServiceConfig;
  private adapters: Map<string, ServiceAdapter> = new Map();
  
  constructor(config: ServiceConfig) {
    this.config = config;
    this.loadAdapters();
  }
  
  private loadAdapters(): void {
    for (const [key, adapterConfig] of Object.entries(this.config.adapters)) {
      const adapterClass = this.getAdapterClass(adapterConfig.type);
      const adapter = new adapterClass(adapterConfig);
      this.adapters.set(key, adapter);
    }
  }
  
  async execute(operation: string, input: any): Promise<any> {
    const adapter = this.adapters.get(operation);
    if (!adapter) {
      throw new Error(`No adapter found for operation: ${operation}`);
    }
    
    return await adapter.execute(input);
  }
}
```

### 3. 服务组合
```typescript
class CompositeService implements Service {
  constructor(private services: Service[]) {}
  
  async initialize(): Promise<void> {
    await Promise.all(this.services.map(s => s.initialize()));
  }
  
  async start(): Promise<void> {
    await Promise.all(this.services.map(s => s.start()));
  }
  
  async stop(): Promise<void> {
    // 逆序停止服务
    for (let i = this.services.length - 1; i >= 0; i--) {
      await this.services[i].stop();
    }
  }
  
  async execute(operation: string, input: any): Promise<any> {
    // 找到能处理此操作的服务
    for (const service of this.services) {
      if (service.canHandle(operation)) {
        return await service.execute(operation, input);
      }
    }
    
    throw new Error(`No service can handle operation: ${operation}`);
  }
}
```

## 总结
服务层是 Claude Code 的核心业务逻辑层，通过精心设计的架构模式和全面的功能实现，提供了可靠、高效且可扩展的服务基础设施。无论是 API 通信、上下文管理还是工具执行，服务层都展示了生产级软件系统的专业性和成熟度。
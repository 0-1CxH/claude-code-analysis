# 实用工具分析 (Utilities Analysis)

## 1. 工具库架构概览

Claude Code 的实用工具系统位于 `/src/utils/` 目录，包含331个工具文件，采用 **功能模块化 + 分层架构 + 性能优化** 的设计理念。工具系统是整个代码库的基础设施，提供跨模块的通用能力。

### 1.1 工具分类体系

```
/src/utils/
├── **文件操作工具** (file/*.ts)       - 文件系统抽象和操作
├── **字符串处理工具** (string/*.ts)   - 文本处理和解析
├── **数据结构工具** (data/*.ts)       - 集合、映射、队列操作
├── **异步处理工具** (async/*.ts)      - Promise、流、并发控制
├── **性能工具** (performance/*.ts)    - 性能监控和优化
├── **错误处理工具** (error/*.ts)      - 异常捕获和恢复
├── **类型工具** (types/*.ts)          - TypeScript类型辅助
├── **配置管理工具** (config/*.ts)     - 配置读取和验证
├── **网络工具** (network/*.ts)        - HTTP、WebSocket操作
├── **加密安全工具** (crypto/*.ts)     - 加密、哈希、安全操作
├── **日期时间工具** (datetime/*.ts)   - 时间处理和格式化
├── **数学工具** (math/*.ts)           - 数值计算和统计
└── **平台工具** (platform/*.ts)       - 平台特定适配
```

## 2. 核心工具设计模式

### 2.1 函数式工具设计

工具系统采用 **纯函数 + 柯里化 + 组合** 的函数式编程范式：

```typescript
// 纯函数工具
export function pureFunction<T, R>(input: T): R {
  // 无副作用，确定性的输出
  return transform(input);
}

// 柯里化工具
export function curriedFunction(a: string) {
  return (b: number) => {
    return (c: boolean) => {
      return `${a}-${b}-${c}`;
    };
  };
}

// 函数组合
export function compose<A, B, C>(
  f: (b: B) => C,
  g: (a: A) => B
): (a: A) => C {
  return (a: A) => f(g(a));
}

// 管道操作
export function pipe<A, B, C>(
  value: A,
  f: (a: A) => B,
  g: (b: B) => C
): C {
  return g(f(value));
}
```

### 2.2 工具缓存策略

```typescript
// 记忆化函数
export function memoize<T extends (...args: any[]) => any>(
  fn: T,
  resolver?: (...args: Parameters<T>) => any
): T {
  const cache = new Map<string, ReturnType<T>>();
  
  return ((...args: Parameters<T>) => {
    const key = resolver ? resolver(...args) : JSON.stringify(args);
    
    if (cache.has(key)) {
      return cache.get(key)!;
    }
    
    const result = fn(...args);
    cache.set(key, result);
    return result;
  }) as T;
}

// LRU缓存
export class LRUCache<K, V> {
  private capacity: number;
  private cache: Map<K, V>;
  private order: K[];
  
  constructor(capacity: number) {
    this.capacity = capacity;
    this.cache = new Map();
    this.order = [];
  }
  
  get(key: K): V | undefined {
    if (!this.cache.has(key)) return undefined;
    
    // 更新访问顺序
    this.order = this.order.filter(k => k !== key);
    this.order.push(key);
    
    return this.cache.get(key);
  }
  
  set(key: K, value: V): void {
    if (this.cache.has(key)) {
      this.order = this.order.filter(k => k !== key);
    } else if (this.order.length >= this.capacity) {
      const oldest = this.order.shift()!;
      this.cache.delete(oldest);
    }
    
    this.cache.set(key, value);
    this.order.push(key);
  }
}
```

### 2.3 工具链设计

```typescript
// 工具链构建器
export class ToolChain<T> {
  private tools: Array<(input: any) => any> = [];
  
  addTool<R>(tool: (input: T) => R): ToolChain<R> {
    this.tools.push(tool);
    return this as any;
  }
  
  execute(input: T): any {
    return this.tools.reduce(
      (result, tool) => tool(result),
      input
    );
  }
}

// 使用示例
const processor = new ToolChain<string>()
  .addTool(text => text.trim())
  .addTool(text => text.toUpperCase())
  .addTool(text => text.split(' '))
  .addTool(words => words.join('_'));

const result = processor.execute('  hello world  '); // HELLO_WORLD
```

## 3. 核心工具模块分析

### 3.1 文件操作工具

```typescript
// /src/utils/file/fsUtils.ts
export class FileSystemUtils {
  // 1. 安全文件操作
  static async safeReadFile(path: string): Promise<string> {
    try {
      return await fs.promises.readFile(path, 'utf-8');
    } catch (error) {
      if (error.code === 'ENOENT') {
        return ''; // 文件不存在返回空
      }
      throw error;
    }
  }
  
  // 2. 原子写入
  static async atomicWrite(
    path: string,
    content: string,
    options: WriteOptions = {}
  ): Promise<void> {
    const tempPath = `${path}.tmp${Date.now()}`;
    try {
      await fs.promises.writeFile(tempPath, content, 'utf-8');
      await fs.promises.rename(tempPath, path);
    } catch (error) {
      // 清理临时文件
      await fs.promises.unlink(tempPath).catch(() => {});
      throw error;
    }
  }
  
  // 3. 文件锁定
  static async withFileLock<T>(
    lockPath: string,
    operation: () => Promise<T>,
    timeout = 5000
  ): Promise<T> {
    const lock = await this.acquireLock(lockPath, timeout);
    try {
      return await operation();
    } finally {
      await this.releaseLock(lock);
    }
  }
}
```

### 3.2 异步处理工具

```typescript
// /src/utils/async/asyncUtils.ts
export class AsyncUtils {
  // 1. 防抖和节流
  static debounce<T extends (...args: any[]) => any>(
    func: T,
    wait: number
  ): (...args: Parameters<T>) => void {
    let timeout: NodeJS.Timeout;
    return (...args: Parameters<T>) => {
      clearTimeout(timeout);
      timeout = setTimeout(() => func(...args), wait);
    };
  }
  
  static throttle<T extends (...args: any[]) => any>(
    func: T,
    limit: number
  ): (...args: Parameters<T>) => void {
    let inThrottle: boolean;
    return (...args: Parameters<T>) => {
      if (!inThrottle) {
        func(...args);
        inThrottle = true;
        setTimeout(() => inThrottle = false, limit);
      }
    };
  }
  
  // 2. Promise 工具
  static timeout<T>(promise: Promise<T>, ms: number): Promise<T> {
    return Promise.race([
      promise,
      new Promise<T>((_, reject) => 
        setTimeout(() => reject(new Error('Timeout')), ms)
      )
    ]);
  }
  
  static retry<T>(
    operation: () => Promise<T>,
    maxRetries: number,
    delay = 1000
  ): Promise<T> {
    return operation().catch(error => {
      if (maxRetries <= 0) throw error;
      return new Promise(resolve => 
        setTimeout(resolve, delay)
      ).then(() => 
        this.retry(operation, maxRetries - 1, delay * 2)
      );
    });
  }
  
  // 3. 并发控制
  static async parallelLimit<T, R>(
    items: T[],
    concurrency: number,
    processor: (item: T) => Promise<R>
  ): Promise<R[]> {
    const results: R[] = [];
    const queue = [...items];
    const active: Promise<void>[] = [];
    
    while (queue.length > 0 || active.length > 0) {
      while (active.length < concurrency && queue.length > 0) {
        const item = queue.shift()!;
        const promise = processor(item)
          .then(result => results.push(result))
          .finally(() => {
            const index = active.indexOf(promise);
            if (index > -1) active.splice(index, 1);
          });
        active.push(promise);
      }
      
      if (active.length > 0) {
        await Promise.race(active);
      }
    }
    
    return results;
  }
}
```

### 3.3 性能监控工具

```typescript
// /src/utils/performance/perfUtils.ts
export class PerformanceUtils {
  // 1. 性能计时
  static time<T>(label: string, operation: () => T): T {
    const start = performance.now();
    try {
      return operation();
    } finally {
      const end = performance.now();
      console.debug(`[Perf] ${label}: ${(end - start).toFixed(2)}ms`);
    }
  }
  
  // 2. 内存监控
  static memoryUsage(): NodeJS.MemoryUsage & {
    heapUtilization: number;
  } {
    const usage = process.memoryUsage();
    return {
      ...usage,
      heapUtilization: usage.heapUsed / usage.heapTotal
    };
  }
  
  // 3. CPU 分析
  static startCpuProfile(name: string): () => CpuProfileResult {
    const profiler = require('perf_hooks').performance;
    profiler.mark(`${name}_start`);
    
    return () => {
      profiler.mark(`${name}_end`);
      profiler.measure(name, `${name}_start`, `${name}_end`);
      
      const entry = profiler.getEntriesByName(name)[0];
      return {
        name,
        duration: entry.duration,
        startTime: entry.startTime,
        detail: profiler.getEntries()
      };
    };
  }
}
```

## 4. 错误处理工具

### 4.1 结构化错误处理

```typescript
// /src/utils/error/errorUtils.ts
export class ErrorUtils {
  // 1. 错误分类
  static classifyError(error: unknown): ErrorCategory {
    if (error instanceof NetworkError) return 'network';
    if (error instanceof FileSystemError) return 'filesystem';
    if (error instanceof ValidationError) return 'validation';
    if (error instanceof TimeoutError) return 'timeout';
    return 'unknown';
  }
  
  // 2. 错误包装
  static wrapError(
    error: unknown,
    context: ErrorContext
  ): AppError {
    const baseError = error instanceof Error 
      ? error 
      : new Error(String(error));
    
    return new AppError({
      message: baseError.message,
      cause: baseError,
      context,
      timestamp: new Date(),
      stack: baseError.stack
    });
  }
  
  // 3. 错误恢复策略
  static async withRecovery<T>(
    operation: () => Promise<T>,
    recoveryStrategies: RecoveryStrategy[]
  ): Promise<T> {
    for (let i = 0; i < recoveryStrategies.length; i++) {
      try {
        return await operation();
      } catch (error) {
        if (i === recoveryStrategies.length - 1) {
          throw error;
        }
        
        const strategy = recoveryStrategies[i];
        const shouldRetry = await strategy.shouldRetry(error);
        
        if (shouldRetry) {
          await strategy.recover(error);
          continue;
        }
      }
    }
    
    throw new Error('All recovery strategies failed');
  }
}
```

### 4.2 日志和追踪工具

```typescript
// /src/utils/error/loggingUtils.ts
export class LoggingUtils {
  private static logLevel: LogLevel = 'info';
  private static transports: LogTransport[] = [];
  
  // 1. 结构化日志
  static log(level: LogLevel, message: string, meta?: Record<string, any>) {
    if (!this.shouldLog(level)) return;
    
    const logEntry: LogEntry = {
      timestamp: new Date(),
      level,
      message,
      meta,
      pid: process.pid,
      hostname: os.hostname()
    };
    
    this.transports.forEach(transport => transport.write(logEntry));
  }
  
  // 2. 分布式追踪
  static startTrace(name: string): TraceSpan {
    const traceId = crypto.randomUUID();
    const spanId = crypto.randomUUID();
    
    return {
      traceId,
      spanId,
      name,
      startTime: Date.now(),
      tags: {},
      finish: () => {
        const duration = Date.now() - this.startTime;
        this.log('trace', `Trace ${name} completed`, {
          traceId,
          spanId,
          duration
        });
      }
    };
  }
  
  // 3. 性能指标收集
  static collectMetrics(): MetricsSnapshot {
    return {
      timestamp: new Date(),
      memory: PerformanceUtils.memoryUsage(),
      cpu: os.loadavg(),
      uptime: process.uptime(),
      activeRequests: this.getActiveRequestCount(),
      customMetrics: this.customMetrics
    };
  }
}
```

## 5. 配置管理工具

### 5.1 动态配置系统

```typescript
// /src/utils/config/configUtils.ts
export class ConfigUtils {
  // 1. 配置加载和合并
  static loadConfig<T extends ConfigSchema>(
    schema: T
  ): ConfigResult<T> {
    const sources = [
      this.loadEnvConfig(),
      this.loadFileConfig(),
      this.loadDefaultConfig(),
      this.loadRuntimeConfig()
    ];
    
    const merged = this.mergeConfigs(sources);
    const validated = this.validateConfig(merged, schema);
    
    return {
      config: validated,
      source: this.detectSource(merged),
      warnings: this.getWarnings(validated, schema)
    };
  }
  
  // 2. 热重载支持
  static enableHotReload(configPath: string): () => void {
    let currentConfig = this.loadConfigFromPath(configPath);
    const watcher = fs.watch(configPath, { persistent: false });
    
    const onChange = async () => {
      try {
        const newConfig = await this.loadConfigFromPath(configPath);
        if (!deepEqual(currentConfig, newConfig)) {
          currentConfig = newConfig;
          this.emit('config:changed', newConfig);
        }
      } catch (error) {
        this.emit('config:error', error);
      }
    };
    
    watcher.on('change', onChange);
    
    return () => watcher.close();
  }
  
  // 3. 配置验证
  static validateConfig<T extends ConfigSchema>(
    config: unknown,
    schema: T
  ): ConfigResult<T> {
    const errors: ValidationError[] = [];
    const result: Partial<ConfigValue<T>> = {};
    
    for (const [key, validator] of Object.entries(schema)) {
      try {
        const value = this.getValue(config, key);
        result[key] = validator(value);
      } catch (error) {
        errors.push({
          key,
          message: error.message,
          value: this.getValue(config, key)
        });
      }
    }
    
    if (errors.length > 0) {
      throw new ConfigValidationError('配置验证失败', errors);
    }
    
    return result as ConfigValue<T>;
  }
}
```

## 6. 网络工具

### 6.1 HTTP客户端工具

```typescript
// /src/utils/network/httpUtils.ts
export class HttpUtils {
  // 1. 增强的HTTP客户端
  static createHttpClient(options: HttpClientOptions = {}): HttpClient {
    const client = axios.create({
      timeout: options.timeout || 30000,
      headers: {
        'User-Agent': 'Claude-Code/1.0',
        ...options.headers
      }
    });
    
    // 请求拦截器
    client.interceptors.request.use(
      config => {
        // 添加认证信息
        if (options.authToken) {
          config.headers.Authorization = `Bearer ${options.authToken}`;
        }
        
        // 记录请求日志
        this.logRequest(config);
        return config;
      },
      error => Promise.reject(error)
    );
    
    // 响应拦截器
    client.interceptors.response.use(
      response => {
        this.logResponse(response);
        return response;
      },
      error => {
        this.logError(error);
        
        // 自动重试逻辑
        if (this.shouldRetry(error)) {
          return this.retryRequest(error.config);
        }
        
        return Promise.reject(this.normalizeError(error));
      }
    };
    
    return client;
  }
  
  // 2. WebSocket工具
  static createWebSocket(
    url: string,
    options: WebSocketOptions = {}
  ): EnhancedWebSocket {
    const ws = new WebSocket(url);
    const enhanced = new EnhancedWebSocket(ws);
    
    // 连接管理
    enhanced.on('open', () => {
      options.onOpen?.();
      this.emit('websocket:connected', url);
    });
    
    enhanced.on('close', (code, reason) => {
      options.onClose?.(code, reason);
      
      // 自动重连
      if (options.autoReconnect && !this.isNormalClose(code)) {
        setTimeout(() => this.reconnect(enhanced, url, options), 1000);
      }
    });
    
    // 心跳检测
    if (options.heartbeat) {
      this.startHeartbeat(enhanced, options.heartbeatInterval || 30000);
    }
    
    return enhanced;
  }
}
```

## 7. 安全性工具

### 7.1 加密和安全工具

```typescript
// /src/utils/crypto/cryptoUtils.ts
export class CryptoUtils {
  // 1. 安全哈希
  static async hash(data: string, algorithm = 'sha256'): Promise<string> {
    const buffer = await crypto.subtle.digest(
      algorithm,
      new TextEncoder().encode(data)
    );
    
    return Array.from(new Uint8Array(buffer))
      .map(b => b.toString(16).padStart(2, '0'))
      .join('');
  }
  
  // 2. 安全随机数
  static generateSecureRandom(length: number): string {
    const buffer = crypto.randomBytes(length);
    return buffer.toString('hex');
  }
  
  // 3. 安全存储
  static async encryptAndStore(
    key: string,
    data: any,
    storage: SecureStorage
  ): Promise<void> {
    const encryptionKey = await this.deriveKey(key);
    const encrypted = await this.encrypt(JSON.stringify(data), encryptionKey);
    
    await storage.set(key, {
      data: encrypted,
      algorithm: 'AES-GCM',
      iv: this.generateIV(),
      timestamp: Date.now()
    });
  }
  
  // 4. 输入验证和清理
  static sanitizeInput(input: string, rules: SanitizeRules): string {
    let sanitized = input;
    
    if (rules.trim) sanitized = sanitized.trim();
    if (rules.lowercase) sanitized = sanitized.toLowerCase();
    if (rules.removeHTML) sanitized = this.stripHtmlTags(sanitized);
    if (rules.escapeSpecialChars) sanitized = this.escapeSpecialChars(sanitized);
    if (rules.maxLength) sanitized = sanitized.slice(0, rules.maxLength);
    
    return sanitized;
  }
}
```

## 8. 工具测试策略

### 8.1 单元测试工具

```typescript
// 工具单元测试模式
describe('Utility Functions', () => {
  // 1. 纯函数测试
  test('纯函数应该返回确定性结果', () => {
    const result1 = pureFunction('input');
    const result2 = pureFunction('input');
    expect(result1).toBe(result2);
  });
  
  // 2. 边界条件测试
  test('应该处理边界条件', () => {
    expect(tool('')).toBe(defaultValue);
    expect(tool(null)).toBe(defaultValue);
    expect(tool(undefined)).toBe(defaultValue);
  });
  
  // 3. 性能基准测试
  test('性能应该在可接受范围内', () => {
    const start = performance.now();
    for (let i = 0; i < 1000; i++) {
      performanceTool('test');
    }
    const duration = performance.now() - start;
    
    expect(duration).toBeLessThan(100); // 100ms限制
  });
  
  // 4. 错误处理测试
  test('应该正确处理错误', () => {
    expect(() => toolWithValidation(null)).toThrow(ValidationError);
    expect(() => toolWithValidation('valid')).not.toThrow();
  });
});
```

## 9. 总结

Claude Code 的工具系统展现了高质量基础设施代码的特点：

1. **功能完整**：覆盖了开发中常见的各种工具需求
2. **性能优化**：采用了多种缓存和优化策略
3. **错误安全**：完善的错误处理和恢复机制
4. **类型安全**：全面的 TypeScript 类型支持
5. **可测试性**：设计时考虑了测试的便利性

工具系统的设计为整个 Claude Code 项目提供了稳定、高效、可靠的基础设施支持，是项目成功的重要基石。
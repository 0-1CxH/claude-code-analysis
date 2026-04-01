# 状态管理技术分析

## 概述
状态管理系统是 Claude Code 应用状态的核心，负责管理权限、文件历史、模型配置等各种应用状态，通过 React 上下文提供统一的访问接口。

## 核心架构

### 1. 状态存储 (src/state/AppStateStore.ts)
定义应用状态的存储结构和操作接口。

#### 状态结构定义
```typescript
interface AppState {
  // 工具权限上下文
  toolPermissionContext: {
    mode: PermissionMode;                   // 默认/计划等模式
    additionalWorkingDirectories: string[]; // 附加工作目录
    alwaysAllowRules: PermissionRule[];     // 自动批准规则
    alwaysDenyRules: PermissionRule[];      // 自动拒绝规则
    alwaysAskRules: PermissionRule[];       // 始终提示规则
    isBypassPermissionsModeAvailable: boolean; // 是否可绕过权限
  };
  
  // 文件历史状态
  fileHistory: FileHistoryState;           // 撤销快照
  
  // 归属状态
  attribution: AttributionState;           // 提交跟踪
  
  // 其他状态
  verbose: boolean;                        // 详细模式
  mainLoopModel: string;                   // 活动模型
  fastMode: FastModeState;                 // 快速模式状态
  speculation: SpeculationState;           // 推测状态
}
```

#### 状态操作方法
```typescript
class AppStateStore {
  private state: AppState;
  private listeners: Set<StateListener> = new Set();
  
  // 状态获取
  getState(): AppState {
    return this.state;
  }
  
  getToolPermissionContext(): ToolPermissionContext {
    return this.state.toolPermissionContext;
  }
  
  getFileHistory(): FileHistoryState {
    return this.state.fileHistory;
  }
  
  // 状态更新
  setState(updater: (state: AppState) => AppState): void {
    const oldState = this.state;
    this.state = updater(oldState);
    
    if (!deepEqual(oldState, this.state)) {
      this.notifyListeners();
    }
  }
  
  updateToolPermissionContext(
    updater: (context: ToolPermissionContext) => ToolPermissionContext
  ): void {
    this.setState(state => ({
      ...state,
      toolPermissionContext: updater(state.toolPermissionContext)
    }));
  }
  
  // 监听器管理
  subscribe(listener: StateListener): () => void {
    this.listeners.add(listener);
    return () => this.listeners.delete(listener);
  }
  
  private notifyListeners(): void {
    this.listeners.forEach(listener => listener(this.state));
  }
}
```

### 2. React 集成 (src/state/AppState.tsx)
通过 React 上下文提供状态访问和更新功能。

#### 上下文提供者
```typescript
const AppStateContext = createContext<AppStateContextValue | undefined>(undefined);

export function AppStateProvider({ children }: { children: ReactNode }) {
  const [store] = useState(() => new AppStateStore());
  const [state, setState] = useState(() => store.getState());
  
  // 订阅状态变化
  useEffect(() => {
    const unsubscribe = store.subscribe(newState => {
      setState(newState);
    });
    
    return unsubscribe;
  }, [store]);
  
  // 创建上下文值
  const contextValue: AppStateContextValue = useMemo(() => {
    return {
      state,
      setState: (updater: (state: AppState) => AppState) => {
        store.setState(updater);
      }
    };
  }, [state, store]);
  
  return (
    <AppStateContext.Provider value={contextValue}>
      {children}
    </AppStateContext.Provider>
  );
}
```

#### 自定义钩子
```typescript
export function useAppState(): AppState {
  const context = useContext(AppStateContext);
  if (!context) {
    throw new Error('useAppState must be used within AppStateProvider');
  }
  return context.state;
}

export function useSetAppState(): (updater: (state: AppState) => AppState) => void {
  const context = useContext(AppStateContext);
  if (!context) {
    throw new Error('useSetAppState must be used within AppStateProvider');
  }
  return context.setState;
}

export function useAppStateSelector<T>(
  selector: (state: AppState) => T,
  equalityFn?: (a: T, b: T) => boolean
): T {
  const { state } = useAppState();
  const [selected, setSelected] = useState(() => selector(state));
  
  useEffect(() => {
    const newSelected = selector(state);
    
    if (equalityFn ? !equalityFn(selected, newSelected) : selected !== newSelected) {
      setSelected(newSelected);
    }
  }, [state, selector, selected, equalityFn]);
  
  return selected;
}
```

## 权限状态管理

### 1. 权限模式
```typescript
enum PermissionMode {
  Default = 'default',     // 默认模式
  Plan = 'plan',          // 计划模式
  Bypass = 'bypass',      // 绕过权限模式
  Restricted = 'restricted', // 受限模式
  Custom = 'custom'       // 自定义模式
}

interface ToolPermissionContext {
  mode: PermissionMode;
  additionalWorkingDirectories: string[];
  
  // 权限规则
  alwaysAllowRules: PermissionRule[];
  alwaysDenyRules: PermissionRule[];
  alwaysAskRules: PermissionRule[];
  
  // 功能开关
  isBypassPermissionsModeAvailable: boolean;
  
  // 元数据
  lastUpdated: number;
  source: 'user' | 'remote' | 'default';
}
```

### 2. 权限规则
```typescript
interface PermissionRule {
  id: string;
  pattern: string;        // 工具名称模式（支持通配符）
  action: 'allow' | 'deny' | 'ask';
  condition?: RuleCondition;
  priority: number;       // 优先级（数值越高优先级越高）
  createdAt: number;
  updatedAt: number;
  metadata?: Record<string, any>;
}

interface RuleCondition {
  // 环境条件
  workingDirectory?: string;
  gitRepository?: string;
  timeOfDay?: { start: string; end: string };
  
  // 资源条件
  maxFileSize?: number;
  allowedFileTypes?: string[];
  disallowedFileTypes?: string[];
  
  // 自定义条件
  custom?: (context: ToolUseContext) => boolean;
}
```

### 3. 权限检查逻辑
```typescript
function checkPermission(
  toolName: string,
  input: any,
  context: ToolUseContext,
  permissionContext: ToolPermissionContext
): PermissionDecision {
  // 1. 按优先级排序规则
  const rules = [
    ...permissionContext.alwaysAllowRules,
    ...permissionContext.alwaysDenyRules,
    ...permissionContext.alwaysAskRules
  ].sort((a, b) => b.priority - a.priority);
  
  // 2. 查找匹配的规则
  for (const rule of rules) {
    if (matchesPattern(toolName, rule.pattern) && 
        satisfiesCondition(rule.condition, context)) {
      return {
        decision: rule.action,
        ruleId: rule.id,
        matchedPattern: rule.pattern
      };
    }
  }
  
  // 3. 根据模式返回默认决策
  switch (permissionContext.mode) {
    case PermissionMode.Bypass:
      return { decision: 'allow', reason: 'bypass_mode' };
      
    case PermissionMode.Restricted:
      return { decision: 'deny', reason: 'restricted_mode' };
      
    case PermissionMode.Plan:
      return { decision: 'ask', reason: 'plan_mode' };
      
    default:
      return { decision: 'ask', reason: 'default_mode' };
  }
}
```

## 文件历史状态管理

### 1. 文件历史状态结构
```typescript
interface FileHistoryState {
  // 历史记录
  history: FileHistoryEntry[];
  currentIndex: number;
  maxHistorySize: number;
  
  // 配置
  autoSaveEnabled: boolean;
  autoSaveInterval: number; // 毫秒
  maxFileSize: number;      // 最大文件大小（字节）
  
  // 元数据
  lastSaveTime: number;
  lastRestoreTime: number;
  saveCount: number;
  restoreCount: number;
}

interface FileHistoryEntry {
  id: string;
  filePath: string;
  content: string;
  timestamp: number;
  
  // 快照信息
  operation: 'create' | 'modify' | 'delete' | 'rename';
  previousContent?: string;
  metadata?: {
    toolName?: string;
    userId?: string;
    sessionId?: string;
    gitCommitHash?: string;
  };
}
```

### 2. 历史管理操作
```typescript
class FileHistoryManager {
  private state: FileHistoryState;
  
  // 添加快照
  addSnapshot(
    filePath: string,
    content: string,
    operation: FileOperation,
    metadata?: SnapshotMetadata
  ): void {
    const entry: FileHistoryEntry = {
      id: generateId(),
      filePath,
      content,
      timestamp: Date.now(),
      operation,
      metadata
    };
    
    // 添加到历史
    const newHistory = [
      ...this.state.history.slice(0, this.state.currentIndex + 1),
      entry
    ];
    
    // 限制历史大小
    if (newHistory.length > this.state.maxHistorySize) {
      newHistory.shift();
    }
    
    this.updateState(state => ({
      ...state,
      history: newHistory,
      currentIndex: newHistory.length - 1,
      lastSaveTime: Date.now(),
      saveCount: state.saveCount + 1
    }));
  }
  
  // 撤销操作
  undo(): FileHistoryEntry | null {
    if (this.state.currentIndex <= 0) {
      return null;
    }
    
    const entry = this.state.history[this.state.currentIndex - 1];
    
    this.updateState(state => ({
      ...state,
      currentIndex: state.currentIndex - 1,
      lastRestoreTime: Date.now(),
      restoreCount: state.restoreCount + 1
    }));
    
    return entry;
  }
  
  // 重做操作
  redo(): FileHistoryEntry | null {
    if (this.state.currentIndex >= this.state.history.length - 1) {
      return null;
    }
    
    const entry = this.state.history[this.state.currentIndex + 1];
    
    this.updateState(state => ({
      ...state,
      currentIndex: state.currentIndex + 1,
      lastRestoreTime: Date.now(),
      restoreCount: state.restoreCount + 1
    }));
    
    return entry;
  }
  
  // 清空历史
  clearHistory(filePath?: string): void {
    if (filePath) {
      // 仅清除特定文件的历史
      this.updateState(state => ({
        ...state,
        history: state.history.filter(entry => entry.filePath !== filePath),
        currentIndex: Math.min(state.currentIndex, state.history.length - 1)
      }));
    } else {
      // 清除所有历史
      this.updateState(state => ({
        ...state,
        history: [],
        currentIndex: -1
      }));
    }
  }
}
```

### 3. 自动保存机制
```typescript
class AutoSaveManager {
  private timer: NodeJS.Timeout | null = null;
  
  startAutoSave(interval: number): void {
    if (this.timer) {
      clearInterval(this.timer);
    }
    
    this.timer = setInterval(() => {
      this.performAutoSave();
    }, interval);
  }
  
  stopAutoSave(): void {
    if (this.timer) {
      clearInterval(this.timer);
      this.timer = null;
    }
  }
  
  private performAutoSave(): void {
    // 收集需要保存的文件
    const filesToSave = this.collectModifiedFiles();
    
    // 创建快照
    filesToSave.forEach(file => {
      this.fileHistoryManager.addSnapshot(
        file.path,
        file.content,
        'modify',
        {
          toolName: 'auto_save',
          timestamp: Date.now(),
          isAutoSave: true
        }
      );
    });
    
    // 持久化到存储
    this.persistHistory();
  }
  
  private collectModifiedFiles(): Array<{ path: string; content: string }> {
    // 实现文件修改检测逻辑
    return [];
  }
}
```

## 模型状态管理

### 1. 模型配置状态
```typescript
interface ModelState {
  // 活动模型
  mainLoopModel: string;
  fallbackModels: string[];
  
  // 模型配置
  modelConfigs: Record<string, ModelConfig>;
  
  // 性能指标
  modelPerformance: Record<string, ModelPerformance>;
  
  // 选择策略
  selectionStrategy: ModelSelectionStrategy;
  
  // 元数据
  lastModelSwitch: number;
  totalSwitches: number;
}

interface ModelConfig {
  name: string;
  provider: 'anthropic' | 'openai' | 'custom';
  apiKey?: string;
  baseUrl?: string;
  maxTokens: number;
  temperature: number;
  topP: number;
  topK?: number;
  stopSequences?: string[];
  
  // 功能支持
  supportsTools: boolean;
  supportsImages: boolean;
  supportsAudio: boolean;
  supportsStreaming: boolean;
  
  // 限制
  rateLimit?: {
    requestsPerMinute: number;
    tokensPerMinute: number;
  };
  
  // 成本
  costPerInputToken: number;
  costPerOutputToken: number;
}

interface ModelPerformance {
  totalRequests: number;
  successfulRequests: number;
  averageLatency: number;
  tokenUsage: {
    input: number;
    output: number;
    total: number;
  };
  cost: number;
  lastUsed: number;
}
```

### 2. 模型选择策略
```typescript
enum ModelSelectionStrategy {
  Fixed = 'fixed',           // 固定模型
  Auto = 'auto',             // 自动选择
  Fallback = 'fallback',     // 主备切换
  LoadBalancing = 'load_balancing', // 负载均衡
  CostOptimized = 'cost_optimized'  // 成本优化
}

class ModelSelector {
  selectModel(
    context: ModelSelectionContext,
    state: ModelState
  ): string {
    switch (state.selectionStrategy) {
      case ModelSelectionStrategy.Fixed:
        return state.mainLoopModel;
        
      case ModelSelectionStrategy.Auto:
        return this.selectAutoModel(context, state);
        
      case ModelSelectionStrategy.Fallback:
        return this.selectWithFallback(context, state);
        
      case ModelSelectionStrategy.LoadBalancing:
        return this.selectLoadBalancedModel(context, state);
        
      case ModelSelectionStrategy.CostOptimized:
        return this.selectCostOptimizedModel(context, state);
        
      default:
        return state.mainLoopModel;
    }
  }
  
  private selectAutoModel(
    context: ModelSelectionContext,
    state: ModelState
  ): string {
    // 基于上下文自动选择模型
    const { taskType, complexity, budget } = context;
    
    if (complexity === 'high' && budget === 'unlimited') {
      return state.modelConfigs[state.mainLoopModel]?.name || 'claude-3-opus';
    }
    
    if (taskType === 'coding' || taskType === 'refactoring') {
      return 'claude-3-sonnet';
    }
    
    return 'claude-3-haiku';
  }
}
```

## 快速模式状态管理

### 1. 快速模式状态结构
```typescript
interface FastModeState {
  // 启用状态
  enabled: boolean;
  activationTime: number;
  
  // 配置
  model: string;                    // 快速模式使用的模型
  maxTokens: number;                // 最大令牌数
  timeout: number;                  // 超时时间（毫秒）
  
  // 性能优化
  disableThinking: boolean;         // 禁用思考
  disableAutoCompact: boolean;      // 禁用自动压缩
  disableBackgroundTasks: boolean;  // 禁用后台任务
  
  // 统计信息
  usageCount: number;
  averageResponseTime: number;
  tokenSavings: number;
  
  // 限制
  dailyLimit: number;               // 每日使用限制
  usedToday: number;                // 今日已使用次数
  lastResetDate: string;            // 上次重置日期
}
```

### 2. 快速模式切换逻辑
```typescript
class FastModeManager {
  private state: FastModeState;
  
  enableFastMode(): void {
    if (this.isDailyLimitExceeded()) {
      throw new Error('Daily fast mode limit exceeded');
    }
    
    this.updateState(state => ({
      ...state,
      enabled: true,
      activationTime: Date.now(),
      usedToday: state.usedToday + 1
    }));
    
    // 应用快速模式配置
    this.applyFastModeConfig();
    
    // 开始性能监控
    this.startPerformanceMonitoring();
  }
  
  disableFastMode(): void {
    this.updateState(state => ({
      ...state,
      enabled: false
    }));
    
    // 恢复正常配置
    this.restoreNormalConfig();
    
    // 停止性能监控
    this.stopPerformanceMonitoring();
    
    // 更新性能统计
    this.updatePerformanceStats();
  }
  
  private applyFastModeConfig(): void {
    // 切换到快速模型
    this.modelSelector.switchToModel(this.state.model);
    
    // 应用优化设置
    if (this.state.disableThinking) {
      this.disableThinkingMode();
    }
    
    if (this.state.disableAutoCompact) {
      this.disableAutoCompact();
    }
    
    if (this.state.disableBackgroundTasks) {
      this.disableBackgroundTasks();
    }
  }
  
  private updatePerformanceStats(): void {
    // 计算并更新性能指标
    const responseTime = this.calculateAverageResponseTime();
    const tokenSavings = this.calculateTokenSavings();
    
    this.updateState(state => ({
      ...state,
      averageResponseTime: this.updateMovingAverage(
        state.averageResponseTime,
        responseTime,
        state.usageCount
      ),
      tokenSavings: state.tokenSavings + tokenSavings,
      usageCount: state.usageCount + 1
    }));
  }
}
```

## 推测状态管理

### 1. 推测状态结构
```typescript
interface SpeculationState {
  // 启用状态
  enabled: boolean;
  
  // 推测配置
  maxSpeculations: number;           // 最大推测数
  speculationTimeout: number;        // 推测超时（毫秒）
  confidenceThreshold: number;       // 置信度阈值
  
  // 当前推测
  activeSpeculations: Speculation[];
  completedSpeculations: Speculation[];
  
  // 性能指标
  totalSpeculations: number;
  successfulSpeculations: number;
  averageSpeedup: number;            // 平均加速比
  
  // 资源管理
  maxConcurrentSpeculations: number;
  resourceUsage: ResourceUsage;
}

interface Speculation {
  id: string;
  prompt: string;
  startTime: number;
  endTime?: number;
  status: 'pending' | 'running' | 'completed' | 'failed' | 'cancelled';
  result?: any;
  confidence?: number;
  parentId?: string;                 // 父推测ID
  children: string[];                // 子推测ID
  metadata?: Record<string, any>;
}

interface ResourceUsage {
  cpuUsage: number;
  memoryUsage: number;
  networkUsage: number;
  activeConnections: number;
}
```

### 2. 推测执行管理
```typescript
class SpeculationManager {
  private state: SpeculationState;
  private executionPool: ExecutionPool;
  
  async speculate(
    prompt: string,
    context: SpeculationContext
  ): Promise<SpeculationResult> {
    // 检查资源限制
    if (!this.canStartNewSpeculation()) {
      throw new Error('Resource limit reached');
    }
    
    // 创建推测
    const speculation: Speculation = {
      id: generateId(),
      prompt,
      startTime: Date.now(),
      status: 'pending',
      children: [],
      metadata: {
        context,
        priority: this.calculatePriority(prompt, context)
      }
    };
    
    // 添加到活动推测
    this.updateState(state => ({
      ...state,
      activeSpeculations: [...state.activeSpeculations, speculation],
      totalSpeculations: state.totalSpeculations + 1
    }));
    
    try {
      // 开始执行
      speculation.status = 'running';
      this.updateSpeculation(speculation);
      
      // 执行推测
      const result = await this.executionPool.execute(
        () => this.executeSpeculation(speculation),
        {
          timeout: this.state.speculationTimeout,
          priority: speculation.metadata!.priority
        }
      );
      
      // 更新完成状态
      speculation.status = 'completed';
      speculation.endTime = Date.now();
      speculation.result = result;
      speculation.confidence = this.calculateConfidence(result);
      
      this.completeSpeculation(speculation);
      
      return {
        speculationId: speculation.id,
        result,
        confidence: speculation.confidence!,
        duration: speculation.endTime - speculation.startTime
      };
      
    } catch (error) {
      // 处理失败
      speculation.status = 'failed';
      speculation.endTime = Date.now();
      
      this.completeSpeculation(speculation);
      
      throw error;
    }
  }
  
  private completeSpeculation(speculation: Speculation): void {
    this.updateState(state => {
      const activeSpeculations = state.activeSpeculations.filter(
        s => s.id !== speculation.id
      );
      
      const completedSpeculations = [...state.completedSpeculations, speculation];
      
      // 保持完成列表大小
      if (completedSpeculations.length > MAX_COMPLETED_SPECULATIONS) {
        completedSpeculations.shift();
      }
      
      const successfulSpeculations = state.successfulSpeculations + 
        (speculation.status === 'completed' ? 1 : 0);
      
      // 更新性能指标
      const speedup = this.calculateSpeedup(speculation);
      const averageSpeedup = this.updateMovingAverage(
        state.averageSpeedup,
        speedup,
        successfulSpeculations
      );
      
      return {
        ...state,
        activeSpeculations,
        completedSpeculations,
        successfulSpeculations,
        averageSpeedup
      };
    });
  }
}
```

## 状态持久化

### 1. 本地存储策略
```typescript
interface StatePersistanceConfig {
  storage: 'local' | 'indexeddb' | 'sqlite';
  autoSave: boolean;
  autoSaveInterval: number;
  encryption: boolean;
  compression: boolean;
  maxStorageSize: number;
}

class StatePersister {
  private config: StatePersistanceConfig;
  
  async saveState(state: AppState): Promise<void> {
    // 准备存储数据
    const data = this.prepareForStorage(state);
    
    // 加密（如果需要）
    if (this.config.encryption) {
      data.encrypted = await this.encryptData(data.raw);
    }
    
    // 压缩（如果需要）
    if (this.config.compression) {
      data.compressed = await this.compressData(data.encrypted || data.raw);
    }
    
    // 存储
    await this.storage.set('app_state', data.compressed || data.encrypted || data.raw);
    
    // 更新元数据
    await this.updateMetadata(state);
  }
  
  async loadState(): Promise<AppState | null> {
    try {
      // 从存储加载
      const stored = await this.storage.get('app_state');
      if (!stored) {
        return null;
      }
      
      // 解压缩
      let data = stored;
      if (this.config.compression) {
        data = await this.decompressData(data);
      }
      
      // 解密
      if (this.config.encryption) {
        data = await this.decryptData(data);
      }
      
      // 解析
      const state = JSON.parse(data);
      
      // 验证和迁移
      return this.validateAndMigrate(state);
      
    } catch (error) {
      console.error('Failed to load state:', error);
      return null;
    }
  }
  
  private prepareForStorage(state: AppState): StorageData {
    // 创建深拷贝
    const cloned = structuredClone(state);
    
    // 移除临时数据
    delete cloned.temporaryData;
    
    // 序列化特殊类型
    this.serializeSpecialTypes(cloned);
    
    return {
      raw: JSON.stringify(cloned),
      timestamp: Date.now(),
      version: STATE_SCHEMA_VERSION
    };
  }
}
```

### 2. 状态迁移系统
```typescript
class StateMigrator {
  private migrations: Migration[] = [
    {
      version: 1,
      description: 'Initial state schema',
      migrate: (state: any) => ({ ...state, version: 1 })
    },
    {
      version: 2,
      description: 'Add tool permission context',
      migrate: (state: any) => ({
        ...state,
        toolPermissionContext: state.toolPermissionContext || {
          mode: 'default',
          additionalWorkingDirectories: [],
          alwaysAllowRules: [],
          alwaysDenyRules: [],
          alwaysAskRules: [],
          isBypassPermissionsModeAvailable: false
        },
        version: 2
      })
    },
    // 更多迁移...
  ];
  
  migrate(state: any): AppState {
    let currentState = state;
    let currentVersion = state.version || 0;
    
    // 应用需要迁移的版本
    const neededMigrations = this.migrations
      .filter(m => m.version > currentVersion)
      .sort((a, b) => a.version - b.version);
    
    for (const migration of neededMigrations) {
      try {
        currentState = migration.migrate(currentState);
        currentVersion = migration.version;
      } catch (error) {
        console.error(`Migration to version ${migration.version} failed:`, error);
        throw new Error(`State migration failed: ${error.message}`);
      }
    }
    
    return currentState;
  }
}
```

## 状态变更监听

### 1. 状态变更检测
```typescript
class StateChangeDetector {
  private lastState: AppState | null = null;
  private changeHandlers: ChangeHandler[] = [];
  
  detectChanges(newState: AppState): StateChange[] {
    if (!this.lastState) {
      this.lastState = newState;
      return [];
    }
    
    const changes: StateChange[] = [];
    
    // 检测顶层属性变化
    for (const key of Object.keys(newState)) {
      if (!deepEqual(newState[key], this.lastState[key])) {
        changes.push({
          path: [key],
          oldValue: this.lastState[key],
          newValue: newState[key],
          type: 'update'
        });
      }
    }
    
    // 检测嵌套属性变化
    this.detectNestedChanges(newState, this.lastState, [], changes);
    
    this.lastState = newState;
    
    // 通知处理程序
    if (changes.length > 0) {
      this.notifyHandlers(changes);
    }
    
    return changes;
  }
  
  private detectNestedChanges(
    newObj: any,
    oldObj: any,
    path: string[],
    changes: StateChange[]
  ): void {
    if (typeof newObj !== 'object' || newObj === null) {
      return;
    }
    
    for (const key of Object.keys(newObj)) {
      const newPath = [...path, key];
      
      if (!(key in oldObj)) {
        // 新增属性
        changes.push({
          path: newPath,
          oldValue: undefined,
          newValue: newObj[key],
          type: 'add'
        });
      } else if (!deepEqual(newObj[key], oldObj[key])) {
        if (typeof newObj[key] === 'object' && typeof oldObj[key] === 'object') {
          // 递归检测嵌套对象
          this.detectNestedChanges(newObj[key], oldObj[key], newPath, changes);
        } else {
          // 简单值变化
          changes.push({
            path: newPath,
            oldValue: oldObj[key],
            newValue: newObj[key],
            type: 'update'
          });
        }
      }
    }
    
    // 检测删除的属性
    for (const key of Object.keys(oldObj)) {
      if (!(key in newObj)) {
        changes.push({
          path: [...path, key],
          oldValue: oldObj[key],
          newValue: undefined,
          type: 'delete'
        });
      }
    }
  }
}
```

### 2. 状态变更响应
```typescript
class StateChangeResponder {
  private subscriptions: Map<string, Subscription[]> = new Map();
  
  subscribe(path: string[], handler: ChangeHandler): () => void {
    const key = this.createKey(path);
    
    if (!this.subscriptions.has(key)) {
      this.subscriptions.set(key, []);
    }
    
    const subscriptions = this.subscriptions.get(key)!;
    subscriptions.push(handler);
    
    return () => {
      const index = subscriptions.indexOf(handler);
      if (index > -1) {
        subscriptions.splice(index, 1);
      }
    };
  }
  
  onStateChange(changes: StateChange[]): void {
    for (const change of changes) {
      this.notifySubscribers(change);
    }
  }
  
  private notifySubscribers(change: StateChange): void {
    // 通知精确匹配的订阅者
    const exactKey = this.createKey(change.path);
    const exactSubscribers = this.subscriptions.get(exactKey) || [];
    exactSubscribers.forEach(handler => handler(change));
    
    // 通知通配符订阅者
    for (const [key, subscribers] of this.subscriptions) {
      if (this.isWildcardMatch(key, change.path)) {
        subscribers.forEach(handler => handler(change));
      }
    }
  }
  
  private createKey(path: string[]): string {
    return path.join('.');
  }
  
  private isWildcardMatch(pattern: string, path: string[]): boolean {
    const patternParts = pattern.split('.');
    const pathParts = path;
    
    if (patternParts.length > pathParts.length) {
      return false;
    }
    
    for (let i = 0; i < patternParts.length; i++) {
      if (patternParts[i] === '*') {
        continue;
      }
      
      if (patternParts[i] !== pathParts[i]) {
        return false;
      }
    }
    
    return true;
  }
}
```

## 状态调试和监控

### 1. 状态调试工具
```typescript
class StateDebugger {
  private stateHistory: AppState[] = [];
  private maxHistorySize = 100;
  
  recordState(state: AppState): void {
    this.stateHistory.push(structuredClone(state));
    
    // 限制历史大小
    if (this.stateHistory.length > this.maxHistorySize) {
      this.stateHistory.shift();
    }
  }
  
  getStateAtTime(timestamp: number): AppState | null {
    const state = this.stateHistory.find(s => 
      Math.abs(s.metadata?.timestamp - timestamp) < 1000
    );
    
    return state || null;
  }
  
  getStateChanges(startTime: number, endTime: number): StateChange[] {
    const states = this.stateHistory.filter(s => 
      s.metadata?.timestamp >= startTime && s.metadata?.timestamp <= endTime
    );
    
    const changes: StateChange[] = [];
    
    for (let i = 1; i < states.length; i++) {
      const detector = new StateChangeDetector();
      const stateChanges = detector.detectChanges(states[i], states[i - 1]);
      changes.push(...stateChanges);
    }
    
    return changes;
  }
  
  exportState(): StateExport {
    return {
      states: this.stateHistory,
      metadata: {
        exportTime: Date.now(),
        totalStates: this.stateHistory.length,
        timeRange: {
          start: this.stateHistory[0]?.metadata?.timestamp,
          end: this.stateHistory[this.stateHistory.length - 1]?.metadata?.timestamp
        }
      }
    };
  }
}
```

### 2. 状态性能监控
```typescript
class StatePerformanceMonitor {
  private metrics: StatePerformanceMetrics = {
    updateCount: 0,
    averageUpdateTime: 0,
    maxUpdateTime: 0,
    minUpdateTime: Infinity,
    lastUpdateTime: 0,
    stateSize: {
      current: 0,
      average: 0,
      max: 0
    }
  };
  
  recordUpdate(duration: number, state: AppState): void {
    this.metrics.updateCount++;
    this.metrics.lastUpdateTime = Date.now();
    
    // 更新平均时间
    this.metrics.averageUpdateTime = 
      (this.metrics.averageUpdateTime * (this.metrics.updateCount - 1) + duration) / 
      this.metrics.updateCount;
    
    // 更新最大/最小时间
    this.metrics.maxUpdateTime = Math.max(this.metrics.maxUpdateTime, duration);
    this.metrics.minUpdateTime = Math.min(this.metrics.minUpdateTime, duration);
    
    // 更新状态大小统计
    const stateSize = this.calculateStateSize(state);
    this.metrics.stateSize.current = stateSize;
    this.metrics.stateSize.max = Math.max(this.metrics.stateSize.max, stateSize);
    this.metrics.stateSize.average = 
      (this.metrics.stateSize.average * (this.metrics.updateCount - 1) + stateSize) / 
      this.metrics.updateCount;
  }
  
  private calculateStateSize(state: AppState): number {
    const json = JSON.stringify(state);
    return new TextEncoder().encode(json).length;
  }
  
  getMetrics(): StatePerformanceMetrics {
    return { ...this.metrics };
  }
  
  resetMetrics(): void {
    this.metrics = {
      updateCount: 0,
      averageUpdateTime: 0,
      maxUpdateTime: 0,
      minUpdateTime: Infinity,
      lastUpdateTime: 0,
      stateSize: {
        current: 0,
        average: 0,
        max: 0
      }
    };
  }
}
```

## 状态测试

### 1. 状态单元测试
```typescript
describe('AppState', () => {
  let store: AppStateStore;
  
  beforeEach(() => {
    store = new AppStateStore();
  });
  
  test('should initialize with default state', () => {
    const state = store.getState();
    
    expect(state.toolPermissionContext.mode).toBe('default');
    expect(state.fileHistory.history).toEqual([]);
    expect(state.mainLoopModel).toBeDefined();
  });
  
  test('should update tool permission context', () => {
    const newContext: ToolPermissionContext = {
      mode: 'plan',
      additionalWorkingDirectories: ['/tmp'],
      alwaysAllowRules: [],
      alwaysDenyRules: [],
      alwaysAskRules: [],
      isBypassPermissionsModeAvailable: false
    };
    
    store.updateToolPermissionContext(() => newContext);
    
    const state = store.getState();
    expect(state.toolPermissionContext.mode).toBe('plan');
    expect(state.toolPermissionContext.additionalWorkingDirectories).toContain('/tmp');
  });
  
  test('should notify listeners on state change', () => {
    const listener = jest.fn();
    store.subscribe(listener);
    
    store.updateToolPermissionContext(context => ({
      ...context,
      mode: 'bypass'
    }));
    
    expect(listener).toHaveBeenCalledTimes(1);
  });
});
```

### 2. 状态集成测试
```typescript
describe('AppState Integration', () => {
  let provider: AppStateProvider;
  let container: HTMLElement;
  
  beforeEach(() => {
    container = document.createElement('div');
    document.body.appendChild(container);
  });
  
  afterEach(() => {
    document.body.removeChild(container);
  });
  
  test('should provide state through context', async () => {
    const TestComponent = () => {
      const state = useAppState();
      return <div data-testid="state">{state.toolPermissionContext.mode}</div>;
    };
    
    await act(async () => {
      render(
        <AppStateProvider>
          <TestComponent />
        </AppStateProvider>,
        { container }
      );
    });
    
    const stateElement = container.querySelector('[data-testid="state"]');
    expect(stateElement?.textContent).toBe('default');
  });
  
  test('should update state with hook', async () => {
    const TestComponent = () => {
      const state = useAppState();
      const setState = useSetAppState();
      
      const handleClick = () => {
        setState(s => ({
          ...s,
          toolPermissionContext: {
            ...s.toolPermissionContext,
            mode: 'plan'
          }
        }));
      };
      
      return (
        <div>
          <div data-testid="mode">{state.toolPermissionContext.mode}</div>
          <button onClick={handleClick}>Change Mode</button>
        </div>
      );
    };
    
    await act(async () => {
      render(
        <AppStateProvider>
          <TestComponent />
        </AppStateProvider>,
        { container }
      );
    });
    
    const modeElement = container.querySelector('[data-testid="mode"]');
    expect(modeElement?.textContent).toBe('default');
    
    const button = container.querySelector('button');
    await act(async () => {
      button?.click();
    });
    
    expect(modeElement?.textContent).toBe('plan');
  });
});
```

## 总结
状态管理系统是 Claude Code 架构中的关键组成部分，它提供了统一、类型安全的状态管理解决方案。通过精心设计的架构模式、全面的错误处理和优秀的性能优化，状态管理系统能够高效地管理复杂的应用状态，同时保持代码的可维护性和可测试性。
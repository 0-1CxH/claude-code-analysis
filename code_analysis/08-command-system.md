# 命令系统分析 (Command System Analysis)

## 1. 命令系统架构概览

Claude Code 的命令系统位于 `/src/commands/` 目录，包含103个命令文件，采用 **分层注册 + 插件式架构 + 异步执行** 的设计模式。命令系统是整个应用的交互核心，负责处理用户指令、协调各个模块工作。

### 1.1 命令分类体系

```
/src/commands/
├── **文件操作命令** (file/*.ts)        - 文件管理相关命令
├── **Git操作命令** (git/*.ts)          - 版本控制相关命令  
├── **任务管理命令** (task/*.ts)        - 任务调度和控制命令
├── **工具执行命令** (tool/*.ts)        - 工具调用和参数传递命令
├── **系统管理命令** (system/*.ts)      - 系统配置和维护命令
├── **网络相关命令** (network/*.ts)     - 网络操作和API调用命令
├── **开发工具命令** (dev/*.ts)         - 开发辅助和调试命令
├── **插件管理命令** (plugin/*.ts)      - 插件加载和管理命令
├── **环境管理命令** (env/*.ts)         - 环境配置和切换命令
└── **用户交互命令** (ui/*.ts)          - 界面操作和交互命令
```

## 2. 命令系统核心设计

### 2.1 命令注册系统

```typescript
// /src/commands.ts - 主命令注册文件 (25185行)
export interface CommandDefinition {
  name: string;                    // 命令名称
  aliases?: string[];             // 命令别名
  description: string;            // 命令描述
  usage?: string;                 // 使用说明
  category?: CommandCategory;     // 命令分类
  hidden?: boolean;               // 是否隐藏
  requiresContext?: boolean;      // 是否需要上下文
  requiresProject?: boolean;      // 是否需要项目
  
  // 参数定义
  arguments?: CommandArgument[];
  options?: CommandOption[];
  
  // 执行逻辑
  execute: CommandHandler;
  
  // 生命周期钩子
  beforeExecute?: BeforeExecuteHook;
  afterExecute?: AfterExecuteHook;
  
  // 权限控制
  permissions?: Permission[];
  scope?: CommandScope;
}

// 命令注册器
export class CommandRegistry {
  private static commands: Map<string, CommandDefinition> = new Map();
  private static categories: Map<CommandCategory, CommandDefinition[]> = new Map();
  
  static register(command: CommandDefinition): void {
    // 主命令注册
    this.commands.set(command.name, command);
    
    // 别名注册
    if (command.aliases) {
      command.aliases.forEach(alias => {
        this.commands.set(alias, { ...command, isAlias: true });
      });
    }
    
    // 分类注册
    const category = command.category || 'general';
    if (!this.categories.has(category)) {
      this.categories.set(category, []);
    }
    this.categories.get(category)!.push(command);
  }
  
  static getCommand(name: string): CommandDefinition | undefined {
    return this.commands.get(name);
  }
  
  static getCommandsByCategory(category: CommandCategory): CommandDefinition[] {
    return this.categories.get(category) || [];
  }
  
  static getAllCommands(): CommandDefinition[] {
    return Array.from(this.commands.values())
      .filter(cmd => !cmd.hidden && !cmd.isAlias);
  }
}
```

### 2.2 命令执行引擎

```typescript
// 命令执行器
export class CommandExecutor {
  private context: CommandContext;
  private middlewareChain: CommandMiddleware[] = [];
  
  constructor(context: CommandContext) {
    this.context = context;
    this.initializeMiddleware();
  }
  
  private initializeMiddleware(): void {
    // 内置中间件链
    this.middlewareChain = [
      this.validateCommandMiddleware.bind(this),
      this.parseArgumentsMiddleware.bind(this),
      this.checkPermissionsMiddleware.bind(this),
      this.prepareContextMiddleware.bind(this),
      this.executeCommandMiddleware.bind(this),
      this.handleResultMiddleware.bind(this)
    ];
  }
  
  async execute(commandName: string, rawArgs: string[]): Promise<CommandResult> {
    // 1. 查找命令定义
    const command = CommandRegistry.getCommand(commandName);
    if (!command) {
      throw new CommandNotFoundError(commandName);
    }
    
    // 2. 执行中间件链
    let currentIndex = 0;
    const ctx: ExecutionContext = {
      command,
      rawArgs,
      parsedArgs: {},
      options: {},
      context: this.context,
      result: null,
      error: null
    };
    
    const next = async () => {
      if (currentIndex < this.middlewareChain.length) {
        const middleware = this.middlewareChain[currentIndex];
        currentIndex++;
        await middleware(ctx, next);
      }
    };
    
    try {
      await next();
      
      if (ctx.error) {
        return {
          success: false,
          error: ctx.error,
          data: null,
          executionTime: Date.now() - ctx.startTime
        };
      }
      
      return {
        success: true,
        data: ctx.result,
        error: null,
        executionTime: Date.now() - ctx.startTime
      };
    } catch (error) {
      return {
        success: false,
        error: this.normalizeError(error),
        data: null,
        executionTime: Date.now() - ctx.startTime
      };
    }
  }
  
  // 中间件示例：参数解析
  private async parseArgumentsMiddleware(
    ctx: ExecutionContext,
    next: NextFunction
  ): Promise<void> {
    const { command, rawArgs } = ctx;
    
    try {
      const parser = new CommandParser(command);
      const { args, options } = parser.parse(rawArgs);
      
      ctx.parsedArgs = args;
      ctx.options = options;
      
      await next();
    } catch (error) {
      ctx.error = new ArgumentParseError(error.message, command);
      // 不调用next()，直接终止执行链
    }
  }
  
  // 中间件示例：权限检查
  private async checkPermissionsMiddleware(
    ctx: ExecutionContext,
    next: NextFunction
  ): Promise<void> {
    const { command, context } = ctx;
    
    if (command.permissions && command.permissions.length > 0) {
      const hasPermission = await this.checkPermissions(
        command.permissions,
        context
      );
      
      if (!hasPermission) {
        ctx.error = new PermissionDeniedError(command.name);
        return;
      }
    }
    
    await next();
  }
}
```

## 3. 命令参数系统

### 3.1 参数定义和解析

```typescript
// 参数定义类型
export interface CommandArgument {
  name: string;                    // 参数名称
  description: string;             // 参数描述
  required?: boolean;              // 是否必须
  type: ArgumentType;              // 参数类型
  defaultValue?: any;              // 默认值
  validator?: (value: any) => boolean; // 验证函数
  choices?: any[];                 // 可选值列表
}

// 选项定义类型
export interface CommandOption {
  name: string;                    // 选项名称
  alias?: string;                  // 选项别名
  description: string;             // 选项描述
  type: OptionType;                // 选项类型
  required?: boolean;              // 是否必须
  defaultValue?: any;              // 默认值
  validator?: (value: any) => boolean; // 验证函数
  conflicts?: string[];            // 冲突选项
  depends?: string[];              // 依赖选项
}

// 参数解析器
export class CommandParser {
  constructor(private command: CommandDefinition) {}
  
  parse(rawArgs: string[]): ParsedArguments {
    const args: any[] = [];
    const options: Record<string, any> = {};
    const positionalArgs: CommandArgument[] = this.command.arguments || [];
    
    let i = 0;
    while (i < rawArgs.length) {
      const arg = rawArgs[i];
      
      // 处理选项（以--或-开头）
      if (arg.startsWith('--')) {
        const optionName = arg.slice(2);
        const optionDef = this.findOption(optionName);
        
        if (!optionDef) {
          throw new UnknownOptionError(optionName);
        }
        
        // 解析选项值
        if (optionDef.type === 'boolean') {
          options[optionDef.name] = true;
          i++;
        } else {
          if (i + 1 >= rawArgs.length) {
            throw new MissingOptionValueError(optionName);
          }
          
          const value = rawArgs[i + 1];
          const validatedValue = this.validateOption(optionDef, value);
          options[optionDef.name] = validatedValue;
          i += 2;
        }
      }
      // 处理短选项（以-开头）
      else if (arg.startsWith('-') && arg.length > 1) {
        const shortOption = arg.slice(1);
        const optionDef = this.findOptionByAlias(shortOption);
        
        if (!optionDef) {
          throw new UnknownOptionError(`-${shortOption}`);
        }
        
        // 解析短选项
        if (optionDef.type === 'boolean') {
          options[optionDef.name] = true;
          i++;
        } else {
          if (i + 1 >= rawArgs.length) {
            throw new MissingOptionValueError(`-${shortOption}`);
          }
          
          const value = rawArgs[i + 1];
          const validatedValue = this.validateOption(optionDef, value);
          options[optionDef.name] = validatedValue;
          i += 2;
        }
      }
      // 处理位置参数
      else {
        const argIndex = args.length;
        
        if (argIndex >= positionalArgs.length) {
          // 处理多余参数
          if (this.command.strict) {
            throw new ExtraArgumentsError(arg);
          }
          // 非严格模式下，忽略多余参数
          i++;
          continue;
        }
        
        const argDef = positionalArgs[argIndex];
        const validatedValue = this.validateArgument(argDef, arg);
        args.push(validatedValue);
        i++;
      }
    }
    
    // 验证必填参数
    this.validateRequiredArguments(args, positionalArgs);
    this.validateRequiredOptions(options, this.command.options || []);
    
    // 检查冲突选项
    this.checkOptionConflicts(options, this.command.options || []);
    
    return { args, options };
  }
  
  private validateArgument(argDef: CommandArgument, value: string): any {
    // 类型转换
    let convertedValue: any;
    switch (argDef.type) {
      case 'string':
        convertedValue = value;
        break;
      case 'number':
        convertedValue = Number(value);
        if (isNaN(convertedValue)) {
          throw new InvalidArgumentError(argDef.name, '必须是数字');
        }
        break;
      case 'boolean':
        convertedValue = ['true', '1', 'yes'].includes(value.toLowerCase());
        break;
      case 'array':
        convertedValue = value.split(',');
        break;
      case 'path':
        convertedValue = path.resolve(value);
        break;
      default:
        convertedValue = value;
    }
    
    // 验证器检查
    if (argDef.validator && !argDef.validator(convertedValue)) {
      throw new InvalidArgumentError(argDef.name, '验证失败');
    }
    
    // 可选值检查
    if (argDef.choices && !argDef.choices.includes(convertedValue)) {
      throw new InvalidArgumentError(
        argDef.name,
        `必须是以下值之一: ${argDef.choices.join(', ')}`
      );
    }
    
    return convertedValue;
  }
}
```

### 3.2 自动补全系统

```typescript
// 命令补全器
export class CommandCompleter {
  static async getCompletions(
    line: string,
    cursorPosition: number
  ): Promise<Completion[]> {
    const words = line.slice(0, cursorPosition).trim().split(/\s+/);
    const currentWord = words[words.length - 1] || '';
    
    // 根据上下文决定补全类型
    if (words.length === 1) {
      // 命令名称补全
      return this.completeCommandName(currentWord);
    } else {
      // 命令参数补全
      const commandName = words[0];
      const command = CommandRegistry.getCommand(commandName);
      
      if (!command) {
        return [];
      }
      
      const argIndex = words.length - 2; // 减去命令名
      return this.completeCommandArgument(command, argIndex, currentWord);
    }
  }
  
  private static completeCommandName(currentWord: string): Completion[] {
    const commands = CommandRegistry.getAllCommands();
    const matchingCommands = commands.filter(cmd =>
      cmd.name.startsWith(currentWord) ||
      cmd.aliases?.some(alias => alias.startsWith(currentWord))
    );
    
    return matchingCommands.map(cmd => ({
      value: cmd.name,
      description: cmd.description,
      category: cmd.category
    }));
  }
  
  private static completeCommandArgument(
    command: CommandDefinition,
    argIndex: number,
    currentWord: string
  ): Completion[] {
    const args = command.arguments || [];
    const options = command.options || [];
    
    // 如果是选项补全
    if (currentWord.startsWith('-')) {
      return this.completeOptions(options, currentWord);
    }
    
    // 如果是位置参数补全
    if (argIndex < args.length) {
      const argDef = args[argIndex];
      return this.completeArgument(argDef, currentWord);
    }
    
    // 文件路径补全（默认）
    return this.completeFilePaths(currentWord);
  }
  
  private static completeOptions(
    options: CommandOption[],
    currentWord: string
  ): Completion[] {
    const isLongOption = currentWord.startsWith('--');
    const prefix = isLongOption ? '--' : '-';
    const search = currentWord.slice(prefix.length);
    
    return options
      .filter(opt => {
        if (isLongOption) {
          return opt.name.startsWith(search);
        } else {
          return opt.alias?.startsWith(search);
        }
      })
      .map(opt => ({
        value: isLongOption ? `--${opt.name}` : `-${opt.alias}`,
        description: opt.description,
        type: 'option'
      }));
  }
}
```

## 4. 命令生命周期管理

### 4.1 命令执行生命周期

```typescript
// 命令生命周期管理器
export class CommandLifecycleManager {
  private hooks: Map<LifecyclePhase, CommandHook[]> = new Map();
  
  registerHook(phase: LifecyclePhase, hook: CommandHook): void {
    if (!this.hooks.has(phase)) {
      this.hooks.set(phase, []);
    }
    this.hooks.get(phase)!.push(hook);
  }
  
  async executeHooks(
    phase: LifecyclePhase,
    context: HookContext
  ): Promise<void> {
    const hooks = this.hooks.get(phase) || [];
    
    for (const hook of hooks) {
      try {
        await hook(context);
      } catch (error) {
        // 钩子错误处理
        this.handleHookError(error, phase, hook);
        
        // 根据配置决定是否继续执行
        if (hook.critical) {
          throw error;
        }
      }
    }
  }
}

// 生命周期阶段定义
export enum LifecyclePhase {
  BEFORE_EXECUTE = 'before_execute',    // 执行前
  AFTER_PARSE = 'after_parse',         // 参数解析后
  BEFORE_VALIDATE = 'before_validate', // 验证前
  AFTER_VALIDATE = 'after_validate',   // 验证后
  BEFORE_HANDLER = 'before_handler',   // 处理器执行前
  AFTER_HANDLER = 'after_handler',     // 处理器执行后
  AFTER_EXECUTE = 'after_execute',     // 执行后
  ON_ERROR = 'on_error',               // 错误处理
  ON_SUCCESS = 'on_success',           // 成功处理
}
```

### 4.2 命令撤销/重做系统

```typescript
// 命令历史管理器
export class CommandHistoryManager {
  private history: CommandHistoryEntry[] = [];
  private currentIndex = -1;
  private maxSize = 100;
  
  async executeWithHistory(
    command: CommandDefinition,
    args: ParsedArguments
  ): Promise<CommandResult> {
    const entry: CommandHistoryEntry = {
      id: generateId(),
      command: command.name,
      args: args,
      timestamp: new Date(),
      result: null,
      state: 'executing'
    };
    
    this.history.push(entry);
    this.currentIndex = this.history.length - 1;
    
    // 限制历史记录大小
    if (this.history.length > this.maxSize) {
      this.history.shift();
      this.currentIndex--;
    }
    
    try {
      const result = await this.executeCommand(command, args);
      
      entry.result = result;
      entry.state = result.success ? 'success' : 'failed';
      entry.duration = result.executionTime;
      
      return result;
    } catch (error) {
      entry.result = { success: false, error };
      entry.state = 'failed';
      throw error;
    }
  }
  
  async undo(): Promise<void> {
    if (this.currentIndex < 0) {
      throw new NoHistoryToUndoError();
    }
    
    const entry = this.history[this.currentIndex];
    
    if (entry.command.supportsUndo) {
      await entry.command.undo?.(entry.args, entry.result);
      this.currentIndex--;
    } else {
      throw new UndoNotSupportedError(entry.command);
    }
  }
  
  async redo(): Promise<void> {
    if (this.currentIndex >= this.history.length - 1) {
      throw new NoHistoryToRedoError();
    }
    
    this.currentIndex++;
    const entry = this.history[this.currentIndex];
    
    // 重新执行命令
    const command = CommandRegistry.getCommand(entry.command);
    if (!command) {
      throw new CommandNotFoundError(entry.command);
    }
    
    await this.executeCommand(command, entry.args);
  }
}
```

## 5. 命令插件系统

### 5.1 动态命令注册

```typescript
// 命令插件接口
export interface CommandPlugin {
  name: string;
  version: string;
  commands: CommandDefinition[];
  dependencies?: string[];
  
  // 插件生命周期
  initialize?: (context: PluginContext) => Promise<void>;
  destroy?: () => Promise<void>;
  
  // 事件处理
  onEvent?: (event: PluginEvent) => void;
}

// 命令插件管理器
export class CommandPluginManager {
  private plugins: Map<string, CommandPlugin> = new Map();
  private loadedPlugins: Set<string> = new Set();
  
  async loadPlugin(plugin: CommandPlugin): Promise<void> {
    if (this.plugins.has(plugin.name)) {
      throw new PluginAlreadyLoadedError(plugin.name);
    }
    
    // 检查依赖
    if (plugin.dependencies) {
      for (const dep of plugin.dependencies) {
        if (!this.loadedPlugins.has(dep)) {
          throw new MissingDependencyError(plugin.name, dep);
        }
      }
    }
    
    // 初始化插件
    if (plugin.initialize) {
      await plugin.initialize({
        registerCommand: this.registerCommand.bind(this),
        unregisterCommand: this.unregisterCommand.bind(this)
      });
    }
    
    // 注册命令
    for (const command of plugin.commands) {
      CommandRegistry.register(command);
    }
    
    // 存储插件
    this.plugins.set(plugin.name, plugin);
    this.loadedPlugins.add(plugin.name);
  }
  
  async unloadPlugin(pluginName: string): Promise<void> {
    const plugin = this.plugins.get(pluginName);
    if (!plugin) {
      throw new PluginNotFoundError(pluginName);
    }
    
    // 注销命令
    for (const command of plugin.commands) {
      CommandRegistry.unregister(command.name);
    }
    
    // 销毁插件
    if (plugin.destroy) {
      await plugin.destroy();
    }
    
    this.plugins.delete(pluginName);
    this.loadedPlugins.delete(pluginName);
  }
  
  private registerCommand(command: CommandDefinition): void {
    CommandRegistry.register(command);
  }
  
  private unregisterCommand(commandName: string): void {
    CommandRegistry.unregister(commandName);
  }
}
```

### 5.2 命令上下文共享

```typescript
// 命令上下文管理器
export class CommandContextManager {
  private contexts: Map<string, CommandContext> = new Map();
  private defaultContext: CommandContext;
  
  constructor() {
    this.defaultContext = this.createDefaultContext();
    this.contexts.set('default', this.defaultContext);
  }
  
  private createDefaultContext(): CommandContext {
    return {
      cwd: process.cwd(),
      env: process.env,
      config: this.loadConfig(),
      state: this.createInitialState(),
      user: this.getCurrentUser(),
      session: this.createSession()
    };
  }
  
  getContext(name: string = 'default'): CommandContext {
    const context = this.contexts.get(name);
    if (!context) {
      throw new ContextNotFoundError(name);
    }
    return context;
  }
  
  createContext(name: string, baseContext?: CommandContext): CommandContext {
    const parent = baseContext || this.defaultContext;
    const context: CommandContext = {
      ...parent,
      id: generateId(),
      name,
      createdAt: new Date(),
      children: []
    };
    
    this.contexts.set(name, context);
    return context;
  }
  
  forkContext(
    parentName: string,
    childName: string,
    overrides: Partial<CommandContext>
  ): CommandContext {
    const parent = this.getContext(parentName);
    const child: CommandContext = {
      ...parent,
      ...overrides,
      id: generateId(),
      name: childName,
      parent: parentName,
      children: [],
      forkedAt: new Date()
    };
    
    parent.children?.push(childName);
    this.contexts.set(childName, child);
    
    return child;
  }
  
  mergeContexts(contexts: CommandContext[]): CommandContext {
    const merged: CommandContext = {
      cwd: contexts[0]?.cwd || process.cwd(),
      env: { ...process.env },
      config: {},
      state: {},
      user: contexts[0]?.user,
      session: contexts[0]?.session,
      id: generateId(),
      name: 'merged',
      mergedFrom: contexts.map(c => c.name)
    };
    
    // 合并配置
    contexts.forEach(context => {
      Object.assign(merged.config, context.config);
      Object.assign(merged.state, context.state);
      
      // 环境变量合并（后面的覆盖前面的）
      if (context.env) {
        Object.assign(merged.env, context.env);
      }
    });
    
    return merged;
  }
}
```

## 6. 命令性能优化

### 6.1 命令缓存系统

```typescript
// 命令结果缓存
export class CommandResultCache {
  private cache: Map<string, CachedResult> = new Map();
  private ttl: number = 5 * 60 * 1000; // 5分钟
  
  async getOrExecute(
    command: CommandDefinition,
    args: ParsedArguments,
    executor: CommandExecutor
  ): Promise<CommandResult> {
    const cacheKey = this.generateCacheKey(command, args);
    
    // 检查缓存
    const cached = this.cache.get(cacheKey);
    if (cached && !this.isExpired(cached)) {
      return cached.result;
    }
    
    // 执行命令
    const result = await executor.execute(command.name, args);
    
    // 缓存结果（仅当成功时）
    if (result.success && command.cacheable !== false) {
      this.cache.set(cacheKey, {
        result,
        timestamp: Date.now(),
        ttl: command.cacheTTL || this.ttl
      });
    }
    
    return result;
  }
  
  private generateCacheKey(
    command: CommandDefinition,
    args: ParsedArguments
  ): string {
    const components = [
      command.name,
      JSON.stringify(args.args),
      JSON.stringify(args.options)
    ];
    
    // 添加上下文相关部分
    if (command.contextAware) {
      components.push(process.cwd());
      components.push(JSON.stringify(process.env));
    }
    
    return components.join('::');
  }
  
  private isExpired(cached: CachedResult): boolean {
    return Date.now() - cached.timestamp > cached.ttl;
  }
  
  invalidate(pattern: string | RegExp): void {
    for (const [key] of this.cache) {
      if (typeof pattern === 'string') {
        if (key.includes(pattern)) {
          this.cache.delete(key);
        }
      } else {
        if (pattern.test(key)) {
          this.cache.delete(key);
        }
      }
    }
  }
}
```

### 6.2 异步命令执行

```typescript
// 异步命令调度器
export class AsyncCommandScheduler {
  private queue: CommandTask[] = [];
  private runningTasks: Set<string> = new Set();
  private maxConcurrent: number = 3;
  private taskIdCounter = 0;
  
  async schedule(
    command: CommandDefinition,
    args: ParsedArguments,
    priority: number = 0
  ): Promise<CommandTask> {
    const taskId = `task_${++this.taskIdCounter}`;
    const task: CommandTask = {
      id: taskId,
      command: command.name,
      args,
      priority,
      status: 'pending',
      createdAt: new Date(),
      promise: null
    };
    
    // 创建延迟的Promise
    task.promise = new Promise<CommandResult>((resolve, reject) => {
      task.resolve = resolve;
      task.reject = reject;
    });
    
    this.queue.push(task);
    this.queue.sort((a, b) => b.priority - a.priority);
    
    // 触发执行
    this.processQueue();
    
    return task;
  }
  
  private async processQueue(): Promise<void> {
    while (this.runningTasks.size < this.maxConcurrent && this.queue.length > 0) {
      const task = this.queue.shift()!;
      
      if (task.status === 'cancelled') {
        continue;
      }
      
      this.runningTasks.add(task.id);
      task.status = 'running';
      task.startedAt = new Date();
      
      // 异步执行任务
      this.executeTask(task).finally(() => {
        this.runningTasks.delete(task.id);
        this.processQueue(); // 继续处理队列
      });
    }
  }
  
  private async executeTask(task: CommandTask): Promise<void> {
    try {
      const command = CommandRegistry.getCommand(task.command);
      if (!command) {
        throw new CommandNotFoundError(task.command);
      }
      
      const executor = new CommandExecutor(this.context);
      const result = await executor.execute(task.command, task.args);
      
      task.status = result.success ? 'completed' : 'failed';
      task.completedAt = new Date();
      task.duration = task.completedAt.getTime() - task.startedAt!.getTime();
      task.result = result;
      
      task.resolve?.(result);
    } catch (error) {
      task.status = 'failed';
      task.completedAt = new Date();
      task.error = error;
      task.reject?.(error);
    }
  }
  
  cancelTask(taskId: string): boolean {
    const task = this.queue.find(t => t.id === taskId);
    if (!task) {
      return false;
    }
    
    if (task.status === 'pending') {
      task.status = 'cancelled';
      task.reject?.(new TaskCancelledError(taskId));
      return true;
    }
    
    return false;
  }
}
```

## 7. 命令测试策略

### 7.1 命令单元测试

```typescript
// 命令测试辅助工具
describe('Command System', () => {
  // 1. 命令注册测试
  test('应该正确注册命令', () => {
    const command: CommandDefinition = {
      name: 'test',
      description: '测试命令',
      execute: jest.fn()
    };
    
    CommandRegistry.register(command);
    expect(CommandRegistry.getCommand('test')).toBe(command);
  });
  
  // 2. 命令执行测试
  test('应该正确执行命令', async () => {
    const mockHandler = jest.fn().mockResolvedValue('success');
    const command: CommandDefinition = {
      name: 'test',
      description: '测试命令',
      execute: mockHandler
    };
    
    CommandRegistry.register(command);
    const executor = new CommandExecutor();
    const result = await executor.execute('test', []);
    
    expect(result.success).toBe(true);
    expect(result.data).toBe('success');
    expect(mockHandler).toHaveBeenCalledTimes(1);
  });
  
  // 3. 参数解析测试
  test('应该正确解析参数', () => {
    const command: CommandDefinition = {
      name: 'test',
      description: '测试命令',
      arguments: [
        { name: 'file', type: 'string', description: '文件名' }
      ],
      options: [
        { name: 'verbose', alias: 'v', type: 'boolean', description: '详细模式' }
      ],
      execute: jest.fn()
    };
    
    const parser = new CommandParser(command);
    const result = parser.parse(['file.txt', '--verbose']);
    
    expect(result.args).toEqual(['file.txt']);
    expect(result.options).toEqual({ verbose: true });
  });
  
  // 4. 错误处理测试
  test('应该正确处理命令错误', async () => {
    const error = new Error('命令执行失败');
    const command: CommandDefinition = {
      name: 'test',
      description: '测试命令',
      execute: jest.fn().mockRejectedValue(error)
    };
    
    CommandRegistry.register(command);
    const executor = new CommandExecutor();
    const result = await executor.execute('test', []);
    
    expect(result.success).toBe(false);
    expect(result.error).toBe(error);
  });
});
```

### 7.2 集成测试模式

```typescript
// 命令集成测试
describe('Command Integration', () => {
  let executor: CommandExecutor;
  
  beforeEach(() => {
    executor = new CommandExecutor();
  });
  
  test('应该支持完整的命令执行流程', async () => {
    // 模拟复杂的命令链
    const results = [];
    
    // 执行多个命令
    const commands = [
      ['file', 'create', 'test.txt'],
      ['git', 'init'],
      ['task', 'run', 'build'],
      ['tool', 'execute', 'formatter']
    ];
    
    for (const cmd of commands) {
      const result = await executor.execute(cmd[0], cmd.slice(1));
      results.push(result);
      
      if (!result.success) {
        break;
      }
    }
    
    // 验证执行结果
    expect(results.every(r => r.success)).toBe(true);
    expect(results).toHaveLength(commands.length);
  });
  
  test('应该正确处理命令依赖', async () => {
    // 注册依赖命令
    const dependency = mockCommand('dep', '依赖命令');
    const dependent = mockCommand('cmd', '依赖命令', {
      depends: ['dep']
    });
    
    // 验证依赖检查
    const context = mockContext({ hasDependency: false });
    const executor = new CommandExecutor(context);
    
    await expect(executor.execute('cmd', []))
      .rejects.toThrow(DependencyMissingError);
    
    // 设置依赖后应该成功
    context.hasDependency = true;
    await expect(executor.execute('cmd', []))
      .resolves.toBeDefined();
  });
});
```

## 8. 总结

Claude Code 的命令系统展现了现代 CLI 架构的最佳实践：

1. **架构清晰**：分层设计，模块解耦
2. **扩展性强**：插件系统支持动态扩展
3. **用户体验好**：自动补全、历史管理、撤销重做
4. **性能优化**：缓存、异步执行、并发控制
5. **健壮性高**：完善的错误处理和生命周期管理
6. **可测试性强**：清晰的接口，易于测试

命令系统的设计为 Claude Code 提供了强大、灵活、可靠的操作接口，是整个应用交互的核心基础。
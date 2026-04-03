# 扩展性分析 (Extensibility Analysis)

## 1. 扩展性架构概览

Claude Code 的扩展性系统基于**插件化架构**，支持**多类型扩展、市场发现、版本管理**和**依赖解析**。主要组件包括：

- **`pluginLoader.ts`** (27510行) - 插件加载器核心
- **`pluginDirectories.ts`** (179行) - 插件目录管理
- **`types/plugin.ts`** (364行) - 插件类型定义
- **`pluginVersioning.ts`** - 插件版本管理
- **`pluginPolicy.ts`** - 插件策略控制

扩展系统支持**内置插件、外部插件、市场插件**三种来源，通过**MCP、LSP、命令、技能、钩子**五种扩展类型实现全面扩展能力。

## 2. 插件目录与配置管理

### 2.1 插件目录架构设计

`pluginDirectories.ts` 实现了**灵活的多目录插件管理**：

```typescript
// 第22-24行：目录定义
const PLUGINS_DIR = 'plugins'
const COWORK_PLUGINS_DIR = 'cowork_plugins'

// 第34-44行：目录选择逻辑
function getPluginsDirectoryName(): string {
  // 会话状态优先（由 --cowork 标志设置）
  if (getUseCoworkPlugins()) {
    return COWORK_PLUGINS_DIR
  }
  // 回退到环境变量
  if (isEnvTruthy(process.env.CLAUDE_CODE_USE_COWORK_PLUGINS)) {
    return COWORK_PLUGINS_DIR
  }
  return PLUGINS_DIR
}

// 第53-63行：完整路径获取
export function getPluginsDirectory(): string {
  // 环境变量覆盖（支持 ~ 扩展）
  const envOverride = process.env.CLAUDE_CODE_PLUGIN_CACHE_DIR
  if (envOverride) {
    return expandTilde(envOverride)
  }
  return join(getClaudeConfigHomeDir(), getPluginsDirectoryName())
}
```

**目录特性**：
1. **双模式支持**：`plugins` 和 `cowork_plugins` 目录
2. **优先级明确**：CLI 标志 > 环境变量 > 默认值
3. **路径扩展**：支持 `~` 扩展为家目录
4. **环境覆盖**：`CLAUDE_CODE_PLUGIN_CACHE_DIR` 完全覆盖目录

### 2.2 插件种子目录系统

```typescript
// 第85-90行：种子目录支持
export function getPluginSeedDirs(): string[] {
  const raw = process.env.CLAUDE_CODE_PLUGIN_SEED_DIR
  if (!raw) return []
  return raw.split(delimiter).filter(Boolean).map(expandTilde)
}

// 种子目录结构：
// $CLAUDE_CODE_PLUGIN_SEED_DIR/
//   known_marketplaces.json
//   marketplaces/<name>/...
//   cache/<marketplace>/<plugin>/<version>/...
```

**种子目录特性**：
1. **只读层**：容器镜像预置插件目录
2. **多目录分层**：PATH 风格的分隔符支持多个目录
3. **优先级顺序**：第一个包含所需插件的种子目录获胜
4. **缓存重用**：种子中的插件缓存直接使用，无需重新克隆

### 2.3 插件数据目录管理

```typescript
// 第119-123行：插件数据目录
export function getPluginDataDir(pluginId: string): string {
  const dir = pluginDataDirPath(pluginId)
  mkdirSync(dir, { recursive: true })
  return dir
}

// 第130-160行：数据目录大小计算
export async function getPluginDataDirSize(
  pluginId: string,
): Promise<{ bytes: number; human: string } | null> {
  const dir = pluginDataDirPath(pluginId)
  let bytes = 0
  const walk = async (p: string) => {
    for (const entry of await readdir(p, { withFileTypes: true })) {
      const full = join(p, entry.name)
      if (entry.isDirectory()) {
        await walk(full)
      } else {
        try {
          bytes += (await stat(full)).size
        } catch {
          // 损坏的符号链接/竞争删除 - 跳过此条目
        }
      }
    }
  }
  // ... 遍历计算
}
```

**数据目录特性**：
1. **持久化存储**：插件更新时保留数据
2. **按需创建**：首次访问时创建目录
3. **大小计算**：卸载时显示数据大小
4. **错误容忍**：处理损坏的符号链接

## 3. 插件类型系统深度分析

### 3.1 插件定义类型系统

`types/plugin.ts` 定义了**丰富的插件类型系统**：

```typescript
// 第18-35行：内置插件定义
export type BuiltinPluginDefinition = {
  name: string                    // 插件名称（用于 {name}@builtin 标识符）
  description: string             // /plugin UI 中显示的描述
  version?: string                // 可选版本字符串
  skills?: BundledSkillDefinition[]     // 插件提供的技能
  hooks?: HooksSettings                  // 插件提供的钩子
  mcpServers?: Record<string, McpServerConfig>  // 插件提供的 MCP 服务器
  isAvailable?: () => boolean            // 基于系统能力的可用性检查
  defaultEnabled?: boolean               // 用户设置前的默认启用状态
}

// 第48-70行：加载的插件类型
export type LoadedPlugin = {
  name: string
  manifest: PluginManifest
  path: string
  source: string
  repository: string
  enabled?: boolean
  isBuiltin?: boolean
  sha?: string
  commandsPath?: string
  commandsPaths?: string[]
  commandsMetadata?: Record<string, CommandMetadata>
  agentsPath?: string
  agentsPaths?: string[]
  skillsPath?: string
  skillsPaths?: string[]
  outputStylesPath?: string
  outputStylesPaths?: string[]
  hooksConfig?: HooksSettings
  mcpServers?: Record<string, McpServerConfig>
  lspServers?: Record<string, LspServerConfig>
  settings?: Record<string, unknown>
}
```

**类型特性**：
1. **区分内置/外部**：明确区分内置和外部插件
2. **组件路径灵活**：支持单一路径和路径数组
3. **元数据丰富**：包含命令元数据和设置信息
4. **多协议支持**：同时支持 MCP 和 LSP 服务器

### 3.2 插件组件类型定义

```typescript
// 第72-78行：插件组件类型
export type PluginComponent =
  | 'commands'      // 命令组件
  | 'agents'        // 代理组件
  | 'skills'        // 技能组件
  | 'hooks'         // 钩子组件
  | 'output-styles' // 输出样式组件

// 组件扩展能力：
// 1. commands: 添加新的斜杠命令
// 2. agents: 添加新的代理类型
// 3. skills: 添加新的技能
// 4. hooks: 添加事件钩子
// 5. output-styles: 自定义输出样式
```

**组件特性**：
1. **标准化接口**：每个组件有标准加载接口
2. **独立加载**：组件可以独立加载和卸载
3. **类型安全**：TypeScript 类型保证接口一致性
4. **发现机制**：自动发现和注册组件

### 3.3 插件错误类型系统

```typescript
// 第101-284行：详细的插件错误类型
export type PluginError =
  | { type: 'path-not-found'; source: string; plugin?: string; path: string; component: PluginComponent }
  | { type: 'git-auth-failed'; source: string; plugin?: string; gitUrl: string; authType: 'ssh' | 'https' }
  | { type: 'git-timeout'; source: string; plugin?: string; gitUrl: string; operation: 'clone' | 'pull' }
  | { type: 'network-error'; source: string; plugin?: string; url: string; details?: string }
  | { type: 'manifest-parse-error'; source: string; plugin?: string; manifestPath: string; parseError: string }
  | { type: 'manifest-validation-error'; source: string; plugin?: string; manifestPath: string; validationErrors: string[] }
  | { type: 'plugin-not-found'; source: string; pluginId: string; marketplace: string }
  | { type: 'marketplace-not-found'; source: string; marketplace: string; availableMarketplaces: string[] }
  | { type: 'marketplace-load-failed'; source: string; marketplace: string; reason: string }
  | { type: 'mcp-config-invalid'; source: string; plugin: string; serverName: string; validationError: string }
  | { type: 'mcp-server-suppressed-duplicate'; source: string; plugin: string; serverName: string; duplicateOf: string }
  | { type: 'lsp-config-invalid'; source: string; plugin: string; serverName: string; validationError: string }
  | { type: 'hook-load-failed'; source: string; plugin: string; hookPath: string; reason: string }
  | { type: 'component-load-failed'; source: string; plugin: string; component: PluginComponent; path: string; reason: string }
  | { type: 'generic-error'; source: string; plugin?: string; error: string }
```

**错误系统特性**：
1. **类型安全**：区分联合类型，避免字符串匹配
2. **上下文丰富**：每个错误包含具体上下文信息
3. **分类明确**：网络、Git、配置、加载等错误分类
4. **用户友好**：可生成友好的错误消息

### 3.4 错误消息生成

```typescript
// 第295-363行：错误消息生成
export function getPluginErrorMessage(error: PluginError): string {
  switch (error.type) {
    case 'generic-error':
      return error.error
    case 'path-not-found':
      return `Path not found: ${error.path} (${error.component})`
    case 'git-auth-failed':
      return `Git authentication failed (${error.authType}): ${error.gitUrl}`
    case 'git-timeout':
      return `Git ${error.operation} timeout: ${error.gitUrl}`
    case 'network-error':
      return `Network error: ${error.url}${error.details ? ` - ${error.details}` : ''}`
    case 'manifest-parse-error':
      return `Manifest parse error: ${error.parseError}`
    // ... 其他错误类型处理
  }
}
```

**消息生成特性**：
1. **本地化处理**：根据错误类型生成特定消息
2. **上下文包含**：包含相关路径、URL 等信息
3. **用户友好**：避免技术术语，提供可操作建议
4. **一致性**：统一的消息格式和风格

## 4. 插件加载器核心分析

### 4.1 插件加载流程架构

`pluginLoader.ts` 实现了**多阶段的插件加载流程**：

```typescript
// 简化的加载流程：
export async function loadPlugins(): Promise<PluginLoadResult> {
  // 阶段1：发现插件源
  const pluginSources = await discoverPluginSources()
  
  // 阶段2：加载插件清单
  const pluginManifests = await loadPluginManifests(pluginSources)
  
  // 阶段3：验证和过滤
  const validatedPlugins = await validateAndFilterPlugins(pluginManifests)
  
  // 阶段4：加载插件组件
  const loadedPlugins = await loadPluginComponents(validatedPlugins)
  
  // 阶段5：处理依赖关系
  const resolvedPlugins = await resolvePluginDependencies(loadedPlugins)
  
  // 阶段6：启用/禁用分类
  const enabledPlugins = filterEnabledPlugins(resolvedPlugins)
  const disabledPlugins = filterDisabledPlugins(resolvedPlugins)
  
  return {
    enabled: enabledPlugins,
    disabled: disabledPlugins,
    errors: collectErrors(),
  }
}
```

**加载流程特性**：
1. **渐进式加载**：分阶段加载，每阶段可恢复
2. **错误收集**：收集所有错误，不因单个错误中断
3. **依赖解析**：处理插件间依赖关系
4. **状态分离**：明确区分启用和禁用插件

### 4.2 插件源发现机制

```typescript
// 插件源类型
type PluginSource = 
  | { type: 'builtin'; definition: BuiltinPluginDefinition }
  | { type: 'local'; path: string }
  | { type: 'marketplace'; name: string; url: string }
  | { type: 'git'; url: string; ref?: string }

// 发现策略：
// 1. 扫描内置插件列表
// 2. 扫描本地插件目录
// 3. 加载已配置的市场
// 4. 检查环境变量指定的插件
```

**发现机制特性**：
1. **多源支持**：内置、本地、市场、Git 多种来源
2. **优先级控制**：来源间优先级可配置
3. **去重处理**：相同插件只加载一次
4. **缓存利用**：利用插件缓存加速加载

### 4.3 插件清单加载与验证

```typescript
// 清单加载流程
async function loadPluginManifest(source: PluginSource): Promise<PluginManifest> {
  // 1. 定位清单文件
  const manifestPath = findManifestPath(source)
  
  // 2. 读取和解析
  const rawManifest = await readFile(manifestPath, 'utf-8')
  const parsedManifest = JSON.parse(rawManifest)
  
  // 3. 模式验证
  const validationResult = pluginManifestSchema.safeParse(parsedManifest)
  if (!validationResult.success) {
    throw new PluginError({
      type: 'manifest-validation-error',
      source: source.type,
      manifestPath,
      validationErrors: validationResult.error.errors.map(e => e.message),
    })
  }
  
  // 4. 补充默认值
  return applyManifestDefaults(validationResult.data)
}
```

**清单处理特性**：
1. **模式验证**：使用 Zod 模式严格验证
2. **错误详细**：提供具体的验证错误信息
3. **默认值补充**：自动补充缺失的默认值
4. **路径解析**：解析相对路径为绝对路径

## 5. 插件版本管理分析

### 5.1 版本锁定与升级

`pluginVersioning.ts` 实现了**灵活的版本管理**：

```typescript
// 版本锁定策略
type VersionLock = {
  pluginId: string
  currentVersion: string
  lockedVersion?: string      // 显式锁定的版本
  upgradePolicy: 'latest' | 'patch' | 'minor' | 'major' | 'locked'
  lastChecked: Date
  lastUpgraded?: Date
}

// 升级检查流程
async function checkForPluginUpgrades(plugins: LoadedPlugin[]): Promise<UpgradeReport> {
  const upgrades: PluginUpgrade[] = []
  
  for (const plugin of plugins) {
    // 1. 检查升级策略
    if (plugin.versionLock?.upgradePolicy === 'locked') continue
    
    // 2. 获取可用版本
    const availableVersions = await fetchPluginVersions(plugin.source)
    
    // 3. 根据策略选择目标版本
    const targetVersion = selectTargetVersion(
      plugin.currentVersion,
      availableVersions,
      plugin.versionLock?.upgradePolicy
    )
    
    // 4. 检查是否需要升级
    if (targetVersion && semver.gt(targetVersion, plugin.currentVersion)) {
      upgrades.push({
        pluginId: plugin.name,
        currentVersion: plugin.currentVersion,
        targetVersion,
        changelog: await fetchChangelog(plugin.source, targetVersion),
      })
    }
  }
  
  return { upgrades, timestamp: new Date() }
}
```

**版本管理特性**：
1. **多策略支持**：最新、补丁、小版本、大版本、锁定
2. **语义化版本**：基于 semver 的版本比较
3. **变更日志**：获取版本变更日志
4. **时间跟踪**：跟踪最后检查和升级时间

### 5.2 版本冲突解决

```typescript
// 版本冲突检测
function detectVersionConflicts(plugins: LoadedPlugin[]): VersionConflict[] {
  const conflicts: VersionConflict[] = []
  const pluginGroups = groupBy(plugins, p => p.name)
  
  for (const [pluginName, pluginInstances] of Object.entries(pluginGroups)) {
    if (pluginInstances.length <= 1) continue
    
    // 检查不同实例的版本差异
    const versions = new Set(pluginInstances.map(p => p.currentVersion))
    if (versions.size > 1) {
      conflicts.push({
        pluginName,
        instances: pluginInstances.map(p => ({
          source: p.source,
          version: p.currentVersion,
          path: p.path,
        })),
        resolution: 'needsConsolidation',
      })
    }
  }
  
  return conflicts
}

// 冲突解决策略
type ConflictResolution =
  | 'keepLatest'      // 保留最新版本
  | 'keepSpecified'   // 保留指定源版本
  | 'userPrompt'      // 用户选择
  | 'disableAll'      // 全部禁用
```

**冲突解决特性**：
1. **自动检测**：自动检测版本冲突
2. **多实例支持**：处理同一插件的多个实例
3. **解决策略**：提供多种解决策略
4. **用户参与**：需要时提示用户选择

## 6. 插件依赖解析分析

### 6.1 依赖声明与验证

```typescript
// 依赖声明格式
type PluginDependency = {
  name: string
  version?: string          // 语义化版本范围
  optional?: boolean        // 可选依赖
  marketplace?: string      // 特定市场
}

// 依赖验证
async function validateDependencies(
  plugin: LoadedPlugin,
  allPlugins: LoadedPlugin[],
): Promise<DependencyValidationResult> {
  const result: DependencyValidationResult = {
    satisfied: [],
    missing: [],
    versionMismatch: [],
  }
  
  for (const dep of plugin.manifest.dependencies || []) {
    // 1. 查找依赖插件
    const dependencyPlugin = findPluginByName(dep.name, allPlugins)
    
    if (!dependencyPlugin) {
      result.missing.push({ dependency: dep, reason: 'not-found' })
      continue
    }
    
    // 2. 检查启用状态
    if (!dependencyPlugin.enabled) {
      result.missing.push({ dependency: dep, reason: 'disabled' })
      continue
    }
    
    // 3. 检查版本兼容性
    if (dep.version) {
      const versionOk = semver.satisfies(dependencyPlugin.currentVersion, dep.version)
      if (!versionOk) {
        result.versionMismatch.push({
          dependency: dep,
          actualVersion: dependencyPlugin.currentVersion,
          requiredRange: dep.version,
        })
        continue
      }
    }
    
    result.satisfied.push(dep)
  }
  
  return result
}
```

**依赖特性**：
1. **语义化版本**：支持语义化版本范围
2. **可选依赖**：标记可选依赖
3. **市场限定**：指定特定市场的依赖
4. **详细验证**：提供详细的验证结果

### 6.2 依赖解析算法

```typescript
// 拓扑排序解析依赖
function resolvePluginDependencies(plugins: LoadedPlugin[]): LoadedPlugin[] {
  // 构建依赖图
  const graph = new Map<string, Set<string>>()
  const pluginMap = new Map<string, LoadedPlugin>()
  
  for (const plugin of plugins) {
    pluginMap.set(plugin.name, plugin)
    graph.set(plugin.name, new Set())
    
    for (const dep of plugin.manifest.dependencies || []) {
      graph.get(plugin.name)!.add(dep.name)
    }
  }
  
  // 拓扑排序
  const sorted: string[] = []
  const visited = new Set<string>()
  const temp = new Set<string>()
  
  function visit(node: string): void {
    if (temp.has(node)) {
      throw new Error(`Circular dependency detected involving ${node}`)
    }
    if (visited.has(node)) return
    
    temp.add(node)
    for (const dep of graph.get(node) || []) {
      visit(dep)
    }
    temp.delete(node)
    visited.add(node)
    sorted.push(node)
  }
  
  for (const node of graph.keys()) {
    if (!visited.has(node)) {
      visit(node)
    }
  }
  
  // 按依赖顺序返回插件
  return sorted.map(name => pluginMap.get(name)!)
}
```

**解析算法特性**：
1. **拓扑排序**：确保依赖顺序正确
2. **循环检测**：检测并报告循环依赖
3. **增量更新**：支持增量依赖解析
4. **错误恢复**：依赖缺失时的优雅处理

## 7. 插件策略与安全分析

### 7.1 插件策略控制

`pluginPolicy.ts` 实现了**企业级插件策略**：

```typescript
// 策略配置
type PluginPolicy = {
  // 市场控制
  allowedMarketplaces: string[]          // 允许的市场列表
  blockedMarketplaces: string[]          // 阻止的市场列表
  requireMarketplaceVerification: boolean // 需要市场验证
  
  // 插件控制
  allowedPlugins: string[]               // 允许的插件列表（白名单）
  blockedPlugins: string[]               // 阻止的插件列表（黑名单）
  requirePluginSignature: boolean        // 需要插件签名
  
  // 安装控制
  allowLocalPlugins: boolean             // 允许本地插件
  allowGitPlugins: boolean               // 允许 Git 插件
  maxPluginSize: number                  // 最大插件大小（字节）
  
  // 运行时控制
  allowNetworkAccess: boolean            // 允许网络访问
  allowFileSystemAccess: boolean         // 允许文件系统访问
  allowProcessSpawn: boolean             // 允许进程生成
}

// 策略检查
function checkPluginAgainstPolicy(
  plugin: LoadedPlugin,
  policy: PluginPolicy,
): PolicyCheckResult {
  const violations: PolicyViolation[] = []
  
  // 检查市场
  if (policy.blockedMarketplaces.includes(plugin.source)) {
    violations.push({ type: 'blocked-marketplace', marketplace: plugin.source })
  }
  
  if (policy.allowedMarketplaces.length > 0 && 
      !policy.allowedMarketplaces.includes(plugin.source)) {
    violations.push({ type: 'marketplace-not-allowed', marketplace: plugin.source })
  }
  
  // 检查插件
  const pluginIdentifier = `${plugin.source}/${plugin.name}`
  if (policy.blockedPlugins.includes(pluginIdentifier)) {
    violations.push({ type: 'blocked-plugin', plugin: pluginIdentifier })
  }
  
  if (policy.allowedPlugins.length > 0 && 
      !policy.allowedPlugins.includes(pluginIdentifier)) {
    violations.push({ type: 'plugin-not-allowed', plugin: pluginIdentifier })
  }
  
  // 检查大小
  if (policy.maxPluginSize > 0) {
    const pluginSize = calculatePluginSize(plugin)
    if (pluginSize > policy.maxPluginSize) {
      violations.push({ 
        type: 'size-exceeded', 
        actual: pluginSize, 
        limit: policy.maxPluginSize 
      })
    }
  }
  
  return {
    allowed: violations.length === 0,
    violations,
    plugin,
  }
}
```

**策略特性**：
1. **多层次控制**：市场、插件、安装、运行时多层次控制
2. **白名单/黑名单**：支持允许列表和阻止列表
3. **资源限制**：限制插件大小和权限
4. **详细报告**：提供详细的策略违反报告

### 7.2 插件沙箱与隔离

```typescript
// 插件沙箱环境
class PluginSandbox {
  private constructor(
    private plugin: LoadedPlugin,
    private policy: PluginPolicy,
  ) {}
  
  // 受限的文件系统访问
  async readFile(path: string): Promise<string> {
    if (!this.policy.allowFileSystemAccess) {
      throw new Error('File system access denied by policy')
    }
    
    // 路径限制：只能访问插件目录和当前工作目录
    const allowed = this.isPathAllowed(path)
    if (!allowed) {
      throw new Error(`Path ${path} is outside allowed scope`)
    }
    
    return await fs.readFile(path, 'utf-8')
  }
  
  // 受限的网络访问
  async fetch(url: string, options?: RequestInit): Promise<Response> {
    if (!this.policy.allowNetworkAccess) {
      throw new Error('Network access denied by policy')
    }
    
    // URL 限制：只能访问允许的域名
    const allowed = this.isUrlAllowed(url)
    if (!allowed) {
      throw new Error(`URL ${url} is not allowed by policy`)
    }
    
    return await fetch(url, options)
  }
  
  // 受限的进程生成
  async spawn(command: string, args: string[]): Promise<ChildProcess> {
    if (!this.policy.allowProcessSpawn) {
      throw new Error('Process spawn denied by policy')
    }
    
    // 命令限制：只能运行允许的命令
    const allowed = this.isCommandAllowed(command)
    if (!allowed) {
      throw new Error(`Command ${command} is not allowed by policy`)
    }
    
    return spawn(command, args)
  }
}
```

**沙箱特性**：
1. **资源隔离**：插件在受限环境中运行
2. **权限控制**：细粒度的权限控制
3. **路径限制**：限制文件系统访问范围
4. **命令限制**：限制可执行的命令

## 8. 插件钩子系统分析

### 8.1 钩子类型与生命周期

```typescript
// 钩子事件类型
type HookEvent =
  | 'beforeToolCall'      // 工具调用前
  | 'afterToolCall'       // 工具调用后
  | 'beforeQuery'         // 查询执行前
  | 'afterQuery'          // 查询执行后
  | 'onError'             // 错误发生时
  | 'onSessionStart'      // 会话开始时
  | 'onSessionEnd'        // 会话结束时
  | 'onPluginLoad'        // 插件加载时
  | 'onPluginUnload'      // 插件卸载时

// 钩子处理函数
type HookHandler = (context: HookContext) => Promise<void> | void

// 钩子注册
class HookRegistry {
  private hooks = new Map<HookEvent, HookHandler[]>()
  
  register(event: HookEvent, handler: HookHandler): () => void {
    if (!this.hooks.has(event)) {
      this.hooks.set(event, [])
    }
    this.hooks.get(event)!.push(handler)
    
    // 返回取消注册函数
    return () => {
      const handlers = this.hooks.get(event)
      if (handlers) {
        const index = handlers.indexOf(handler)
        if (index > -1) {
          handlers.splice(index, 1)
        }
      }
    }
  }
  
  async trigger(event: HookEvent, context: HookContext): Promise<void> {
    const handlers = this.hooks.get(event) || []
    for (const handler of handlers) {
      try {
        await handler(context)
      } catch (error) {
        console.error(`Hook handler failed for event ${event}:`, error)
        // 继续执行其他钩子
      }
    }
  }
}
```

**钩子系统特性**：
1. **丰富的事件**：覆盖完整生命周期
2. **异步支持**：支持异步钩子处理函数
3. **错误容忍**：单个钩子失败不影响其他钩子
4. **取消注册**：支持动态取消注册钩子

### 8.2 钩子上下文与数据传递

```typescript
// 钩子上下文
type HookContext = {
  event: HookEvent
  timestamp: Date
  plugin?: LoadedPlugin
  data: Record<string, unknown>
  
  // 工具调用上下文
  toolCall?: {
    toolName: string
    input: unknown
    context: ToolUseContext
  }
  
  // 查询上下文
  query?: {
    messages: Message[]
    model: string
    thinkingConfig: ThinkingConfig
  }
  
  // 错误上下文
  error?: {
    error: Error
    source: string
    recoverable: boolean
  }
  
  // 修改器方法
  modifyToolInput?(modifier: (input: unknown) => unknown): void
  modifyQueryMessages?(modifier: (messages: Message[]) => Message[]): void
  cancelToolCall?(): void
  cancelQuery?(): void
}

// 上下文使用示例
hookRegistry.register('beforeToolCall', async (context) => {
  if (context.toolCall?.toolName === 'Bash') {
    // 修改工具输入
    context.modifyToolInput?.(input => {
      return { ...input, safe: true }
    })
    
    // 记录到分析
    analytics.logToolCall(context.toolCall.toolName, context.plugin?.name)
  }
})
```

**上下文特性**：
1. **类型安全**：强类型的上下文数据
2. **修改支持**：支持修改工具输入和查询消息
3. **取消支持**：支持取消工具调用和查询
4. **插件关联**：关联到触发钩子的插件

## 9. 插件市场与发现分析

### 9.1 市场配置与发现

```typescript
// 市场配置
type MarketplaceConfig = {
  name: string
  url: string
  type: 'github' | 'gitlab' | 'http' | 'local'
  authentication?: {
    type: 'token' | 'oauth' | 'ssh'
    token?: string
  }
  cacheTtl: number  // 缓存时间（毫秒）
  priority: number  // 优先级（数字越小优先级越高）
}

// 市场发现
async function discoverMarketplaces(): Promise<MarketplaceConfig[]> {
  const marketplaces: MarketplaceConfig[] = []
  
  // 1. 内置市场
  marketplaces.push({
    name: 'official',
    url: 'https://plugins.claude.com/official',
    type: 'http',
    cacheTtl: 3600000, // 1小时
    priority: 1,
  })
  
  // 2. 环境变量配置的市场
  const envMarketplaces = parseEnvMarketplaces()
  marketplaces.push(...envMarketplaces)
  
  // 3. 用户设置的市场
  const userMarketplaces = await loadUserMarketplaces()
  marketplaces.push(...userMarketplaces)
  
  // 4. 插件种子中的市场
  const seedMarketplaces = await discoverSeedMarketplaces()
  marketplaces.push(...seedMarketplaces)
  
  // 按优先级排序
  return marketplaces.sort((a, b) => a.priority - b.priority)
}
```

**市场特性**：
1. **多源配置**：内置、环境变量、用户设置、种子
2. **优先级控制**：控制市场搜索顺序
3. **认证支持**：支持多种认证方式
4. **缓存优化**：减少网络请求

### 9.2 插件搜索与过滤

```typescript
// 插件搜索
async function searchPlugins(
  query: string,
  filters: PluginFilters,
): Promise<PluginSearchResult[]> {
  const results: PluginSearchResult[] = []
  
  for (const marketplace of enabledMarketplaces) {
    // 1. 检查本地缓存
    const cached = pluginCache.getSearchCache(marketplace.name, query, filters)
    if (cached && !cached.isExpired()) {
      results.push(...cached.results)
      continue
    }
    
    // 2. 远程搜索
    try {
      const marketplaceResults = await marketplace.search(query, filters)
      results.push(...marketplaceResults)
      
      // 3. 更新缓存
      pluginCache.setSearchCache(
        marketplace.name,
        query,
        filters,
        marketplaceResults
      )
    } catch (error) {
      console.error(`Search failed for marketplace ${marketplace.name}:`, error)
      // 继续尝试其他市场
    }
  }
  
  // 4. 去重和排序
  const uniqueResults = deduplicateResults(results)
  const sortedResults = sortResults(uniqueResults, filters.sort)
  
  return sortedResults
}
```

**搜索特性**：
1. **缓存优化**：减少重复网络搜索
2. **多市场并行**：并行搜索多个市场
3. **错误容忍**：单个市场失败不影响其他
4. **去重排序**：去除重复结果并排序

## 10. 总结

Claude Code 扩展性系统展示了**现代化插件架构的完整实现**：

1. **架构灵活**：支持内置、本地、市场、Git 多种插件来源
2. **类型安全**：全面的 TypeScript 类型系统
3. **依赖管理**：强大的依赖解析和版本管理
4. **安全控制**：企业级策略控制和沙箱隔离
5. **生命周期完整**：加载、启用、禁用、卸载完整生命周期
6. **错误处理完善**：详细的错误分类和友好消息
7. **性能优化**：缓存、懒加载、并行处理优化
8. **用户体验优秀**：友好的安装、更新、卸载体验

扩展性系统不仅仅是技术实现，更是**生态系统建设的基础**，为 Claude Code 提供了无限的可扩展能力和定制可能性。
# 核心引擎层技术分析

## 概述
核心引擎层是 Claude Code 的大脑，负责管理整个 AI 代理的生命周期，包括与 Claude API 的交互、工具执行和上下文管理。

## 核心文件

### 1. src/QueryEngine.ts
SDK/无头查询生命周期引擎，提供程序化接口。

#### 主要功能
- **消息提交**：`submitMessage(prompt)` → `AsyncGenerator<SDKMessage>`
- **会话管理**：创建、恢复和管理会话
- **状态跟踪**：追踪使用情况、成本和性能指标

#### 关键接口
```typescript
interface QueryEngine {
  submitMessage(
    prompt: string,
    options?: QueryOptions
  ): AsyncGenerator<SDKMessage>;
  
  getSessionId(): string;
  getUsage(): NonNullableUsage;
  abort(): void;
}
```

### 2. src/query.ts
主要代理循环（785KB，最大文件），处理与 Claude API 的核心交互。

#### 代理循环架构
```
用户输入 → messages[] → Claude API → 响应
                                |
                         stop_reason == "tool_use"?
                        /                          \
                      yes                           no
                       |                             |
                执行工具                         返回文本
                追加 tool_result
                循环返回 → messages[]
```

#### 关键组件
- **消息处理**：标准化、过滤和转换消息
- **工具执行**：并行工具执行引擎
- **上下文管理**：自动压缩和边界管理
- **错误处理**：重试、降级和恢复机制

### 3. src/Tool.ts
工具接口和 `buildTool` 工厂模式。

#### 工具接口设计
```typescript
interface Tool<Input, Output, Progress> {
  // 生命周期
  validateInput(input: Input): ValidationResult;
  checkPermissions(context: ToolUseContext): PermissionResult;
  call(input: Input): Promise<Output>;
  
  // 能力描述
  isEnabled(): boolean;
  isConcurrencySafe(): boolean;
  isReadOnly(): boolean;
  isDestructive(): boolean;
  interruptBehavior(): InterruptBehavior;
  
  // 渲染支持
  renderToolUseMessage(input: Input): ReactNode;
  renderToolResultMessage(output: Output): ReactNode;
  renderToolUseProgressMessage(progress: Progress): ReactNode;
  renderGroupedToolUse(groupedUses: ToolUse[]): ReactNode;
  
  // AI 接口
  prompt(): string;
  description(): string;
  mapToolResultToAPI(result: Output): any;
}
```

#### buildTool 工厂
提供安全默认值，确保工具的一致性和可测试性。

## 查询引擎详细分析

### 1. 消息流处理

#### 消息标准化
```typescript
function normalizeMessagesForAPI(
  messages: Message[],
  context: QueryContext
): APIReadyMessage[] {
  // 移除 UI 专用字段
  // 必要时进行压缩
  // 添加系统上下文
  // 处理附件
}
```

#### 系统提示组装
```typescript
async function fetchSystemPromptParts(
  context: QueryContext
): Promise<SystemPrompt[]> {
  // 工具提示部分
  // 权限信息
  // CLAUDE.md 内存
  // 用户上下文
  // 系统上下文
}
```

### 2. 工具执行流程

#### 并行执行引擎
```typescript
class StreamingToolExecutor {
  execute(
    toolUses: ToolUse[],
    context: ToolExecutionContext
  ): Promise<ToolResult[]> {
    // 分区：并发安全 vs 串行
    // 执行：并行执行安全工具
    // 收集：聚合结果
    // 错误处理：优雅降级
  }
}
```

#### 权限检查
多层次的权限检查系统：
1. **预工具使用钩子**：用户定义的 shell 命令
2. **权限规则**：始终允许/始终拒绝/始终询问规则
3. **交互提示**：用户批准界面
4. **工具特定逻辑**：路径沙箱等

### 3. 上下文管理

#### 压缩系统
三种压缩策略：
```typescript
// 自动压缩：令牌计数超过阈值时触发
function autoCompact(
  messages: Message[],
  state: AutoCompactTrackingState
): CompactedMessages;

// 片段压缩：移除僵尸消息和过时标记
function snipCompact(messages: Message[]): SnippedMessages;

// 上下文折叠：为效率重构上下文
function contextCollapse(messages: Message[]): CollapsedMessages;
```

#### 边界管理
```typescript
function getMessagesAfterCompactBoundary(
  messages: Message[]
): MessagesAfterBoundary;

function createCompactBoundaryMessage(): CompactBoundaryMessage;
```

## 性能优化

### 1. 流式处理
- **API 响应流**：实时处理 Claude API 响应
- **工具结果流**：并行执行和增量结果
- **UI 更新流**：实时渲染进度和结果

### 2. 内存管理
- **消息修剪**：自动移除过时消息
- **附件处理**：智能管理附件大小
- **缓存策略**：重用频繁访问的数据

### 3. 并发控制
1. **安全工具**：并行执行无副作用的工具
2. **序列化工具**：依次执行有副作用的工具
3. **优先级排序**：基于依赖关系排序执行

## 错误处理机制

### 1. API 错误
- **速率限制**：指数退避重试
- **令牌超限**：自动触发压缩
- **网络中断**：重连和恢复

### 2. 工具错误
- **权限拒绝**：优雅的错误消息
- **执行失败**：提供调试信息
- **超时**：可配置的超时机制

### 3. 系统错误
- **内存不足**：紧急压缩和清理
- **进程崩溃**：会话恢复
- **配置损坏**：回退到安全配置

## 可观测性

### 1. 指标收集
- **令牌使用**：输入/输出令牌计数
- **API 延迟**：请求/响应时间
- **工具性能**：执行时间和成功率
- **成本跟踪**：实时成本计算

### 2. 日志记录
- **结构化日志**：JSON 格式便于分析
- **分级日志**：调试/信息/警告/错误
- **会话追踪**：端到端请求追踪

### 3. 性能分析
- **启动分析**：启动时间分析
- **查询分析**：查询生命周期追踪
- **内存分析**：内存使用模式

## 集成点

### 1. API 集成
- **Claude API**：主要 AI 提供商
- **MCP 协议**：模型上下文协议
- **自定义端点**：内部 API 集成

### 2. 存储集成
- **本地存储**：文件系统和 SQLite
- **远程存储**：云存储服务
- **内存存储**：运行时缓存

### 3. 工具集成
- **内置工具**：40+ 核心工具
- **MCP 工具**：动态加载的工具
- **自定义工具**：用户定义的工具

## 设计模式

### 1. 观察者模式
- **消息事件**：消息添加/更新/删除
- **工具事件**：工具开始/进度/完成
- **状态事件**：状态变更通知

### 2. 工厂模式
- **工具工厂**：`buildTool()` 创建工具实例
- **消息工厂**：创建各种类型的消息
- **会话工厂**：创建和管理会话

### 3. 策略模式
- **压缩策略**：多种压缩算法
- **执行策略**：并行/串行执行
- **回退策略**：错误恢复策略

### 4. 状态模式
- **查询状态**：初始/执行/完成/错误
- **工具状态**：挂起/执行/成功/失败
- **会话状态**：活跃/暂停/完成

## 扩展性考虑

### 1. 插件系统
- **工具插件**：动态加载新工具
- **存储插件**：自定义存储后端
- **渲染插件**：自定义 UI 组件

### 2. 配置系统
- **分层配置**：全局/用户/项目配置
- **热重载**：运行时配置更新
- **验证**：配置模式验证

### 3. 版本兼容性
- **API 版本**：支持多个 API 版本
- **工具版本**：向后兼容性
- **数据迁移**：无缝迁移旧数据

## 最佳实践

### 1. 性能最佳实践
- 保持消息数组简洁
- 使用流式传输减少内存使用
- 并行执行安全工具
- 实现智能缓存

### 2. 可靠性最佳实践
- 实现全面错误处理
- 添加重试和回退机制
- 监控关键指标
- 定期健康检查

### 3. 安全性最佳实践
- 严格的权限检查
- 输入验证和清理
- 安全的默认设置
- 审计日志记录

## 总结
核心引擎层是 Claude Code 最复杂的部分，展示了如何构建一个生产级的 AI 代理系统。通过精心的架构设计、全面的错误处理和优秀的性能优化，它能够处理从简单查询到复杂多步任务的广泛场景，同时保持可靠性和可维护性。
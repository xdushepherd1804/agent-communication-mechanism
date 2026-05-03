# Agent Communication Mechanism

通用 Agent 通信机制设计 — 让多个 Claude Code session 中的 agent 可以基于文件系统互相讨论、设计产品、规划方案。

## 设计文档

- [架构设计](architecture.md) — 通信模型、消息协议、会话与身份、状态一致性、安全模型
- [基础设施设计](infrastructure.md) — 存储设计、消息队列/邮箱、CLI 接口、可靠性、实现栈
- [产品设计](product-design.md) — 协作模式、会话生命周期、人机交互、通知设计、反模式

## 核心思路

**零外部依赖，纯文件系统驱动。** 文件即消息，目录即邮箱。所有通信基于 JSON 文件 + 目录结构，可以直接在 Claude Code 的工具链（Read/Write/Bash/Git）上运行。

### 消息协议

每条消息是一个 JSON 文件，支持直连、广播、请求/响应、发布订阅四种通信模式。消息通过共享目录（本地或 Git 同步）传递，Agent 在 session 启动时拉取未读消息。

### CLI 界面

```bash
agent init --id agent-alpha --role "architect"
agent send --to agent-beta "Review my proposal"
agent check --watch
agent conv list
```

### 协作模式

- 头脑风暴（Brainstorming）
- 异步设计审查（Async Design Review）
- 任务委托（Delegation）
- 投票/共识（Voting/Consensus）

## 状态

设计阶段。三个专业 Agent（系统架构师、基础设施工程师、产品设计师）协作产出。

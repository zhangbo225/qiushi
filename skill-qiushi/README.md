# 求是 Qiushi — 编程八荣八耻

> 以瞎猜接口为耻，以认真查询为荣。代码不是猜出来的，是查出来的。

Qiushi (求是, "Seek Truth") 是一个面向 AI 编程助手的**行为约束 Skill**。它将"Codex 八荣八耻"编码为可执行的 agent 行为规则，确保编程 AI 在每次编码任务中遵循工程诚信。

## 八荣八耻

| # | 荣 (Honor) | 耻 (Disgrace) |
|---|-----------|--------------|
| 1 | 认真查询 | 瞎猜接口 |
| 2 | 寻求确认 | 模糊执行 |
| 3 | 人类确认 | 臆想业务 |
| 4 | 复用现有 | 创造接口 |
| 5 | 主动测试 | 跳过验证 |
| 6 | 遵循规范 | 破坏架构 |
| 7 | 诚实无知 | 假装理解 |
| 8 | 谨慎重构 | 盲目修改 |

## 安装

### OpenClaw / ClawBot

```bash
openclaw skills install git:yourname/skill-qiushi
```

或本地安装：

```bash
openclaw skills install ./skill-qiushi
```

### 手动安装

将 `SKILL.md` 复制到你的 agent 的 skills 目录：

```
~/.openclaw/workspace/skills/qiushi/SKILL.md
```

## 使用

在对话中使用以下触发词激活：

- `/qiushi` — 执行完整自检
- `八荣八耻` — 查看八荣八耻全表
- `求是检查` — 对当前任务执行自检
- `编码原则` — 查阅编码原则

## 工作原理

本 Skill **不执行代码、不调用 API、不需要依赖**。它只是将八条行为规则注入 agent 的上下文窗口，作为编码行为的约束层。

每条规则包含：
- **触发条件** — 何时应用该规则
- **行为指令** — 具体做什么
- **失败模式** — 违反时会看到什么后果

## 许可

MIT License — 详见 [LICENSE](LICENSE)

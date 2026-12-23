# !IMP agent memory control in project level

采用下面的项目结构。

```text
Porta/
├── AGENTS.md
├── docs/
│   ├── PRD.md
│   ├── DESIGN.md
│   ├── ARCHITECTURE.md
│   └── VERIFY-FIXES.md
│
├── .ai/
│   ├── MEMORY.md
│   ├── STATUS.md
│   ├── TASKS.md
│   ├── DECISIONS.md
│   ├── HANDOFF.md
│   ├── REVIEW.md
│   │
│   ├── agents/
│   │   ├── developer.md
│   │   └── reviewer.md
│   │
│   └── logs/
│       ├── 2026-12-22.md
│       └── 2026-12-23.md
│
├── ios/
└── harmonyos/
```

### 每个文档承担不同的记忆职责

| 文档 | 作用 | 更新频率 |
| --- | --- | --- |
| AGENTS.md | 所有 Agent 必须遵守的工作规范 | 偶尔 |
| MEMORY.md | 长期记忆、用户偏好、项目背景 | 按需 |
| STATUS.md | 当前开发到什么程度 | 每个阶段 |
| TASKS.md | 待办、进行中、已完成 | 实时 |
| DECISIONS.md | 技术决策及原因 | 每次决策 |
| HANDOFF.md | 下一个 Agent 如何接手 | 每次交接 |
| REVIEW.md | 审查意见、缺陷及修复状态 | 每次审查 |
| logs/ | 历史工作记录 | 每天 |

Codex 官方原生支持自动读取项目里的 `AGENTS.md`，因此可以直接利用它建立记忆读取和更新机制。

### 例如 AGENTS.md 可以这样写

```markdown
# Agent 协作规范

## 开始任务前

1. 读取 .ai/MEMORY.md
2. 读取 .ai/STATUS.md
3. 读取 .ai/HANDOFF.md
4. 检查 .ai/TASKS.md
5. 检查 Git 当前分支及未提交修改
6. 按需读取相关 PRD 和技术决策

## 工作过程中

- 每完成一个独立任务，更新任务状态
- 重要技术决策写入 DECISIONS.md
- 不重复执行已经完成并验证的任务
- 不擅自推翻已确认的产品需求
- 不覆盖其他 Agent 正在进行的修改

## 结束任务前

- 更新 STATUS.md
- 更新 HANDOFF.md
- 记录已完成内容
- 记录未完成内容
- 记录测试结果及遗留问题
- 明确下一步工作
- 记录当前 Git Commit

## 安全要求

- 禁止将 Token、密码、私钥写入共享文档
```

这样你以后启动一个新的 Agent，只需要说一句：

> 读取项目记忆，继续上一次未完成的工作。

它就能够根据文档和实际代码恢复工作状态。

需要注意，文档交接能够恢复项目事实和决策，但无法完全还原上一个模型的内部上下文。

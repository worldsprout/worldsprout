# 🌱 WorldSprout

> 每个人都是一颗世界种子。

**WorldSprout** 是 AI Agent 项目约定标准的参考实现。它包含 `world` CLI 工具链和 `sproutlib` Python 包，让你能在 30 秒内为任何项目种下一颗"世界种子"。

---

## 快速开始

```bash
pip install worldsprout

# 初始化一个 WorldSprout 项目
world init my-project

# 检测项目类型，获取推荐
world guide

# 从 Registry 获取社区共享的规则/技能
world fragment install python-engineering
```

## 这是什么？

- **`world` CLI** — 世界生命周期的命令行入口：init、guide、fragment、status、session
- **`sproutlib`** — 核心 Python 库，提供约束校验、路由解析、Session 引擎
- **`.agents/` 骨架** — 标准化的 AI Agent 协作目录结构

## 与 AGENTS.md 标准的关系

AGENTS.md 是独立的社区开放标准，被 30+ AI 工具原生支持。WorldSprout 是其兼容扩展——

| 你只用 AGENTS.md | 你加上 WorldSprout |
|---|---|
| 根目录放一个 `AGENTS.md` | `world init` 生成完整骨架 |
| AI 读取你的指令 | AI 按任务类型按需加载规则 |
| 手工管理 | 声明式 world.toml + Fragment 依赖 |

**不需要安装 WorldSprout 也能受益于 AGENTS.md。** 当你需要更结构化的 Agent 治理时，WorldSprout 在这里。

## 仓库结构

```
worldsprout/
├── .agents/
│   └── world.toml           ← 世界声明
├── AGENTS.md                ← 全局契约
├── GOVERNANCE.md            ← 治理章程
├── README.md                ← 本文件
├── src/sproutlib/           ← 核心库（sproutlib）
└── tests/                   ← 测试套件
```

## 想参与？

查看 [GOVERNANCE.md](GOVERNANCE.md) 了解 RFC 流程和维护者模型。

规范文档 → [WorldSprout Spec](https://github.com/worldsprout/spec)

---

*🌱 从一颗种子开始，长成你自己的世界。*

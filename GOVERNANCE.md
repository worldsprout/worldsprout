# WorldSprout 治理章程

> **版本**：v1.0.0 · 2026-05-28
>
> **适用范围**：WorldSprout Spec、Registry、参考实现（world CLI / sproutlib）
>
> **核心理念**：每个人都是一颗世界种子。WorldSprout 是社区驱动的开放标准——本文档定义了这颗种子如何从个人的内世界生长为生态系统共建的公共基础设施。

---

## 1. 项目结构

WorldSprout 由三个独立但互操作的子系统组成：

| 子系统 | 仓库 | 治理范围 |
|--------|------|----------|
| **WorldSprout Spec** | `spec/` | Layer 1/2/3 标准规范、Schema 定义、术语表 |
| **Registry** | `registry/` | Fragment 索引格式、准入标准、镜像策略 |
| **参考实现** | `worldsprout/` | world CLI、约束校验器、Session 引擎、sproutlib |

三者独立治理：
- Spec 的修改不强制要求参考实现跟随更新
- Registry 的策略不绑定 Spec 版本
- 参考实现是**示范性**的，任何合规实现都可替代

---

## 2. 角色与权限

### 2.1 核心维护者 (Core Maintainers)

- 拥有 Spec / Registry / 参考实现仓库的合并权限
- 负责任命领域维护者、仲裁 Layer 归属争议
- 至少 2 人，最多 7 人
- 任期 2 年，可连任
- 任命需全体现任核心维护者全票通过

### 2.2 领域维护者 (Domain Maintainers)

| 领域 | 职责 | 状态 |
|------|------|------|
| Layer 1: Project Protocol | AGENTS.md 格式、`.agents/` 目录约定、world.toml 基础 schema、SKILL.md 规范 | 待任命 |
| Layer 2: Collaboration Protocol | 协作元模型、constraints.toml、roles/teams 声明格式 | 待任命 |
| Layer 3: World Runtime | World Session 运行时、记忆协议 | 待任命 |
| Registry | Fragment 索引格式、准入标准、镜像策略 | 待任命 |
| Reference Implementation | world CLI、约束校验器、sproutlib Python 包 | 待任命 |

### 2.3 贡献者 (Contributors)

- 任何人可通过 RFC 流程提出修改提案
- 合并 3 个以上非平凡 RFC 的贡献者可被提名为领域维护者
- 领域维护者经 1 年以上活跃贡献 + 核心维护者全票通过可晋升为核心维护者

---

## 3. RFC 流程

### 3.1 何时需要 RFC

| 变更类型 | 需要 RFC？ | 说明 |
|----------|-----------|------|
| Spec 新增章节/字段 | **必须** | 如新增 world.toml 顶层 section |
| Spec 修改已有字段语义 | **必须** | 如修改 `[kernel]` 的必填项 |
| Spec 废弃/删除字段 | **必须** | 需提供迁移路径 |
| Layer 归属调整 | **必须** | 如将某目录从 Layer 2 移至 Layer 1 |
| 拼写/格式修正 | 不需要 | 直接 PR |
| 参考实现 bug 修复 | 不需要 | 直接 PR（含测试） |
| Registry 新增 fragment | 不需要 | 按准入标准提 PR |

### 3.2 流程步骤

```
发起 RFC Issue → 讨论期 (≥7天) → 共识确认 → PR → 冷静期 (48h) → 合并
```

1. **发起 RFC**：使用 RFC 模板在对应仓库发起 Issue
2. **讨论期**：至少 7 天，开放社区讨论，核心/领域维护者必须参与
3. **共识确认**：核心维护者判断是否达成共识（使用 👍👎 作为参考信号）
4. **提交 PR**：实现 RFC 内容
5. **最终评论期**：48 小时冷静期
6. **合并**：至少 2 位核心维护者批准

### 3.3 RFC 模板

```markdown
## RFC: [简述]

### 动机
为什么需要这个变更？解决什么问题？谁受益？

### 提案
具体的变更内容（新增/修改/删除的字段、语义、行为）。

### 影响范围
- Layer 归属：Layer 1 / 2 / 3？
- 向后兼容：是否破坏已有项目？
- 参考实现：是否需要同步更新？

### 替代方案
考虑过哪些其他方案？为什么拒绝？

### 迁移路径（如适用）
已有项目如何迁移到新版本？
```

---

## 4. 决策机制

### 4.1 共识优先

- 优先通过讨论达成共识
- 使用 GitHub reactions（👍👎）作为非正式投票参考
- 无法达成共识时，由核心维护者仲裁，**必须附书面理由**，理由存档于对应 Issue

### 4.2 Layer 归属争议

当某个功能/目录的 Layer 归属存在争议时：

1. 默认归属为**较高 Layer**（Layer 3 > Layer 2 > Layer 1）
2. 任何贡献者可向核心维护者提请仲裁
3. 仲裁依据「零前提原则」：**如果该功能是项目零前提采用的必要条件，则必须归入 Layer 1**

---

## 5. 版本与发布

### 5.1 Spec 版本号

遵循语义化版本（SemVer 2.0）：
- **MAJOR**（X.0.0）：破坏性变更，旧版本项目需迁移
- **MINOR**（0.X.0）：新增字段/section，完全向后兼容
- **PATCH**（0.0.X）：措辞澄清、示例修正、格式调整

### 5.2 发布周期

- 不设固定周期，按需发布
- 每个 MINOR/MAJOR 版本发布前需至少 **1 个采用者** 完成验证
- CHANGELOG.md 按变更类型分组记录

---

## 6. Registry 治理

- **官方 Registry**：`github.com/worldsprout/registry`
- 任何组织/个人可创建镜像
- Fragment 命名规范：`{category}/{fragment-name}`
- **准入标准**：
  - 命名符合规范
  - world.toml 格式合法
  - 描述字段完整
  - 版本字段有效
  - 文件存在性校验通过

---

## 7. 行为准则

- 尊重所有参与者，无论经验水平
- 技术讨论聚焦技术，不针对个人
- 争议无法解决时先暂停 24 小时
- 禁止任何形式的骚扰、歧视、人身攻击

---

## 8. 章程修改

本章程的修改本身需要 RFC，核心维护者全票通过。

---

## 9. 当前状态

| 事项 | 状态 |
|------|------|
| 核心维护者 | 待任命首位 |
| 领域维护者（全部 5 个领域） | 待任命 |
| RFC Issue 模板 | 待建立 |
| Registry 镜像节点准入流程 | 待起草 |
| WorldSprout Spec v1.0 | 起草中 |

---

*本章程受 WorldSprout Spec v1.0 约束，与其冲突时以 Spec 为准。*

# project-extractor — 项目提取与面试备战 Skill

> 从大型 AI Agent 教程/框架项目中提取两个符合真实业务场景的子项目，按 6 维模板生成简介，并输出 8 模块面试备战资料。

---

## 目录

- [功能](#功能)
- [效果预览](#效果预览)
- [安装](#安装)
- [使用](#使用)
- [工作流程](#工作流程)
- [输出产物](#输出产物)
- [依赖](#依赖)
- [自定义模板](#自定义模板)
- [贡献](#贡献)

---

## 功能

- **项目提取**：扫描工作区代码库，识别候选子项目，深度阅读核心源码
- **模板化输出**：按 **6 维框架**（架构设计/上下文治理/记忆优化/容错恢复/安全可控/评测体系）输出子项目简介
- **面试备战**：根据提取的项目，生成 **8 模块面试资料**（项目深挖/Agent 基础/系统设计/场景题/代码手撕/HR 行为/追问突击/电梯演讲）
- **复用经验**：这套流程已在 Datawhale《Hello-Agents》项目上验证过，可复用于任意 Agent 框架类或大模型应用类教程项目

---

## 效果预览

在 Datawhale《Hello-Agents》项目（16 章 + 9 个共创项目）上运行后，产出：

```
extracted_projects/
├── project1-deep-research-agent.md    # 自动化深度研究智能体框架
├── project2-codebase-maintainer.md    # 长程代码库维护智能体框架
└── interview-prep-guide.md            # 面试备战资料（28题+3道手撕）
```

---

## 安装

### 前置条件

- Claude Code（推荐最新版本）
- 目标项目是一个**代码类项目**（Python / TypeScript 等），最好是 AI Agent 框架或大模型应用类教程

### 方式一：Git Clone 安装（推荐）

```bash
# 1. 将仓库 clone 到 Claude Code 的 skills/learned 目录
git clone https://github.com/<你的用户名>/project-extractor.git \
  ~/.claude/skills/learned/project-extractor

# 2. 重启 Claude Code 会话使其生效
```

### 方式二：手动安装

```bash
# 1. 创建技能目录
mkdir -p ~/.claude/skills/learned/project-extractor/agents

# 2. 下载文件
# 从 GitHub 仓库下载以下文件放到对应目录：
#   - SKILL.md          → ~/.claude/skills/learned/project-extractor/SKILL.md
#   - agents/openai.yaml → ~/.claude/skills/learned/project-extractor/agents/openai.yaml

# 3. 重启 Claude Code
```

### 验证安装

重启 Claude Code 后，输入 `/` 应能看到 `project-extractor` 出现在技能列表中，或当你说**"提取项目"**、**"做项目总结"**、**"拆分项目"**、**"生成面试资料"** 等话时 AI 会自动提示是否使用该技能。

---

## 使用

### 方法一：斜杠命令（手动触发）

在 Claude Code 中输入：

```
/project-extractor
```

### 方法二：自然语言触发

直接说出意图，技能会自动匹配：

> "帮我把这个大项目提取成两个小项目"
> "根据当前项目生成面试备战资料"
> "做项目拆分，按模板输出"
> "总结项目并准备面试题"

### 方法三：分步执行

```bash
# 进入目标项目目录
cd your-agent-project

# 启动 Claude Code
claude

# 触发技能
/project-extractor
```

---

## 工作流程

技能被激活后，执行以下 6 个步骤：

```
Step 1: 全面探索工作区
  → find 分析目录结构，识别分层/模块/章节
  ↓
Step 2: 识别候选子项目
  → 按 4 类特征匹配（完整应用 / Agent 框架 / 工具服务 / 评测系统）
  ↓
Step 3: 深度阅读关键源码
  → 入口文件 → Agent 类 → 服务层 → 配置模型
  ↓
Step 4: 选择 2 个子项目 → 按 6 维模板写简介
  → 架构设计 / 上下文治理 / 记忆优化 / 容错恢复 / 安全可控 / 评测体系
  ↓
Step 5: 生成面试备战资料（8 模块）
  → 项目深挖 11 题 + Agent 基础 10 题 + 系统设计 + 场景题 + 手撕 + HR
  ↓
Step 6: 输出到 extracted_projects/ 目录
  → project1-*.md + project2-*.md + interview-prep-guide.md
```

---

## 输出产物

| 文件 | 内容 | 用途 |
|------|------|------|
| `project1-<name>.md` | 子项目 1 简介（6 维模板） | 简历项目描述 / 面试自我介绍 |
| `project2-<name>.md` | 子项目 2 简介（6 维模板） | 简历项目描述 / 面试自我介绍 |
| `interview-prep-guide.md` | 面试备战资料（8 模块） | 面试前刷题 / 项目深挖准备 |

---

## 依赖

- **Claude Code** — 唯一运行时依赖
- 目标项目需要是**代码类项目**，含 `.py` / `.ts` / `.js` 等源文件
- 不依赖任何外部 API 或第三方工具

---

## 自定义模板

默认的项目简介模板可在 `SKILL.md` 的 Step 4 中找到。如需调整模板格式，直接编辑该文件中的模板部分：

```markdown
【项目名称】：______ — 本地/分布式智能体框架
【技术栈】：______
【项目描述】：面向______场景...
...
```

编辑后重启会话即可生效。

---

## 常见问题

### Q：技能安装后看不到？
需要**重启 Claude Code 会话**。技能在启动时扫描 `~/.claude/skills/learned/` 加载，安装后当前会话不可见。

### Q：适用于什么类型的项目？
主要适用于 AI Agent 框架类、大模型应用类、教程类项目。纯文档项目（无代码）不适用。

### Q：量化数据是真实的吗？
量化数据是基于代码中常数的**理论推算值**（如 MAX_TOKENS_PER_SOURCE=2000 推导压缩比），而非实际 benchmark。建议在面试中使用时标注"基于代码常数推算"。

### Q：输出项目太简单怎么办？
技能会自动从大项目的其他模块提取理论知识进行补充（如记忆分层、评测框架），不修改原代码。

---

## 许可

MIT License

---

## 关联项目

- [Hello-Agents](https://github.com/datawhalechina/hello-agents) — Datawhale 开源智能体系统构建教程，本技能在该项目上完成验证

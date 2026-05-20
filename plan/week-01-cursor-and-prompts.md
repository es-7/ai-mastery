# Week 1 — AI 工具使用 + Prompt Engineering

> 本周目标:把 Cursor 和 prompt 用到"老司机"水平,**立刻能在工作中提效**
> 总时长:14 小时(每天 2h × 7)

---

## Day 1(2h)— Cursor 三种模式 + 快捷键熟练

### 🎯 学习目标

- 闭眼能区分 ⌘+L、⌘+K、⌘+I 三种模式分别做什么
- 至少 10 个高频快捷键肌肉记忆
- 学会用 `@file` `@folder` `@docs` 给 AI 引用上下文

### 📥 输入(60 分钟)

1. 读 [Cursor Docs - Overview](https://cursor.com/docs)(15 min)
2. 读 [Cursor Docs - AI features](https://cursor.com/docs/agent)(15 min)
3. 看一个实战视频(任选其一,15-30 min):
   - [Cursor's Composer / Agent](https://www.youtube.com/results?search_query=cursor+composer+tutorial+2026)
   - 宝玉 X 上的 Cursor 实战推文

### 📝 实战(60 分钟)

**任务 1**: 在 `online-ordering-h5` 项目里:
- ⌘+L Chat 模式:问 AI "menu 模块的核心数据流是什么"——比较"有@文件"和"无@文件"两种问法的回答差距
- ⌘+K Inline 模式:选中 `src/` 里某个组件的一段代码,让 AI 解释它做了什么
- ⌘+I Composer:让 AI 在 `online-ordering-h5/docs/` 下生成一个新文档(随便选个题目)

**任务 2**: 把下面 10 个快捷键贴到桌面便签,刻意练习一天:

| 快捷键 | 功能 |
|--------|------|
| `⌘+P` | 文件名搜文件 |
| `⌘+Shift+F` | 全局内容搜索 |
| `⌘+Shift+P` | 命令面板 |
| `⌘+B` | 隐藏/显示左侧栏 |
| `⌘+J` | 隐藏/显示底部终端 |
| `⌘+L` | AI Chat |
| `⌘+K` | Inline AI |
| `⌘+I` | Composer / Agent |
| `⌘+/` | 注释切换 |
| `⌥+↑/↓` | 行上下移动 |

### ✅ 完成判定

- [ ] 在 `notes/01-cursor-modes.md` 用自己的话写"三种模式什么时候用哪种"(不许 > 200 字)
- [ ] 把 10 个快捷键截图保存到 `practice/prompt-experiments/day-01-shortcuts.png`(用 macOS 自带 ⌘+Shift+4 截图)
- [ ] 反思笔记 `reflections/YYYY-MM-DD.md`:今天最大的发现 + 卡住的地方

---

## Day 2(2h)— Anthropic Prompt Engineering Overview

### 🎯 学习目标

- 理解 Claude/AI 模型的"四大基础":角色、指令、约束、输出格式
- 学会用 example 而不是形容词
- 学会拆分指令 vs 上下文

### 📥 输入(70 分钟)

主资料:[Anthropic Prompt Engineering Overview](https://docs.claude.com/zh-CN/docs/build-with-claude/prompt-engineering/overview)

按下面顺序读完:
1. Overview
2. Be clear and direct
3. Use examples (multishot prompting)
4. Let Claude think (chain of thought)
5. Use XML tags

> 中文:可以同时打开宝玉博客看是否有翻译版,对照看更轻松
> [https://baoyu.io](https://baoyu.io)

### 📝 实战(50 分钟)

**任务**: 重写你 5 个常用 prompt
- 找出你最近一周写过、效果不太满意的 5 个 prompt(从 Cursor 历史 / 浏览器历史里翻)
- 按今天学的"四大基础 + examples + XML 标签"重写一遍
- 保存到 `practice/prompt-experiments/day-02-rewrites.md`,前后对比

**任务格式**:

```markdown
## Prompt 1
### Before
(你原来写的)

### Why bad
(违反了哪条原则)

### After
(重写版,用 XML 标签结构化)

### Result diff
(AI 回答有什么不同)
```

### ✅ 完成判定

- [ ] `notes/02-prompt-engineering-basics.md` 笔记
- [ ] 5 个 prompt 重写完,保存对比
- [ ] 反思

---

## Day 3(2h)— Anthropic Effective Context Engineering ⭐

### 🎯 学习目标

- 理解 prompt engineering 已经过时,现在叫 **context engineering**
- 知道怎么给 AI 设计"信息环境"——不只是写一句指令
- 掌握:lost-in-the-middle 问题、token 成本、context 优先级

### 📥 输入(80 分钟)

主资料:[Effective Context Engineering for AI Agents (Anthropic)](https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents) ⭐ 必读

> 这是 2025 年 AI 领域引用最多的文章之一。如果英文吃力:
> 1. 在 Cursor 里打开 URL 让 AI 翻译
> 2. 或搜索"宝玉 翻译 effective context engineering"

**重点章节**:
- "Tokens are not created equal"
- "Compaction" / "Structured note-taking" / "Sub-agents"
- 实战 case study(在文章后半部分)

### 📝 实战(40 分钟)

**任务**: 设计一个完整的 context 模板

场景:让 AI 帮你修一个 `online-ordering-h5` 的 bug

按下面结构设计 prompt(写到 `practice/prompt-experiments/day-03-context-template.md`):

```xml
<role>你是 ...</role>

<context>
  <project>...</project>
  <module>...</module>
  <related_files>
    @src/...
    @docs/...
  </related_files>
  <recent_changes>...</recent_changes>
</context>

<task>
  <description>...</description>
  <constraints>
    - ...
    - ...
  </constraints>
</task>

<examples>
  <good_example>...</good_example>
  <bad_example>...</bad_example>
</examples>

<output_format>...</output_format>
```

### ✅ 完成判定

- [ ] `notes/03-context-engineering.md` 笔记(包含"5 个最重要的实践")
- [ ] 完整的 context 模板写完
- [ ] 反思

---

## Day 4(2h)— Cursor Rules 进阶 + 项目实战

### 🎯 学习目标

- 学会 Cursor Rules 的三种模式:`always` / `auto-attached` / `agent-requested` / `manual`
- 给 `online-ordering-h5` 项目写一份你自己的 .cursor/rules

### 📥 输入(50 分钟)

1. [Cursor Rules 文档](https://cursor.com/docs/rules)
2. 看 GitHub 上的 [awesome-cursor-rules](https://github.com/PatrickJS/awesome-cursorrules) 找几个真实例子
3. 读你自己项目里已有的 `online-ordering-h5/.cursor/rules/` 看看现有规则

### 📝 实战(70 分钟)

**任务**: 给 `online-ordering-h5` 写一条你自己的新规则

可选主题(选 1):
- "前端代码风格规则"——TS/Vue 风格、命名约定
- "提交规范规则"——commit message 格式
- "组件创建规则"——新组件的标准模板

把它写成 `.cursor/rules/{name}.mdc`(在主项目里,但**别 commit**——让你的同事看到再决定)

> ⚠️ 不要写到这个 ai-mastery 仓库里,要写到主项目 online-ordering-h5

### ✅ 完成判定

- [ ] `notes/04-cursor-rules.md` 笔记
- [ ] 在主项目里写好至少 1 条新规则(本地不提交)
- [ ] 用这条规则跟 AI 对话至少 3 次,看效果
- [ ] 反思

---

## Day 5(2h)— Building Effective Agents(Anthropic)⭐⭐⭐

### 🎯 学习目标

- **彻底搞清楚**:Workflow vs Agent 的区别(很多人讲不清)
- 理解 5 种基础 workflow 模式
- 知道什么时候不该用 Agent

### 📥 输入(70 分钟)

主资料:[Building Effective Agents (Anthropic)](https://www.anthropic.com/research/building-effective-agents) ⭐⭐⭐

这是讲 Agent 工程**最权威的一篇**,按原文顺序读:
1. Agent vs Workflow 的核心定义
2. 5 种 Workflow 模式(Prompt chaining / Routing / Parallelization / Orchestrator-workers / Evaluator-optimizer)
3. Agents 的设计原则
4. 反模式:什么时候不该用 Agent

### 📝 实战(50 分钟)

**任务**: 画一张图区分 Tools / Workflow / Agent

要求:
- 用任意工具(Excalidraw / draw.io / 纸笔拍照都行)
- 用 `online-ordering-h5` 项目里的真实场景举例(比如:订单分账是 workflow 还是 agent?)
- 保存到 `practice/code-experiments/day-05-agent-vs-workflow.png`

### ✅ 完成判定

- [ ] `notes/05-agent-vs-workflow.md` 笔记(必须包含一张你画的图)
- [ ] 反思

---

## Day 6(2h)— Composer 实战:在主项目加一个完整功能 ⭐⭐

### 🎯 学习目标

- 用 ⌘+I Composer 模式,**全程让 AI 跑**,你只做 reviewer
- 学会怎么给 AI 设计任务边界,让它不跑偏

### 📝 实战(全部 120 分钟)

**任务**: 在 `online-ordering-h5` 上加一个真实功能

可选(挑一个):
- ✏️ 给某个表单加表单校验(比如手机号、邮箱格式)
- 🔍 给某个列表页加搜索框
- 🎨 给某个 UI 加一个 loading 骨架屏
- 📊 在某个 admin 页面加一个统计 widget

**流程要求**:
1. 写一份**完整的 task brief**(用 Day 3 学的 context 模板)
2. 启动 Composer ⌘+I
3. AI 第一轮回复**不要立刻接受**——审视它的计划,有问题立刻打断重提
4. AI 改代码后,**逐文件 review**——不是 click "Accept All"
5. 全部跑通后,在 `practice/code-experiments/day-06-composer-{task}.md` 写复盘

> ⚠️ 这个任务的代码改动留在主项目,不提交到 ai-mastery

### ✅ 完成判定

- [ ] 功能跑通(在浏览器里能看到效果)
- [ ] 复盘文档写完(包含:task brief 原文 / AI 改了几次 / 你打断了几次 / 最终代码亮点 / 你改了哪些 AI 写错的地方)
- [ ] 反思

---

## Day 7(2h)— 周总结 + Prompt 模板沉淀

### 🎯 学习目标

- 把本周写过的 prompt 整理成可复用的模板
- 评估本周哪些真懂了、哪些还虚

### 📝 任务(全部 120 分钟)

#### Part 1(60 min): 周总结

写到 `reflections/week-01-summary.md`:

- 本周学到的 5 个最有用的概念
- 本周完成的 2 个实战练习成果
- 本周卡住的 1 个点(没完全搞懂的)
- 哪些任务你跳过了 / 草草完成了
- 下周要复习的内容(从"卡住"和"跳过"中挑)

#### Part 2(60 min): Prompt 模板库

整理 `practice/prompt-experiments/templates.md`,把本周写过的好用 prompt 抽象成模板:

```markdown
## 模板 1: 修 bug 时用

### 适用场景
...

### 模板

\`\`\`xml
<role>...</role>
<context>...</context>
<task>...</task>
\`\`\`

### 实例(本周用过的)
...
```

至少沉淀 3 个模板:
- 修 bug 类
- 加新功能类
- 重构 / 解释代码类

### ✅ 完成判定

- [ ] week-01-summary.md 写完
- [ ] 至少 3 个 prompt 模板沉淀
- [ ] 在 `PROGRESS.md` 把 Day 1-7 全部 ⬜→✅
- [ ] 给自己一个奖励——你完成第 1 周了 🎉

---

## 🌟 本周可选拓展(有余力做)

- 看 Karpathy 的 [How I use LLMs](https://www.youtube.com/watch?v=EWvNQjAaOHw)
- 关注 [@dotey](https://x.com/dotey) X 账号 + 翻翻他最近 30 条
- 试试 Cursor 的 MCP 配置(下周 Day 18 会深入)

---

## 📌 第 1 周关键资源汇总

| 资源 | 链接 |
|------|------|
| Cursor Docs | https://cursor.com/docs |
| Anthropic Prompt Engineering | https://docs.claude.com/zh-CN/docs/build-with-claude/prompt-engineering/overview |
| Effective Context Engineering | https://www.anthropic.com/engineering/effective-context-engineering-for-ai-agents |
| Building Effective Agents | https://www.anthropic.com/research/building-effective-agents |
| awesome-cursorrules | https://github.com/PatrickJS/awesome-cursorrules |
| 宝玉博客 | https://baoyu.io |

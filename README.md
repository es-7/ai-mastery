# 🎯 AI Mastery — 我的 21 天 AI 修炼计划

> 学习者:es-7
> 起始日期:2026-05-18
> 节奏:每天 2 小时,3 周冲刺
> 目标:从"会用 AI"到"懂 AI 原理 + 会做 AI 工程"

---

## 📍 当前进度

```
Week 1: ⬜⬜⬜⬜⬜⬜⬜  AI 工具使用 + Prompt Engineering    (Day 1-7)
Week 2: ⬜⬜⬜⬜⬜⬜⬜  AI 原理 + Transformer + LLM 基础      (Day 8-14)
Week 3: ⬜⬜⬜⬜⬜⬜⬜  Agent 工程化 + RAG + MCP             (Day 15-21)
```

详细打卡见 [`PROGRESS.md`](./PROGRESS.md)

---

## 🚀 每天怎么用这个仓库

### 1. 打开 Cursor

```bash
cursor ~/learning/ai-mastery
```

或在 Cursor 里按 `⌘O`,选 `~/learning/ai-mastery` 文件夹。

### 2. 跟 AI 说一句话即可

```
开始今天的学习
```

AI 会自动:

1. 读 [`PROGRESS.md`](./PROGRESS.md) 看到学到 Day 几
2. 打开当天的 [`plan/week-X.md`](./plan/) 给你今天的具体任务
3. 全程陪你: 解释概念、出小测题、记笔记、最后帮你打卡

### 3. 学完按 `⌘ + Enter` 让 AI 总结今天 + 更新进度

每天的反思会落到 [`reflections/YYYY-MM-DD.md`](./reflections/)

---

## 📂 目录说明

```
ai-mastery/
├── README.md              ← 你在这里
├── PROGRESS.md            ← 21 天打卡表(每天勾一下)
├── plan/                  ← 学习计划
│   ├── 00-overview.md     ← 3 周总览
│   ├── week-01-*.md       ← 第 1 周每日任务
│   ├── week-02-*.md
│   └── week-03-*.md
├── notes/                 ← 知识点笔记(按主题命名)
├── practice/              ← 实战练习
│   ├── prompt-experiments/   ← 写过的 prompt 模板和试验
│   └── code-experiments/     ← 写过的代码 demo(从零写 GPT 等)
├── reflections/           ← 每日反思日记(YYYY-MM-DD.md)
├── resources/             ← 资源链接收藏
│   └── bookmarks.md
└── .cursor/
    └── rules/
        └── coach.mdc      ← AI 教练规则(让 Cursor 知道怎么陪我学)
```

---

## 🎓 学习原则(每天提醒自己)

1. **不为了背术语**——理解原理才是真懂
2. **代码至上**——能跑的最小 demo 比看 100 篇文章有用
3. **写下来才算学会**——每个概念用自己话讲一遍记到笔记里
4. **真实项目验证**——学到的立刻在 `online-ordering-h5` 项目上试用
5. **不水时长**——如果某天只学了 30 分钟但深入,比 2 小时浏览强
6. **每周一总结**——周日复盘,失败任务标红,下周补

---

## 📚 主要资源(详见 [`resources/bookmarks.md`](./resources/bookmarks.md))

- **官方**: Anthropic Docs / Cursor Docs / OpenAI Cookbook
- **可视化**: 3Blue1Brown 神经网络系列(YouTube/B 站)
- **实战课程**: Andrej Karpathy *Neural Networks: Zero to Hero*
- **中文**: 沐神(李沐)B 站 / 宝玉博客 / 动手学深度学习
- **博客**: Simon Willison / Lilian Weng / Jay Alammar

---

## ✅ 完成 21 天后

你将达到的状态:

- [ ] 用 Cursor 三种模式切换自如,效率比纯手敲快 3 倍
- [ ] 能写出让 AI 不胡说八道的 prompt(系统级 prompt 设计能力)
- [ ] 能跟人解释清楚 Transformer / Attention 怎么工作
- [ ] 能从零写一个 mini-GPT(跟着 Karpathy 视频)
- [ ] 能搭建一个 RAG demo(向量数据库 + LLM)
- [ ] 理解 Tools / Workflow / Agent 三者的真实区别
- [ ] 能用 MCP / Function Call 给 AI 接外部工具
- [ ] 在 `online-ordering-h5` 项目上实战出 3 个完整功能

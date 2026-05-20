# Week 3 — Agent 工程化 + RAG + MCP

> 本周目标:从"懂原理"升级到"会做工程"
> 总时长:14 小时(每天 2h × 7)
>
> ⚠️ 本周实战比例最高,大部分时间在写代码 / 配工具

---

## Day 15(2h)— Embedding 原理 + 模型选型

### 🎯 学习目标

- 理解 Embedding 是什么、解决什么问题
- 知道怎么选 Embedding 模型(对比 OpenAI / Cohere / 开源)

### 📥 输入(60 分钟)

- [OpenAI Embeddings 文档](https://platform.openai.com/docs/guides/embeddings)
- [Hugging Face MTEB Leaderboard](https://huggingface.co/spaces/mteb/leaderboard)(看排名)
- [Jay Alammar - Illustrated Word2vec](https://jalammar.github.io/illustrated-word2vec/)(可选)

### 📝 实战(60 分钟)

代码到 `practice/code-experiments/day-15-embeddings/`:
- 用 sentence-transformers 跑一段中文文本
- 打印 embedding 向量
- 比较两个相似句子 vs 两个无关句子的余弦相似度

### ✅ 完成判定

- [ ] 笔记 `notes/15-embeddings.md`
- [ ] 代码跑通,有相似度数字
- [ ] 反思

---

## Day 16(2h)— RAG 原理 + Chunking 策略

### 🎯 学习目标

- 理解 RAG 三步走:Retrieval → Augmentation → Generation
- 知道 Chunking 策略对效果的影响
- 知道 Reranking 是干嘛的

### 📥 输入(70 分钟)

- [LangChain RAG 概念](https://python.langchain.com/docs/concepts/rag/)
- [Anthropic Contextual Retrieval](https://www.anthropic.com/news/contextual-retrieval)(必读 ⭐)

### 📝 实战(50 分钟)

代码到 `practice/code-experiments/day-16-mini-rag/`:
- 准备一个本地文档(随便挑你 `online-ordering-h5/docs/` 下任一 .md)
- 切块、embedding、存入 Chroma 或 FAISS
- 用一个查询提问,看 retrieve 出什么

### ✅ 完成判定

- [ ] 笔记 `notes/16-rag-fundamentals.md`
- [ ] 最小 RAG 跑通
- [ ] 反思

---

## Day 17(2h)— Function Calling / Tool Use 深入

### 🎯 学习目标

- 理解 LLM 怎么"调用"外部函数(其实是返回 JSON,你来执行)
- 知道 Function Calling 的失败模式

### 📥 输入(60 分钟)

- [OpenAI Function Calling Guide](https://platform.openai.com/docs/guides/function-calling)
- [Anthropic Tool Use](https://docs.claude.com/zh-CN/docs/build-with-claude/tool-use)

### 📝 实战(60 分钟)

代码到 `practice/code-experiments/day-17-function-calling/`:
- 写一个"AI 帮你查天气"demo
- 定义 1 个 tool: `get_weather(city)`
- 让 AI 决定是否调用 / 用什么参数
- 实际调用 API(可以用免费的 [open-meteo](https://open-meteo.com/))
- 把结果传回 AI 让它生成自然语言回答

### ✅ 完成判定

- [ ] 笔记 `notes/17-function-calling.md`
- [ ] 天气 demo 跑通
- [ ] 反思

---

## Day 18(2h)— MCP 协议(Model Context Protocol)

### 🎯 学习目标

- 理解 MCP 是啥、解决什么问题
- 区分 MCP / Function Call / Skill 这三个概念
- 在 Cursor 里装一个 MCP server 试试

### 📥 输入(70 分钟)

- [MCP 官方文档](https://modelcontextprotocol.io/)
- [Cursor MCP 支持](https://cursor.com/docs/mcp)
- 看几个流行的 MCP server: filesystem / github / postgres

### 📝 实战(50 分钟)

- 在你 Cursor 里装一个 MCP server(比如 filesystem)
- 跑通后跟 AI 对话,让它通过 MCP 操作文件
- 笔记 `notes/18-mcp.md` 必须包含: MCP / Function Call / Skill 三者关系图

### ✅ 完成判定

- [ ] 至少 1 个 MCP server 装上并跑通
- [ ] 笔记 + 三者关系图
- [ ] 反思

---

## Day 19(2h)— ReAct + Lilian Weng Agent 综述

### 🎯 学习目标

- 理解 ReAct = Reasoning + Action 的循环
- 看 Lilian Weng 的 LLM Agent 综述了解全貌

### 📥 输入(80 分钟)

- [ReAct 论文](https://arxiv.org/abs/2210.03629)(看 abstract + Section 2 + 一个 case study 即可,不必通读)
- [Lilian Weng - LLM Powered Autonomous Agents](https://lilianweng.github.io/posts/2023-06-23-agent/)⭐⭐⭐ 必读
- 沐神有 ReAct 论文精读视频可选

### 📝 实战(40 分钟)

- 笔记 `notes/19-react-agent.md`
- 画 ReAct 工作流图(Thought / Action / Observation 循环)
- 用前端类比:ReAct 像 React 的状态循环?

### ✅ 完成判定

- [ ] 笔记 + ReAct 工作流图
- [ ] 反思

---

## Day 20(2h)— 实战:搭最小 Agent 或 RAG demo

### 🎯 学习目标

- 把本周学的 Embedding / RAG / Function Call / ReAct 综合用起来
- 跑通一个**自己设计**的 demo

### 📝 实战(全部 120 分钟)

**任选其一**:

#### 选项 A: 个人知识库 RAG
- 把你 `online-ordering-h5/docs/` 下所有 .md 喂给 RAG
- 你问 AI 业务问题,它从 docs 里检索答案

#### 选项 B: 简单 Agent
- 给 Agent 2 个 tool: 搜索 / 计算
- 让它回答"现在西安天气怎样,加上 100 摄氏度是多少"这种需要多步推理的问题

#### 选项 C: 给 online-ordering-h5 加 AI 客服
- RAG 你的 docs/
- 用户问"怎么使用优惠券",AI 检索后回答
- 可以是命令行 demo,不必有 UI

代码放 `practice/code-experiments/day-20-final-demo/`

### ✅ 完成判定

- [ ] demo 跑通
- [ ] 笔记 `notes/20-agent-rag-demo.md` 包含架构图 + 实现复盘
- [ ] 反思

---

## Day 21(2h)— 总复习 + 自测 + 下阶段计划

### 🎯 学习目标

- 用 21 天的知识做一次"白板讲课"——给自己讲一遍最核心的内容
- 评估这 21 天哪些真懂、哪些虚
- 决定下一阶段方向

### 📝 任务(120 分钟)

#### Part 1(40 min): 自测

打开 `notes/` 目录,从 Day 1-20 的笔记里挑 10 个核心概念,**合上笔记**,在新文件 `notes/21-self-test.md` 里:
- 用大白话讲清楚每个概念
- 做完再对照笔记看哪些讲错了 / 漏了

10 个推荐自测题:
1. Cursor 三种模式各啥时候用
2. Context Engineering vs Prompt Engineering 区别
3. Tools / Workflow / Agent 区别
4. 神经网络的"训练"具体在干啥
5. Attention 的 Q/K/V 是啥
6. Transformer 跟 RNN 比的革命性贡献
7. Embedding 解决什么问题
8. RAG 三步走
9. Function Calling 是同步还是异步
10. ReAct 的循环是什么

#### Part 2(40 min): 下阶段计划

写 `reflections/post-21-days-plan.md`:
- 哪些 topic 我真懂了(打 ✅)
- 哪些还虚(打 ⚠️)
- 我接下来想往哪个方向走:
  - 应用层:做 AI 产品 side project
  - 原理层:Karpathy 后面 4 集 + 动手学深度学习
  - 论文层:跟沐神精读路线学 30 篇

#### Part 3(40 min): 完结仪式

- 在 `PROGRESS.md` 全部 ⬜→✅
- 在 `reflections/week-03-summary.md` + `reflections/final-summary.md` 写完
- 把整个仓库 push 到 GitHub
- 给自己一个像样的奖励 🏆

### ✅ 完成判定

- [ ] 自测完成
- [ ] 下阶段计划写完
- [ ] PROGRESS 全部 ✅
- [ ] GitHub push 成功
- [ ] **你已经完成 21 天 AI 修炼**——值得一杯像样的酒

# 📚 21 天学习计划总览

> 节奏:每天 2 小时,3 周完成
> 设计原则:**理论 + 可视化 + 代码 + 实战**,4 件套循环

---

## 🎯 终态目标(21 天后达到的能力)

| 维度 | 现在 | 21 天后 |
|------|------|---------|
| Cursor 使用 | 能用 ⌘+L 简单聊天 | 三种模式切换自如,能写 .cursor/rules,能用 Composer 跑完整 feature |
| Prompt 设计 | 凭感觉写 | 能写"系统级"prompt,知道怎么设计 context,会用 examples |
| AI 原理 | 黑盒 | 能讲清楚:神经网络如何学习、Transformer/Attention 怎么工作、LLM 如何生成 token |
| 代码实操 | 没碰过 ML | 能跟 Karpathy 视频从零写一个 mini-GPT |
| Agent 工程 | 听过没用过 | 理解 Tools/Workflow/Agent 区别,能搭最小 RAG 和 Agent demo |
| MCP / Function Call | 模糊 | 能用 Function Call 给 AI 接外部工具 |

---

## 📅 三周节奏

### Week 1 — AI 工具使用 + Prompt Engineering(实战派)

> 先解决"会用"——这是你立刻能在工作中用到的

| Day | 主题 | 输入 | 实战 |
|-----|------|------|------|
| 1 | Cursor 三种模式 + 快捷键 | Cursor Docs 的核心章节 | 在 online-ordering-h5 上至少跑 3 次每种模式 |
| 2 | Prompt Engineering Overview | Anthropic 官方 | 重写你 5 个常用 prompt |
| 3 | Effective Context Engineering | Anthropic 那篇神文 | 设计 1 个完整的 context 模板 |
| 4 | Cursor Rules 进阶 | Cursor Rules 文档 | 给 online-ordering-h5 写一份新 .cursor/rules |
| 5 | Building Effective Agents | Anthropic 那篇 | 画图区分 Tools/Workflow/Agent |
| 6 | Composer 全流程实战 | — | 在 online-ordering-h5 加一个完整功能(自选,可以是订单状态过滤之类) |
| 7 | 周总结 + Prompt 模板沉淀 | — | 把本周写过的 prompt 整理到 `practice/prompt-experiments/` 留作模板 |

详见 [`week-01-cursor-and-prompts.md`](./week-01-cursor-and-prompts.md)

---

### Week 2 — AI 原理 + Transformer + LLM 基础(理论派,但用代码 / 视频)

> 解决"懂原理"——不懂底层就只能停在使用层

| Day | 主题 | 输入 | 实战 |
|-----|------|------|------|
| 8 | 神经网络是啥(3B1B Ch1-2) | YouTube 56min × 1.5 倍速 | 用大白话写 `notes/` 下笔记 |
| 9 | 梯度下降 + 反向传播(3B1B Ch3-4) | 同上 | 自己画一遍权重更新流程图 |
| 10 | Transformer 概览(3B1B Ch5) | YouTube 27min | 梳理:输入 → token → embedding → ... → 输出 token,每一步是啥 |
| 11 | Attention(3B1B Ch6 + Jay Alammar 图解) | YouTube + 图解博客 | 用前端打比方解释 Q/K/V |
| 12 | Transformer 论文精读(沐神) | B 站视频 | 跟着把 paper 关键段落标重点 |
| 13 | 从零写 GPT(Karpathy 上半) | YouTube 90min | 跟着写 micrograd / makemore 部分 |
| 14 | 从零写 GPT(Karpathy 下半) + 周总结 | YouTube 90min | 跑通自己的 mini-GPT,生成几个 token 看看 |

详见 [`week-02-ai-fundamentals.md`](./week-02-ai-fundamentals.md)

---

### Week 3 — Agent 工程化 + RAG + MCP(应用派,业界最热)

> 解决"会做工程"——这是大家都在抢的能力

| Day | 主题 | 输入 | 实战 |
|-----|------|------|------|
| 15 | Embedding 原理 + 模型选型 | OpenAI Cookbook + Hugging Face | 用 sentence-transformers 跑一次 embedding |
| 16 | RAG 原理 + Chunking 策略 | LangChain RAG 文档 | 用本地文档建个最小向量库 |
| 17 | Function Calling / Tool Use | OpenAI + Anthropic 文档 | 写一个让 AI 调你天气 API 的 demo |
| 18 | MCP 协议 | Anthropic MCP spec | 安装一个 MCP server 试试 |
| 19 | ReAct + Lilian Weng Agent 综述 | 论文 + 博客 | 画一张 ReAct 工作流图 |
| 20 | 实战 Agent / RAG demo | — | 自选:用现有素材搭最小 demo 跑通 |
| 21 | 总复习 + 自测 + 下阶段计划 | — | 用今天 2 小时把 21 天的核心概念在白板上讲一遍给自己听 |

详见 [`week-03-agent-engineering.md`](./week-03-agent-engineering.md)

---

## ⚠️ 关键纪律

1. **2 小时不要拖到 3 小时**——超时是失败信号,要么任务太重要拆,要么效率不行要复盘
2. **每天必须留 30 分钟实战**——纯输入不算学
3. **每天必须留 10 分钟反思**——记到 `reflections/`,这是吸收
4. **周日必须做周总结**——不做下周直接乱
5. **失败了不掩饰**——"卡在反向传播"比"今天看完了!"有用
6. **找规律重于追进度**——如果发现你周二总跳课,那就给周二降级而不是硬扛

---

## 📈 节奏可调整范围

如果某周完成度 < 60%:
- 暂停下一周,**先补本周**
- 评估是不是任务设计太重——可以拆成 2 周

如果某周完成度 > 90% 且实战质量高:
- 可以把下一周提前 1 天
- 多出来的时间做"扩展阅读"(每周底部都会列 3-5 篇可选材料)

---

## 🎓 21 天后的 Next Step(暂定,周三再讨论)

完成 21 天后,可以选:

- **方向 A: 应用层深入**——做一个真实的 AI 产品 side project(比如给 online-ordering-h5 加个 AI 客服)
- **方向 B: 原理深入**——继续 Karpathy "Zero to Hero" 后面 4 集,或读《动手学深度学习》
- **方向 C: 论文之路**——按沐神的论文精读路线学 30 篇经典

到时候根据你的兴趣再选。

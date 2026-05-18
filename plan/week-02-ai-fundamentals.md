# Week 2 — AI 原理 + Transformer + LLM 基础

> 本周目标:从"会用 AI"升级到"懂 AI 怎么工作"
> 总时长:14 小时(每天 2h × 7)
>
> ⚠️ 本周内容偏重输入(看视频/读文章),但每天都要有动手代码或图——纯看不算学

---

## Day 8(2h)— 神经网络是啥(3Blue1Brown Ch1-2)

### 🎯 学习目标

- 理解神经网络从"输入"到"输出"是怎么算的
- 知道权重(weights)和偏置(bias)是啥,为什么要训练它们

### 📥 输入(60 分钟)

[3Blue1Brown 神经网络系列](https://www.youtube.com/playlist?list=PLZHQObOWTQDNU6R1_67000Dx_ZCJB-3pi)(B 站官方搜"3Blue1Brown"也有中文)

按顺序看:
- Chapter 1: But what is a neural network?(19 min,1.5x = 13 min)
- Chapter 2: Gradient descent(21 min,1.5x = 14 min)

### 📝 实战(60 分钟)

- 用大白话写 `notes/08-neural-network-basics.md`
- 必须包含一张你**自己画**的图(纸笔拍照或 Excalidraw)展示前向传播
- 用前端打比方:神经网络的层 vs 函数链式调用

### ✅ 完成判定

- [ ] 笔记写完(用前端类比解释清楚一个概念)
- [ ] 一张自画图
- [ ] 反思

---

## Day 9(2h)— 梯度下降 + 反向传播(3B1B Ch3-4)

### 🎯 学习目标

- 理解"训练"具体在干啥(梯度下降找最小值)
- 理解反向传播为啥要"反"着传

### 📥 输入(70 分钟)

- 3B1B Chapter 3: What is backpropagation really doing?(13 min)
- 3B1B Chapter 4: Backpropagation calculus(10 min,数学吃力可以跳)

### 📝 实战(50 分钟)

- 笔记 `notes/09-gradient-descent-backprop.md`
- 自己画"训练循环图":数据 → 前向 → loss → 反向 → 更新权重 → 再来
- 用前端类比:loss 像啥 / gradient 像啥

### ✅ 完成判定

- [ ] 笔记 + 训练循环图
- [ ] 反思

---

## Day 10(2h)— Transformer 概览(3B1B Ch5)⭐

### 🎯 学习目标

- 知道 GPT 这种 LLM 从输入到生成 token 的完整流程
- 理解 token / embedding / unembedding / softmax temperature

### 📥 输入(60 分钟)

[3B1B Ch5: Transformers, the tech behind LLMs](https://www.youtube.com/watch?v=wjZofJX0v4M)(27 min × 1.5x = 18 min,值得看 2 遍)

### 📝 实战(60 分钟)

- 笔记 `notes/10-transformer-overview.md`
- 必须画一张完整流程图:从一句话输入到 token 输出
- 解释 temperature 参数怎么影响输出(写代码实例对比)

### ✅ 完成判定

- [ ] 完整流程图
- [ ] 笔记
- [ ] 反思

---

## Day 11(2h)— Attention 机制(3B1B Ch6 + Jay Alammar 图解)⭐⭐

### 🎯 学习目标

- 彻底搞懂 Q / K / V 是啥
- 理解 self-attention 和 multi-head attention 的区别

### 📥 输入(80 分钟)

- [3B1B Ch6: Attention](https://www.youtube.com/watch?v=eMlx5fFNoYc)(26 min)
- [Jay Alammar - Illustrated Transformer](https://jalammar.github.io/illustrated-transformer/)(20 min 阅读)

### 📝 实战(40 分钟)

- 笔记 `notes/11-attention-mechanism.md`
- **挑战**:用前端打比方解释 Q/K/V(写到笔记里)
- 提示:Q 像 React 的 useEffect 的 deps?V 像 props?自己想个

### ✅ 完成判定

- [ ] 笔记 + 你的"前端类比"段落(必须有)
- [ ] 反思

---

## Day 12(2h)— Transformer 论文精读(沐神)

### 🎯 学习目标

- 看懂《Attention Is All You Need》核心架构图
- 知道论文哪些贡献当年是革命性的

### 📥 输入(90 分钟)

[沐神 B 站 - Transformer 论文精读](https://www.bilibili.com/video/BV1pu411o7BE)(约 75 min)

### 📝 实战(30 分钟)

- 笔记 `notes/12-attention-is-all-you-need.md`
- 摘录论文中的 1 张关键图,标注每个组件
- 写"如果今天让你设计 LLM,你会沿用哪些 / 改哪些"

### ✅ 完成判定

- [ ] 笔记 + 论文关键图标注
- [ ] 反思

---

## Day 13(2h)— Karpathy 从零写 GPT(上半)⭐⭐⭐

### 🎯 学习目标

- 跟着写代码,真正理解 LLM 内部结构

### 📥 输入 + 实战(全部 120 分钟)

[Karpathy - Let's build GPT: from scratch, in code, spelled out](https://www.youtube.com/watch?v=kCc8FmEb1nY)(2h,本日只看前半 1h)

边看边写代码到 `practice/code-experiments/day-13-mini-gpt-part1/`:

- 跟着创建 bigram model
- 跑通最小训练循环
- 生成第一段文字(很烂没关系)

### ✅ 完成判定

- [ ] 代码跑通(能生成乱码)
- [ ] 笔记 `notes/13-build-gpt-part1.md`(包含跑通的截图)
- [ ] 反思

---

## Day 14(2h)— Karpathy 从零写 GPT(下半)+ 周总结

### 📥 输入 + 实战(90 分钟)

继续看 Karpathy 视频后半,跟着实现 attention 加进来。

代码继续写到 `practice/code-experiments/day-14-mini-gpt-part2/`

### 📝 周总结(30 分钟)

写 `reflections/week-02-summary.md`:
- 本周学到的 5 个核心概念
- 本周写的 2 段最满意的代码
- 卡住的点(可能是数学,可能是某个细节)
- 哪些下周要复习

### ✅ 完成判定

- [ ] 代码:mini-GPT 能在你的字符集上训练并生成像样的输出
- [ ] 周总结写完
- [ ] PROGRESS.md 全部更新

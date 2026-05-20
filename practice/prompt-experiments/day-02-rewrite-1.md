# Day 2 Prompt 重写练习 #1

## 原版

```
我有个 Vue 列表页,渲染特别慢,帮我优化下。
```

## 重写版(整理后)

```xml
<role>
你是 10 年前端经验的资深工程师,熟悉 Vue 3 性能优化(虚拟列表、懒加载、v-memo)
和移动端 H5 的常见瓶颈。
</role>

<context>
项目背景:海外点餐 H5(uni-app 项目)的菜品列表页

业务结构:
- 菜品按类分组,典型场景约 200 条菜品 + 10-20 个分类
- 左右结构:左侧是分类侧边栏,右侧是菜品列表
- 点击左侧分类 → 右侧自动滚动到对应类目
- 滚动右侧 → 左侧高亮跟随
- 列表项高度不一(有的菜品名长、有图、有标签)
- 布局需可配置:支持左右栏 或 上下栏 切换
- 点击菜品 → 打开详情页,需带 dishId 参数

性能问题:
- 当前首屏渲染 3.5s
- 滚动卡顿(明显掉帧)
- 切分类时白屏 ~500ms

数据格式:
items: [
  { id: '1', name: '宫保鸡丁', price: 28, image: 'xxx.jpg', categoryId: 'c1', tags: ['辣','招牌'] },
  ...约 200 条
]

已经试过:
- 给 v-for 加了 :key
- 没用其他优化方案
</context>

<task>
分析当前 3 个性能问题的根因,给出优化方案。要求:
1. 优先解决"首屏 3.5s → 1s 内"
2. 滚动 60fps
3. 不引入大型新依赖(vue-virtual-scroller 这种小工具可以)
4. 必须考虑"列表项不等高"这个约束(标准虚拟列表方案不能直接用)
5. 必须保留"左右联动滚动"功能
</task>

<output_format>
- 用 markdown
- 总长不超过 500 字
- 必须分 3 部分:① 瓶颈分析 ② 优化方案(带代码) ③ 取舍说明
- 代码用 ```vue 代码块
- 先 <thinking> 分析,再 <answer> 给方案
</output_format>

<example_output>
<thinking>
[👈 这里你来填一句:你希望 AI 思考时从哪个角度切入?]
</thinking>

<answer>
[👈 这里你来填一句:你希望 AI 答案的"开头第一句"是什么?]
</answer>
</example_output>
```

## 我用了哪些原则

- [x] **Clear & direct**: 200 条 / 3.5s / 1s / 60fps / 不引入大依赖等具体参数
- [x] **XML tags**: role / context / task / output_format / example_output 5 段
- [x] **Examples**: example_output 占位(待填)
- [x] **Let AI think**: thinking + answer 嵌套
- [x] **Iteration**: 这是第一版,实际用时还会再改

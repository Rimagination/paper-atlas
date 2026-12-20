---
title: Paper Atlas
emoji: 🧭
colorFrom: indigo
colorTo: purple
sdk: docker
pinned: false
license: mit
app_port: 7860
---

# Paper Atlas

**论文图谱探索工具。** 输入一篇论文的标题或 DOI，查看它周围的研究。可以在图谱、列表和详情之间切换，沿着相关论文继续阅读。

**Explore a paper citation graph from a title or DOI.** Start with a paper you know, inspect nearby studies on the map, then switch to the list or detail view to decide which paper to read next.

## 如何解读连线 / Reading the graph

- **引用图谱 / Citation map** 结合共同参考文献和共被引关系寻找相邻论文。Two papers can be close because they cite the same sources or are cited together. A link need not represent a direct citation.
- **主题回退 / Topic fallback** 在引用覆盖不足时按主题相似度展示。When citation data are sparse, the interface labels the topic-based fallback. Check the original references before attributing a citation.

## 开发入口 / Development

[前端 / Frontend](frontend/) · [后端 / Backend](backend/) · [容器构建 / Dockerfile](Dockerfile)

[Hugging Face Spaces configuration](https://huggingface.co/docs/hub/spaces-config-reference)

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

<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/paper-atlas-handdrawn-minimal-1200.webp" alt="Paper Atlas" width="620">
</p>

<div align="center">

# Paper Atlas

**简体中文** · [English](./README.en.md)

**[打开 Paper Atlas 论文图谱](https://paperatlas.scansci.com/)**

从一篇熟悉的论文出发，用标题或 DOI 找到相关研究。先在图谱上观察相邻论文，再切换到列表和详情，决定下一篇读什么。

</div>

## 快速开始

1. 输入论文标题或 DOI。核对检索结果中的论文信息，选中目标论文。
2. 在图谱中选择一个相邻节点，打开详情。记下它与起点论文可能共同关注的问题。
3. 切到列表对照其他候选论文，再回到原文核实引用关系。

## 如何解读连线

| 图谱依据 | 可以用来做什么 | 需要核实什么 |
| --- | --- | --- |
| 共同参考文献或共被引 | 找到使用相同文献的研究，或后来经常被一起引用的论文 | 连线不能证明两篇论文直接互引 |
| 主题相似度 | 引用覆盖不足、界面提示切换到主题匹配时，扩展阅读范围 | 主题接近不能证明存在引用关系 |

例如，若要写“论文 B 引用了论文 A”，请打开 B 的参考文献表核对 A 的标题或 DOI。

## 本地运行与部署

安装 Docker 和 Compose 后，在仓库根目录运行以下命令。开发配置会启动前端、后端和 Redis，使用端口 `5173`、`8000` 和 `6379`。请在可信的本地开发环境中使用。

```bash
docker compose up --build
```

服务启动后，打开 [本地前端](http://localhost:5173)。分别查看[前端](frontend/)、[后端](backend/)与 [Compose 配置](docker-compose.yml)了解实现。单容器部署使用根目录的 [Dockerfile](Dockerfile)，暴露端口 `7860`，健康检查路径为 `/health`。

[Hugging Face Spaces 配置参考](https://huggingface.co/docs/hub/spaces-config-reference)

## 作者名片

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="川柏同学的名片，含 GitHub 账号 Rimagination 和微信二维码。点击查看原图。"></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub Star 变化曲线 · Rimagination/paper-atlas">
    </picture>
  </a>
</p>

[查看交互版 Star History](https://www.star-history.com/?repos=Rimagination%2Fpaper-atlas&type=date&legend=top-left)

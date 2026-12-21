<p align="center">
  <img src="https://raw.githubusercontent.com/Rimagination/scansci-portal/main/assets/covers/paper-atlas-handdrawn-minimal-1200.webp" alt="Paper Atlas" width="620">
</p>

<div align="center">

# Paper Atlas

[简体中文](./.github/README.md) · **English**

**[Open Paper Atlas](https://paperatlas.scansci.com/)**

Explore a paper citation graph from a title or DOI. Inspect nearby studies on the map, then use the list and detail views to choose what to read next.

</div>

## Quick start

1. Enter a title or DOI. Check the matching record and select the paper you meant.
2. Pick a neighboring node and open its details. Identify a question the two studies may have in common.
3. Compare other candidates in the list, then check the original sources for direct citations.

## Reading the graph

| Basis for a link | What it can show | What to verify |
| --- | --- | --- |
| Shared references or co-citations | Two papers draw on the same sources or are cited together by later work. | A link alone cannot show that one cites the other. |
| Topic similarity | The interface labels this fallback when citation coverage is sparse. Use it to expand a reading list. | Related topics alone provide no evidence of a citation. |

For example, before writing that paper B cites paper A, look up A's title or DOI in B's bibliography.

## Development and deployment

With Docker and Compose installed, run the command below from the repository root. The development stack publishes ports `5173` for the frontend, `8000` for the API and `6379` for Redis. Run it in a trusted local environment.

```bash
docker compose up --build
```

Once the services start, open the [local frontend](http://localhost:5173). See the [frontend](frontend/), [backend](backend/) and [Compose configuration](docker-compose.yml). For a single container, the root [Dockerfile](Dockerfile) uses port `7860` with a health check at `/health`.

[Hugging Face Spaces configuration](https://huggingface.co/docs/hub/spaces-config-reference)

## About the author

<p align="center">
  <a href="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp"><img src="https://raw.githubusercontent.com/Rimagination/easygee/main/assets/readme/author-card.webp" width="800" alt="Contact card for 川柏同学 with GitHub handle Rimagination and a WeChat QR code. Open the full-size image."></a>
</p>

## Star History

<p align="center">
  <a href="https://www.star-history.com/?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left">
    <picture>
      <source media="(prefers-color-scheme: dark)" srcset="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left&amp;theme=dark">
      <img src="https://api.star-history.com/svg?repos=Rimagination%2Fpaper-atlas&amp;type=date&amp;legend=top-left&amp;theme=light" width="720" alt="GitHub star history for Rimagination/paper-atlas">
    </picture>
  </a>
</p>

[Open the interactive Star History chart](https://www.star-history.com/?repos=Rimagination%2Fpaper-atlas&type=date&legend=top-left)

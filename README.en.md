# Paper Atlas

[简体中文](./README.md) · **English**

**[Open Paper Atlas](https://paperatlas.scansci.com/)**

Explore a paper citation graph from a title or DOI. Inspect nearby studies on the map, then use the list and detail views to choose what to read next.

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

# InfinityBlue API documentation

[中文文档](https://docs.inb.cc/zh/index) · [English documentation](https://docs.inb.cc/index) · [Model catalog and pricing](https://api.getinfinityblue.com/pricing)

The site covers model selection, authentication, chat, multimodal inputs, image and video generation, and speech workflows. Start with the model guide to match a task to an API key group.

## Content

Each guide has an English page at the root and a Chinese counterpart under `zh/`. The `openapi/` directory contains five self-contained OpenAPI 3.1 specifications per language. The language trees, reference groups and redirects live in `docs.json`.

## Local checks

```sh
npm install
npm run lint
npm run dev
```

Keep endpoint paths, examples and parameter schemas aligned in both languages. Check generated pages, links and downloads against actual API behavior before publishing. Keep API keys and temporary download URLs out of examples.

# Sairaj940

## freellmapi/

A copy of [FreeLLMAPI](https://github.com/tashfeenahmed/freellmapi) (MIT license, see `freellmapi/LICENSE`),
taken from upstream commit `d480802`. It is a self-hosted, OpenAI-compatible router over the free tiers
of many LLM providers.

Run it locally (Node 20.18+ and below 25):

```bash
cd freellmapi
npm ci
npm run build
node server/dist/index.js   # dashboard + API on http://localhost:3001
```

Then open the dashboard, create the account, add provider keys on the **Keys** page,
and use the unified API key shown there with any OpenAI client at `http://localhost:3001/v1`.

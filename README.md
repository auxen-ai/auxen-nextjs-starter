# Auxen Next.js Starter

A minimal Next.js chatbot wired to your own [Auxen](https://auxen.ai) dedicated LLM endpoint. Zero external SDK dependencies — just `fetch` against Auxen's OpenAI-compatible API.

[![Deploy with Vercel](https://vercel.com/button)](https://vercel.com/new/clone?repository-url=https%3A%2F%2Fgithub.com%2Fauxen-ai%2Fauxen-nextjs-starter&env=AUXEN_API_BASE,AUXEN_API_KEY&envDescription=Per-instance%20base%20URL%20and%20API%20key%20issued%20by%20the%20Auxen%20dashboard&envLink=https%3A%2F%2Fauxen.ai)
[![Deploy to Render](https://render.com/images/deploy-to-render-button.svg)](https://render.com/deploy?repo=https://github.com/auxen-ai/auxen-nextjs-starter)
[![Deploy on Netlify](https://www.netlify.com/img/deploy/button.svg)](https://app.netlify.com/start/deploy?repository=https://github.com/auxen-ai/auxen-nextjs-starter)
[![Deploy on Railway](https://railway.com/button.svg)](https://railway.com/new/template?template=https%3A%2F%2Fgithub.com%2Fauxen-ai%2Fauxen-nextjs-starter)

## What this is

- Next.js 15 (App Router) chat UI
- Edge-runtime route handler at `/api/chat` that streams from your Auxen instance
- ~100 lines of code, no external SDKs — survives upstream version churn
- Tailwind for styling

## Quickstart

1. Provision an Auxen instance at [auxen.ai](https://auxen.ai). You will be issued:
   - A per-instance **base URL** of the form `https://api.auxen.ai/v1/inst_xxx/v1`
   - A per-instance **API key** prefixed `auxk_`
2. Use this repo as a template, or clone it:
   ```bash
   git clone https://github.com/auxen-ai/auxen-nextjs-starter.git
   cd auxen-nextjs-starter
   npm install
   ```
3. Copy `.env.example` to `.env.local` and fill in your Auxen credentials:
   ```bash
   cp .env.example .env.local
   ```
4. Run the dev server:
   ```bash
   npm run dev
   ```
5. Open [http://localhost:3000](http://localhost:3000) and start chatting.

## Deploy to Vercel

Click **Deploy with Vercel** above, paste your `AUXEN_API_BASE` and `AUXEN_API_KEY` into the env-var prompt, and Vercel builds + hosts the app in a couple of minutes.

## Configure the model

Default is `llama-3.1-8b`. Override with `AUXEN_MODEL`:

```bash
AUXEN_MODEL=qwen2.5-14b
```

Auxen catalog: `llama-3.1-8b`, `llama-3.1-70b`, `llama-3.2-3b`, `qwen2.5-7b`, `qwen2.5-14b`, `qwen2.5-32b`, `mistral-7b`, `mistral-nemo-12b`, `mixtral-8x7b`, `gemma2-9b`, `phi-3-mini`, `command-r-7b`. Set `AUXEN_MODEL` to whichever model your instance is provisioned to serve.

## How it works

Auxen instances expose the OpenAI Chat Completions wire format. The route handler is a thin proxy that forwards messages + adds the bearer token:

```ts
// app/api/chat/route.ts
const upstream = await fetch(`${process.env.AUXEN_API_BASE}/chat/completions`, {
  method: "POST",
  headers: {
    "Content-Type": "application/json",
    Authorization: `Bearer ${process.env.AUXEN_API_KEY}`,
  },
  body: JSON.stringify({ model, messages, stream: true }),
});
return new Response(upstream.body, {
  headers: { "Content-Type": "text/event-stream" },
});
```

The browser parses the SSE stream directly. That's the whole integration.

## Want a heavier SDK setup?

If you prefer the [Vercel AI SDK](https://sdk.vercel.ai/) instead of plain `fetch`, swap the route handler to use [`@auxen/ai-sdk-provider`](https://www.npmjs.com/package/@auxen/ai-sdk-provider):

```ts
import { createAuxen } from "@auxen/ai-sdk-provider";
import { streamText } from "ai";

const auxen = createAuxen({
  baseURL: process.env.AUXEN_API_BASE,
  apiKey:  process.env.AUXEN_API_KEY,
});

export async function POST(req: Request) {
  const { messages } = await req.json();
  const result = streamText({ model: auxen("llama-3.1-8b"), messages });
  return result.toUIMessageStreamResponse();
}
```

This starter intentionally avoids the AI SDK to keep the dependency surface minimal — the AI SDK has been moving fast and version compatibility across `ai`, `@ai-sdk/react`, and provider packages is brittle.

## Pricing

Auxen bills per-minute of dedicated GPU runtime, not per token. See [auxen.ai/pricing](https://auxen.ai/pricing).

## License

MIT

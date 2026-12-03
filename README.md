# AI-Based Leaf Analysis

A Next.js prototype for checking a plant-leaf photo with Google Gemini. Upload a photo to get a possible identification, a short explanation, and suggested next steps, then ask follow-up questions in the same analysis view. Treat the output as a starting point, not a confirmed diagnosis.

## Run locally

Use a Node.js version supported by the repository's Next.js dependencies and a Google AI API key. Create a root `.env.local` file and keep it out of version control:

```dotenv
GEMINI_API_KEY=your-development-key
```

`GOOGLE_API_KEY` is also accepted. Do not put the key in a `NEXT_PUBLIC_*` variable.

```sh
npm ci
npm run dev
```

Open [http://localhost:3000](http://localhost:3000) and choose a leaf image. The image is sent to the configured Google model for analysis; use images you have permission to upload. If the provider rejects the configured model or credentials, check the model and key in the Google account used for development.

## Project layout

| Path | Purpose |
| --- | --- |
| [`src/app`](src/app) | App Router pages and follow-up action |
| [`src/components/leaf-analysis-client.tsx`](src/components/leaf-analysis-client.tsx) | Image selection, analysis display and follow-up UI |
| [`src/ai/flows`](src/ai/flows) | Genkit image analysis and question-answering flows |
| [`src/ai/genkit.ts`](src/ai/genkit.ts) | Google model and provider configuration |
| [`docs/blueprint.md`](docs/blueprint.md) | Project design notes |

The current app invokes Genkit flows from Next.js. It does not ship a separate FastAPI, PyTorch, or worker-queue service.

## Verify changes

```sh
npm run typecheck
npm run build
```

Run type checking separately: the current Next.js configuration allows the build to proceed despite TypeScript errors. For a local smoke test, check a clear photo, an unclear photo, a follow-up question, and the error state when the provider is unavailable.

This is an educational prototype. Verify any treatment decision with a qualified local source before acting.

Built by [Shreeharsh Patil](https://github.com/shreeharsh-patil).

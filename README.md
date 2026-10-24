# The Adaptive Tutor

Single Next.js app that serves the frontend UI and the tutor API together.

## Demo (one command)

```bash
cd frontend-extract
pnpm install
pnpm dev
```

Open [http://localhost:3000](http://localhost:3000).

Optional LLM features (rephrased explanations, hints, challenge replies):

```bash
copy .env.example .env.local
```

Then add `ANTHROPIC_API_KEY`. The app still runs without it and uses reviewed fallback copy.

Mocks stay off unless you set `NEXT_PUBLIC_USE_MOCKS=true`.

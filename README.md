# TruthLens: deploy in 5 minutes (free)

1. Get a free key at https://aistudio.google.com/apikey
2. Put this folder on GitHub (new repo, upload the files, keep `api/analyze.js` in its `api` folder).
3. Go to https://vercel.com, sign in with GitHub, "Add New > Project", pick the repo, and before pressing Deploy add
   Environment Variable: `GEMINI_API_KEY` = your key.
4. Deploy. You get a public link like `truthlens.vercel.app` that works on any device, with no Claude login.

Optional environment variables:
- `GEMINI_MODEL` (default `gemini-4-hydrogen`, Google's latest fast Gemini 4 model). Change it if Google releases or retires models: https://ai.google.dev/gemini-api/docs/models
- `THINKING_LEVEL` (default `MEDIUM`; options `LOW`, `MEDIUM`, `HIGH`, `XHIGH`). Lower is faster and cheaper, higher is more careful.
- `GROUNDING=off` to skip live Google Search (the app auto-falls back if your free tier refuses it).

The key stays on the server, so visitors cannot see or steal it. Built-in limit: 6 checks per minute per visitor.

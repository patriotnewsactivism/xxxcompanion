# Repository Guide: Companion (xxxcompanion)

An adult AI companion and erotica roleplay platform for verified adults (18+), runnable standalone or embedded in Surge.

## Critical Rules & Toolchain

- **Package manager**: `bun` only. Never run `npm` or `yarn`.
- **Dev server**: Never run `next dev` or `bun dev` (the sandbox environment handles dev processes automatically).
- **Commit sequence**: Always run verification before committing:
  ```bash
  bun typecheck && bun lint && git add -A && git commit -m "descriptive message" && git push
  ```
- **Database commands**:
  - `bun db:generate`: Generates Postgres migration SQL from `src/db/schema.ts` (does not require a live database).
  - `bun db:migrate`: Applies migrations via `src/db/migrate.ts` (requires `DATABASE_URL`).

## Architecture & Framework Quirks

### Database (Supabase Postgres + Drizzle ORM)
- The stack uses `drizzle-orm/pg-core` with `postgres-js` (`postgres`), connecting to Supabase Postgres.
- **Build-safe lazy client (`src/db/index.ts`)**: Evaluates with a placeholder URL when `DATABASE_URL` is absent so `next build` / page data collection succeeds without DB access. Real connection is lazy on first query. Do not replace this with eager connection initialization.
- **Transaction pooler compatibility**: Supabase pooler on port 6543 (transaction mode / Supavisor) fails with prepared statements. `src/db/index.ts` sets `prepare: false` when connecting to poolers on `:6543`, and requires `ssl: "require"`.
- **Row-Level Security (RLS)**: All public tables have RLS enabled with zero Data API policies. All application DB access must run server-side via the backend Postgres connection; direct browser/anon Supabase access is rejected by design.

### Dual Auth & Session Model (Standalone vs. Surge Embed)
- **Standalone site**: Uses HTTP-only cookies (`user_id`, `age_verified`).
- **Surge embed (`/embed`)**: Third-party cookies are blocked in iframes. Surge posts a Supabase access token, exchanged at `/api/bridge` for an HMAC bearer token (`sw1.*`).
- **API routes**: Always resolve the user via `getSessionUserForRequest(request)` / `getSessionUserIdForRequest(request)` from `@/lib/session`, never cookie-only `getSessionUser(request)`.
- **Client fetches**: Always use `authFetch` from `@/lib/bridgeClient` instead of native `fetch` so bearer tokens attach automatically when embedded.

### Safety & Content Policy (Erotica Persona Engine)
- The platform is an explicit adult entertainment service for verified adults.
- **Legality-only moderation (`src/lib/safety/moderation.ts`)**: Moderation blocks *only* legally mandatory categories: minors/age-play, non-consensual acts (rape/drugging), real-person deepfakes, and self-harm.
- **Do not add moralizing guardrails**: Consensual adult sexual content, kinks, BDSM, and explicit dirty talk are core features. System prompts (`src/lib/persona/prompt.ts`) place minimal boundaries at the end of the prompt so the LLM does not refuse adult roleplay.

### AI Providers & Voice Engine
- **Text generation (`src/lib/ai/provider.ts`)**: Request-time fallback chain: `ADULT_CHAT_ENDPOINT` (OpenAI-compatible) -> OpenRouter Venice Uncensored (`cognitivecomputations/dolphin-mistral-24b-venice-edition`) -> OpenRouter free -> Cerebras -> Groq -> Cohere -> Mistral.
- **Voice TTS & STT (`src/lib/ai/voice.ts`)**: Gemini 2.5 Flash TTS primary (`GEMINI_API_KEY`) with natural-language acting directions (`INTENSITY_LADDER`, `MOOD_PRESETS`, `CLIMAX_INSTRUCTION`); Grok TTS fallback (`XAI_API_KEY`); Gemini Flash inline STT for voice input.

## Memory Bank Maintenance

After completing significant changes, update the relevant memory bank files in `.kilocode/rules/memory-bank/` before finishing:
- `context.md`: Current state, recently completed items, session history.
- `tech.md` / `architecture.md`: When tech stack, environment variables, or system design change.


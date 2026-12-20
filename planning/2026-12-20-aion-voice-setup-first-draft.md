# Aion voice setup and first draft: what is actually left

_Researched: 2026-12-20 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

Note: the section 26 doc is not in the clone, so I worked from the code. Also, both premises in the question are stale (see below).

## Current state

The premises are out of date. The primer is dated 2026-04-10; the code has moved a long way.

- `aion_config` exists: `supabase/migrations/20260101000000_baseline_schema.sql:15058` (`jsonb NOT NULL DEFAULT '{}'`), originally added in `pre-baseline/20260407140000_aion_voice_foundation.sql:7`.
- Typed config with `voice {description, example_message, guardrails}`, `learned`, follow-up rules and kill switch: `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12-73`. Read/write actions: `getAionConfig` (:84), `saveAionVoiceConfig` (:178), `resetAionVoiceConfig` (:214).
- The `/api/aion` stub is gone. `/api/aion/chat`, `draft-follow-up`, `learn-from-edit`, `dispatch`, `capture` etc. exist under `src/app/api/aion/`.
- `draft-follow-up` is authed, tier-gated, honors the kill switch and passes `aionConfig.voice` into the prompt: `src/app/api/aion/draft-follow-up/route.ts:20-62`; voice injection in `src/app/api/aion/lib/generate-draft.ts:62-72`.
- The chat route already has a `save_voice_config` tool (`src/app/api/aion/chat/tools/core.ts:118-142`), a draft tool that uses voice, learned vocabulary and memory (`core.ts:410`), and a voice read-back tool (`core.ts:574`).
- Onboarding state machine: `aion-chat-types.ts:226-249`. A workspace with no stored voice gets a synthesized default and counts as "configured" (`aion-config-helpers.ts:17-45`, `aion-chat-types.ts:248`).
- Edit learning is wired: `ChatInterface.tsx:283` posts to `/api/aion/learn-from-edit`.
- `/aion` is a real page (`src/app/(dashboard)/aion/page.tsx`) rendering `ChatInterface`. The "Brain paused" string only survives in other files (grep hit in `ChatInterface.tsx` is unrelated to the pause; I did not verify the old banner is gone from the deal Lens).

## Intended state

Daniel writes about how he talks to clients and gets a draft in that voice, with edits feeding back. The design intent in the code comments matches: an explicit voice-tuning flow, a safe default so nobody is blocked, and learning from edits layered on top.

## The gap

The backend loop is built. What is missing is the first-run experience and legibility:

- The default-voice synthesis (`aion-config-helpers.ts:17`) means voice is never "unset", so the explicit onboarding flow is skipped by default. The only way into tuning is the sidebar overflow "Tune Aion's voice", which resets config and then tells you to "start a new chat" (`AionSidebar.tsx:998-1008`). That is indirect.
- There is no direct text surface for voice. `settings/aion/AionSettingsView.tsx` has zero voice references. A three-paragraph free-write has no obvious home; the chat tool takes three structured fields (`core.ts:128-131`), so free prose depends on the model splitting it correctly.
- No "preview a draft in my voice" step right after saving. Drafts appear only when a deal has a follow-up, or when asked in chat.
- No observable check that voice is actually applied (the voice read-back tool exists, but nothing shows the prompt that was used).

## Options

### Option A: Voice card in Settings with live preview
- **What it is:** A "Voice" section in `settings/aion` with one large textarea (free prose), an example-message field and guardrails, calling `saveAionVoiceConfig`. A "Preview" button runs `generateFollowUpDraft` against a canned sample deal context and shows the result inline.
- **Effort:** small to medium (one view component, one preview server action).
- **Main risk:** a synthetic sample deal may not feel like a real client, weakening the "that sounds like me" moment.
- **Unlocks:** a stable place to edit voice, a regression check when prompts change.

### Option B: Fix the chat path only
- **What it is:** Make the "Tune voice" action open a new chat primed with the onboarding prompt, and have `save_voice_config` accept a single prose blob that the model decomposes.
- **Effort:** small.
- **Main risk:** depends on model behavior; harder to test and no persistent editing surface.
- **Unlocks:** little beyond a smoother first run.

### Option C: Do nothing new, verify with a real deal
- **What it is:** Set voice through chat today, trigger a draft on a live deal, and judge before building anything.
- **Effort:** small (an hour of use).
- **Main risk:** hides the discoverability gap for other users.
- **Unlocks:** evidence for where the real friction is.

## Recommendation

Do Option C first for an hour, then build Option A. The pipeline is already end to end, so the open question is quality and discoverability, not plumbing. Run it on a real deal and write down what is off (voice not respected, wrong register, edits not learned). Then ship the Settings voice card with preview, since a persistent, visible voice surface with an immediate sample draft is exactly the "write three paragraphs, see a draft" moment you described, and it does not depend on chat prompt behavior. I'm accepting a synthetic preview deal in exchange for a deterministic, testable flow. Skip Option B; it polishes the least inspectable path.

## Next steps for Daniel

1. Open `/aion`, say how you talk to clients, confirm `save_voice_config` fires, then check `aion_config.voice` on your workspace row.
2. Trigger a draft on a real deal via `/api/aion/draft-follow-up` or the deal card and note what misses your voice.
3. Edit the draft and send; confirm `learn-from-edit` stored vocabulary swaps in `aion_config.learned`.
4. Update `planning-primer.md` "Current notable state": remove the stub and missing-column claims.
5. If gaps hold, queue a follow-up item: "Settings voice card with preview, files: `settings/aion/AionSettingsView.tsx`, `aion-config-actions.ts`".

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:226-249`
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:998-1008`, `ChatInterface.tsx:283`
- `src/app/api/aion/draft-follow-up/route.ts`, `lib/generate-draft.ts`, `chat/tools/core.ts`, `learn-from-edit/route.ts`
- `src/app/(dashboard)/settings/aion/page.tsx`
- `supabase/migrations/20260101000000_baseline_schema.sql:15058`

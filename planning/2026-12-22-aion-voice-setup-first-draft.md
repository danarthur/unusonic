# Aion voice setup and first draft: what is actually left of Phase A

_Researched: 2026-12-22 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is paused and `public.workspaces.aion_config` doesn't exist, what is the minimum path to unblock voice setup plus a first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion draft that respects that voice.

Note: the queue item and `planning-primer.md` (dated 2026-04-10) are stale. Both premises (no `aion_config`, paused Brain tab, stub route) no longer hold. I could not read the design doc (gitignored), so section 26 is unverified.

## Current state

- `aion_config` exists: `supabase/migrations/20260101000000_baseline_schema.sql:15058`, typed in `aion-config-actions.ts:12-73` (voice, learned, follow-up rules, kill switch).
- The `/api/aion` stub is gone. Real routes exist: `chat`, `draft-follow-up`, `learn-from-edit` (`src/app/api/aion/`). `draft-follow-up/route.ts` has auth, tier gate, kill switch, then `generateFollowUpDraft` with `aionConfig.voice` (lines 24-62).
- Voice setup is a chat-driven state machine: `getOnboardingState` (`aion-chat-types.ts:251`) yields no_voice, no_example, no_guardrails, needs_test_draft, configured. The chat prompt asks one question per state (`chat/route/prompts.ts:284-291`), and the `save_voice_config` tool persists answers (`chat/tools/core.ts:118-143`).
- The setup flow is skipped by default. Wk 11 added a synthesized default voice from the workspace name (`aion-config-helpers.ts:24-60`), and `voice_default_derived === true` returns `configured` (`aion-chat-types.ts:251`). The only route back is Sidebar overflow, "Tune Aion's voice", which resets config and says "start a new chat" (`AionSidebar.tsx:1002-1008`).
- Edit learning is wired: `ChatInterface.tsx:283` posts to `learn-from-edit`, which saves vocabulary swaps to `aion_config.learned` and episodic memory (`learn-from-edit/route.ts:98-130`).
- The Deal-card follow-up button calls `/api/aion/draft-follow-up` (`follow-up-card.tsx:348`).

## Intended state

Per the question: one low-friction step where the owner describes their voice in free text and immediately sees a draft in that voice, with edits feeding back. Adjacent pattern: the chat path already composes voice, memory, vocabulary and drafting rules in one prompt builder.

## The gap

- Setup is a 4-turn interview, gated behind a reset plus new chat. Nothing lets you write three paragraphs once and see a draft right away.
- Two draft code paths diverge. Chat uses `buildDraftPrompt(context, channel, voice, memoryContext, learned.vocabulary, rules)` (`core.ts:410`, `:516`). The Deal-card path uses `buildFollowUpPrompt(context, channel, voice)` (`generate-draft.ts:52-72`) and ignores learned vocabulary and memory. A voice tuned in one place can look different in the other.
- Free-text voice is stored in three fields (description, example, guardrails), so one blob must be split into three.
- `planning-primer.md` is stale and will mislead later runs.

## Options

### Option A: Voice panel with instant preview
- **What it is:** A single settings surface (textarea plus optional example and rules). Save calls `saveAionVoiceConfig` (`aion-config-actions.ts:178`), then immediately calls `generateFollowUpDraft` against a sample or real deal and shows the result beside the input. A cheap extraction call can split the blob into description, example and guardrails.
- **Effort:** medium
- **Main risk:** Another surface alongside the chat onboarding, so two ways to set voice.
- **Unlocks:** The exact flow Daniel described; tune-and-retry loop in seconds.

### Option B: Make the chat flow reachable in one click
- **What it is:** Change "Tune Aion's voice" to reset and open a fresh chat already in the setup state, ending in the existing test draft (`needs_test_draft`).
- **Effort:** small
- **Main risk:** Still a 4-turn interview, not "write 3 paragraphs and see".
- **Unlocks:** Uses the existing state machine unchanged.

### Option C: Unify draft prompt builders only
- **What it is:** Make `generateFollowUpDraft` use the same `buildDraftPrompt` inputs as chat (vocabulary, memory, rules).
- **Effort:** small to medium
- **Main risk:** Does not improve setup UX at all.
- **Unlocks:** Consistency, so any voice work shows up everywhere.

## Recommendation

Do C first, then A. C is the correctness prerequisite: a voice panel that previews through a path ignoring learned vocabulary would show Daniel a draft that differs from what the chat and learning loop produce. Then A delivers the literal goal. Keep the chat interview as the guided path, and have the panel write to the same `aion_config.voice`, so there is one source of truth. Skip B on its own; it polishes the slower path. Tradeoff: two entry points to the same config, which is acceptable because both end in `saveAionVoiceConfig` or `updateAionConfigForWorkspace`.

## Next steps for Daniel

1. Confirm the premise: open `/aion` and check whether "Tune Aion's voice" plus a new chat reaches the interview and test draft.
2. Compare `buildFollowUpPrompt` (`src/app/api/aion/lib/generate-draft.ts:52`) with `buildDraftPrompt` in `chat/tools/core.ts` and decide the shared signature.
3. Refactor `generateFollowUpDraft` to take memory, vocabulary and rules; update `draft-follow-up/route.ts` to load them.
4. Add a `previewVoiceDraft` server action reusing the route's gate and kill-switch checks.
5. Build the panel with `stage-panel`, textarea left and draft right, wired to `saveAionVoiceConfig`.
6. Refresh `planning-primer.md` "Current notable state" and queue the follow-up question about the extraction call.

## References

- `src/app/api/aion/draft-follow-up/route.ts`, `lib/generate-draft.ts`, `learn-from-edit/route.ts`
- `src/app/api/aion/chat/tools/core.ts:118,410,516`; `chat/route/prompts.ts:284-291`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`, `lib/aion-chat-types.ts`
- `components/AionSidebar.tsx:1000`, `ChatInterface.tsx:283`
- `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx:348`

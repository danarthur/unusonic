# Aion voice setup and first real draft: the minimum path

_Researched: 2026-12-21 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is paused and `public.workspaces.aion_config` doesn't exist, what is the minimum path to unblock voice setup and a first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

(The design doc is not in the clone. This research relies on the code only.)

## Current state

The premise is stale. The primer's "as of 2026-04-10" notes no longer match the code.

- `workspaces.aion_config` exists: `jsonb NOT NULL DEFAULT '{}'` (`supabase/migrations/20260101000000_baseline_schema.sql:15058`, `src/types/supabase.ts:7895`).
- The config type has `voice { description, example_message, guardrails }`, `learned`, `follow_up_playbook`, `onboarding_state`, `kill_switch` (`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:11-75`).
- Voice persistence is done: `saveAionVoiceConfig` (`aion-config-actions.ts:178`), `resetAionVoiceConfig` (`:211`), a deep-merge `updateAionConfigForWorkspace` (`:~262`), and an LLM tool `save_voice_config` (`src/app/api/aion/chat/tools/core.ts:118`).
- `/api/aion/route.ts` is gone. The real routes are `src/app/api/aion/chat/route.ts` and `src/app/api/aion/draft-follow-up/route.ts:1-73`. The draft route is authenticated, tier-gated, honors `kill_switch`, and passes `aionConfig.voice` into `generateFollowUpDraft` (`:44-57`).
- Voice reaches the prompt in both paths: `buildDraftPrompt` (`core.ts:36-46`) and `buildFollowUpPrompt` (`src/app/api/aion/lib/generate-draft.ts:35`). Guardrails are injected as "override all other guidance".
- The Follow-Up Card calls the draft route (`src/app/(dashboard)/(features)/events/components/follow-up-card.tsx:348`).
- Edit learning exists: `src/app/api/aion/learn-from-edit/route.ts:1-148` stores vocabulary swaps in `aion_config.learned`.
- The conversational voice onboarding is a state machine (`no_voice`, `no_example`, `no_guardrails`, `needs_test_draft`, `configured`) in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:~245`. Its prompts live in `src/app/api/aion/chat/route/prompts.ts:284-338`.
- The "Brain tab is paused" string is no longer in the source. The surface is now `/aion` (`src/app/(dashboard)/aion/page.tsx`) with `ChatInterface.tsx` and `AionSidebar.tsx` wired.

The one behavior that defeats the goal: when no voice is stored, `getAionConfig` synthesizes a default from the workspace name and sets `voice_default_derived: true`. `getOnboardingState` then returns `configured` (`aion-chat-types.ts:~247`; `aion-config-helpers.ts:15-45`). Newcomers never see the 3-step flow. They get a generic voice, and "Tune Aion's voice" in the sidebar overflow (`AionSidebar.tsx:1043`) is the only way into the setup.

## Intended state

Daniel writes free-form paragraphs about how he talks to clients. Aion distills them into `voice.description`, `example_message` and `guardrails`, then immediately produces a draft for a real deal using them. Edits then refine the voice over time (already built).

## The gap

- No single-step, free-text voice input. The current flow is a 3 to 4 turn chat interview, and it is skipped by default.
- No surfaced settings form. `src/app/(dashboard)/settings/aion/page.tsx` (77 lines) has no voice field.
- No voice test. A save is not followed by "here is a draft in this voice", except through the chat's `needs_test_draft` step, which is only reached after the interview.
- Test drafts from chat depend on deal context, so a voice test needs a deal picker or a sample deal.

## Options

### Option A: Make the existing chat flow reachable and one-shot
- **What it is:** Keep the chat flow. Make "Tune Aion's voice" open `/aion` with the setup prompt pre-seeded, and add a prompt branch that accepts a single multi-paragraph answer and calls `save_voice_config` with all three fields at once, then drafts for the most recent live deal.
- **Effort:** small
- **Main risk:** The model may split three paragraphs into the three fields badly, and Daniel can't see or edit the result before it is saved.
- **Unlocks:** Fastest path to the stated goal using shipped parts.

### Option B: Settings form, a textarea with an Aion "distill" button and live preview
- **What it is:** Add a voice card to `/settings/aion`: one large textarea, one `generateObject` call (Zod schema = `AionVoiceConfig`) to propose the three fields, editable fields, save via `saveAionVoiceConfig`, then a "Preview on a deal" button that calls `generateFollowUpDraft` for a chosen deal.
- **Effort:** medium
- **Main risk:** Builds a second entry point alongside the chat flow, so there are two surfaces to maintain.
- **Unlocks:** An inspectable, editable voice. This also becomes the home for the learned vocabulary and playbook rules.

### Option C: Remove the synthesized default and force onboarding
- **What it is:** Stop treating `voice_default_derived` as `configured`, so the existing 4-step flow fires for new workspaces.
- **Effort:** small
- **Main risk:** This reverses a deliberate Wk 11 decision (`aion-config-helpers.ts:5-8`). Forcing a block on newcomers is the friction that change was written to remove.
- **Unlocks:** Nothing new for Daniel's own workspace beyond what "Tune voice" already does.

## Recommendation

Option B, with a trimmed scope. The plumbing (storage, prompt injection, gating, learning) is complete, so the missing piece is purely a front door. A chat interview is the wrong shape for "write three paragraphs": it asks the same question three times and hides what was saved. A single textarea, a structured distill call, an editable result and an immediate preview on a real deal matches the goal exactly and shows Daniel the saved voice. I accept a second entry point beside chat. Option A's seeded-chat shortcut is not worth building, because it works against the stated goal of seeing the voice before it is stored.

Skip Option C entirely. Do not touch the default synthesis.

## Next steps for Daniel

1. Confirm the premise: open `/aion`, choose "Tune Aion's voice", and see how far the current flow gets you. This calibrates how much of Option B is really needed.
2. Add a `distillVoice(text)` server action next to `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, using `generateObject` with a Zod v4 `AionVoiceConfig` schema and `getModel` from `src/app/api/aion/lib/models.ts`.
3. Add a voice card to `src/app/(dashboard)/settings/aion/page.tsx`: textarea, "Distill", three editable fields, save via `saveAionVoiceConfig`. Clear `voice_default_derived` on save (already done at `aion-config-actions.ts:188`).
4. Add a "Preview on a deal" action that loads a live deal context (see `AionDealContext` in `events/actions/follow-up-actions.ts`) and calls `generateFollowUpDraft` without recording usage.
5. Update `planning-primer.md`: the Brain-paused, `aion_config`-missing and stub-route notes are stale.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts`
- `src/app/api/aion/draft-follow-up/route.ts`, `lib/generate-draft.ts`, `learn-from-edit/route.ts`
- `src/app/api/aion/chat/tools/core.ts`, `chat/route/prompts.ts`
- `src/app/(dashboard)/settings/aion/page.tsx`

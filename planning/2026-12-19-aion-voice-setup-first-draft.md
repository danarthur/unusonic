# Aion voice setup and first draft: what is actually left

_Researched: 2026-12-19 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

I could not read the design doc (gitignored). **The premise is stale.** The primer is dated 2026-04-10 and the repo has moved a long way since. Both stated blockers are gone, so I rescoped to "what is still missing for the goal."

## Current state

- `aion_config` exists: `Json` column on workspaces in `src/types/supabase.ts:7895`, baseline migration `supabase/migrations/20260101000000_baseline_schema.sql`.
- The Brain tab is gone. No "paused" string remains in `src`. Aion lives as a sidebar (`src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx`) plus `ChatInterface.tsx`.
- Voice shape is `{description, example_message, guardrails}` (`aion-config-actions.ts:12`, `:273-276`). `saveAionVoiceConfig` is at `:178`, `resetAionVoiceConfig` at `:214`.
- A 5-state onboarding machine exists: `no_voice`, `no_example`, `no_guardrails`, `needs_test_draft`, `configured` (`aion-chat-types.ts:225-257`). The chat prompt gets the state (`chat/route/prompts.ts:97-101`).
- Newcomers are auto-set to `configured` with a voice synthesized from the workspace name (`voice_default_derived`, `aion-chat-types.ts:248`). The only entry to real tuning is the sidebar overflow item "Tune Aion's voice" (`AionSidebar.tsx:1043`), which resets voice and re-runs the 4-step flow.
- `/api/aion/draft-follow-up/route.ts` is live and loads workspace voice (`:53-62`). The Follow-Up Card calls it (`events/components/follow-up-card.tsx`). `generate-draft.ts:55-72` injects description, example and guardrails, with guardrails marked as overriding.
- Learning loop exists: `/api/aion/learn-from-edit/route.ts` extracts vocabulary swaps and writes `aion_config.learned.vocabulary` (`:98-119`). `ChatInterface.tsx:283` calls it.
- Tone anchoring from the user's real sent messages exists (`lib/tone-anchoring.ts`) and is used by the chat draft tool (`chat/tools/core.ts:419`).

## Intended state

Per the question: one setup moment where the owner writes free-form paragraphs about how they talk to clients, then a draft appears immediately that visibly reflects it. Drafts from every surface (chat and Follow-Up Card) should behave the same, and edits should keep tuning the voice.

## The gap

- **Two draft paths, divergent prompts.** Chat drafting passes `learned.vocabulary` and drafting rules into `buildDraftPrompt` (`chat/tools/core.ts:410`). The Follow-Up Card path (`generate-draft.ts:50-75`) takes only `voice`, and nothing in `generate-draft.ts`, `tone-anchoring.ts` or `draft-follow-up/route.ts` reads `learned`. Edits teach vocabulary that the Follow-Up Card never uses.
- **Setup is 4 chat turns, not "3 paragraphs."** The flow asks description, example, guardrails one at a time. There is no single freeform box that gets parsed into those three fields.
- **Tuning is buried.** The default-derived voice marks Aion configured, so a new owner never sees setup unless they find the overflow menu.
- **No "instant proof."** `needs_test_draft` exists as a state, but I found no deterministic path that saves the voice and renders a draft against a real deal in one step. This is unverified: I did not trace the chat route's handling of that state.
- Primer is outdated (see Next steps 1).

## Options

### Option A: Close the loop only (parity fix)
- **What it is:** Make `buildFollowUpPrompt` accept `learned.vocabulary`, drafting rules and the tone anchor, sharing one prompt builder with chat.
- **Effort:** small
- **Main risk:** Two builders may differ in more ways than vocabulary. Merge carefully.
- **Unlocks:** Edits made anywhere improve drafts everywhere.

### Option B: Freeform voice intake plus instant draft
- **What it is:** One "Tune Aion's voice" panel with a single textarea. A fast-model call splits it into description, example, guardrails. Save via `saveAionVoiceConfig`, then immediately call `draft-follow-up` on the most recent open deal and show it beside the saved voice.
- **Effort:** medium
- **Main risk:** Parse errors silently misfile an example as a guardrail. Show the parsed fields editable before saving.
- **Unlocks:** The exact "3 paragraphs, instant draft" experience.

### Option C: Mine sent mail instead of asking
- **What it is:** Skip intake. Derive voice from past outbound messages through the existing tone anchor and propose a voice summary for approval.
- **Effort:** medium to large
- **Main risk:** Needs enough sent history. A new workspace has none, and tone-anchoring already falls back to default.
- **Unlocks:** Zero-effort onboarding for later customers.

## Recommendation

Do A, then B. A is a prerequisite: if the instant draft in B is rendered through the Follow-Up Card path, it would ignore learned vocabulary and look worse than chat drafts. A is likely under an hour and removes a real inconsistency. B is the honest answer to your goal and reuses everything that exists (save action, draft route, onboarding state). Skip C for now. It serves future customers, and you are the only user who needs this today. Accepting the tradeoff: B adds one LLM parse step, which is cheap on the fast model, and I am assuming the sidebar is the right home now that the Brain tab no longer exists.

## Next steps for Daniel

1. Refresh `planning-primer.md`. The "Current notable state" section is wrong on the stub route, paused Brain tab and missing `aion_config`.
2. Read `src/app/api/aion/lib/generate-draft.ts` beside `buildDraftPrompt` in `src/app/api/aion/chat/tools/core.ts` and list the differences.
3. Extend `buildFollowUpPrompt` with `learned.vocabulary` and tone anchor, and pass them from `draft-follow-up/route.ts:62`.
4. Check how the chat route handles `needs_test_draft` (`chat/route/prompts.ts`) to see whether instant draft is partly built.
5. Add the freeform intake panel to the overflow item at `AionSidebar.tsx:1043`, calling `saveAionVoiceConfig`.
6. Confirm the doc's section 26 still matches this scope.

## References

`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion/lib/aion-chat-types.ts`, `aion/components/AionSidebar.tsx`, `src/app/api/aion/draft-follow-up/route.ts`, `src/app/api/aion/lib/generate-draft.ts`, `src/app/api/aion/lib/tone-anchoring.ts`, `src/app/api/aion/learn-from-edit/route.ts`, `src/app/api/aion/chat/tools/core.ts`, `src/app/api/aion/chat/route/prompts.ts`.

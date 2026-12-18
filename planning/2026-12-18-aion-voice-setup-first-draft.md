# Aion voice setup and first draft: what is actually left

_Researched: 2026-12-18 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is paused and `public.workspaces.aion_config` doesn't exist, what is the minimum path to unblock voice setup plus a first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

Note: I could not read the design doc (gitignored). The primer's "current state" (dated 2026-04-10) is stale; the premises below are largely already solved, so I re-scoped to what is still missing.

## Current state

- `aion_config jsonb NOT NULL DEFAULT '{}'` exists on `public.workspaces` (`supabase/migrations/20260101000000_baseline_schema.sql:15058`).
- Typed `AionConfig` carries `voice {description, example_message, guardrails}`, `learned`, `follow_up_playbook`, `kill_switch` (`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:50-74`).
- `saveAionVoiceConfig` merges and writes the voice (`aion-config-actions.ts:178-204`); `resetAionVoiceConfig` returns to onboarding (`:214`), surfaced as "Tune Aion's voice" in the sidebar menu (`AionSidebar.tsx:1043`).
- `/api/aion/route.ts` no longer exists. `/api/aion/chat` runs the real agent with an onboarding state machine (`src/app/api/aion/chat/route.ts:124`; states `no_voice` to `configured` at `aion-chat-types.ts:237-257`).
- `/api/aion/draft-follow-up` is authenticated, tier-gated, kill-switch aware, and loads voice (`src/app/api/aion/draft-follow-up/route.ts:20-62`). The prompt injects voice description, example, and guardrails (`src/app/api/aion/lib/generate-draft.ts:62-76`) on the fast model.
- Edit learning exists: `ChatInterface.tsx:283` posts to `/api/aion/learn-from-edit`, which stores vocabulary under `learned` (`learn-from-edit/route.ts:101-118`).
- Brain-tab "paused" copy: no match in `src/`. The Aion surface is `/aion` (`src/app/(dashboard)/aion/page.tsx`) plus the sidebar.

## Intended state

Owner pastes freeform writing about how they talk to clients, and the first draft on a real deal visibly reflects it, with no 4-step interview. Edits then refine the voice over time. Voice lives in `aion_config` (already the case) and is applied by every draft path.

## The gap

- **Default voice masks onboarding.** `applyVoiceDefaultIfEmpty` synthesizes a generic voice from the workspace name and marks it configured (`aion-config-helpers.ts:34-45`; `aion-chat-types.ts:248`). New workspaces, Daniel's included, never see setup unless they find "Tune Aion's voice".
- **No direct voice editor.** `AionSettingsView.tsx` has no voice reference. The only entry is a destructive reset into a chat interview.
- **Shape mismatch.** Three short fields, not "three paragraphs". Nothing parses freeform prose into them.
- **No instant proof.** `needs_test_draft` exists as a state, but only `aion-chat-types.ts` references it; nothing generates a test draft.
- **Learned vocabulary is not applied to drafts.** `generate-draft.ts` takes only `voice`; it never reads `learned`, so edit learning does not feed the follow-up card.
- **Draft model is Haiku-tier** (`generate-draft.ts:38`, `getModel('fast')`), the weakest option for style fidelity.

## Options

### Option A: Voice editor with live preview in settings
- **What it is:** Add a "Voice" panel to `/settings/aion`: one large textarea (paste 3 paragraphs), a "Preview" button that generates a draft against a sample or real recent deal, and save via `saveAionVoiceConfig`.
- **Effort:** small to medium.
- **Main risk:** Freeform text stuffed into `voice.description` bloats every prompt; needs a length cap.
- **Unlocks:** Immediate feedback loop; works without chat.

### Option B: Fix the chat onboarding path only
- **What it is:** Stop auto-deriving voice for owners; trigger the existing 4-step flow on first Aion open and finish with `needs_test_draft` generating a draft.
- **Effort:** small.
- **Main risk:** Four chat turns is not "write 3 paragraphs and see it"; the interview stays slow.
- **Unlocks:** Uses existing machinery, but little new capability.

### Option C: Voice distillation plus learned-context injection
- **What it is:** Option A, plus one LLM call that distills the pasted text into the three fields, and passing `learned` into `buildFollowUpPrompt`.
- **Effort:** medium.
- **Main risk:** Distillation can drop nuance; keep raw text and show the distilled result for edit.
- **Unlocks:** Edits actually improve drafts; closes the learning loop.

## Recommendation

Option A now, with the `learned` injection from Option C as a small second commit. The infrastructure Daniel thinks is missing is in place; the real blocker is that no UI lets him paste his voice and see a draft, and the default-derived voice hides the setup path. Skip distillation: store the pasted text in `voice.description` (cap around 2000 characters) and keep `example_message` and `guardrails` as optional fields. Try the fast model first, and move drafts to the standard tier only if previews feel generic. I am accepting that the prompt gets longer and that preview calls count against the monthly Aion action limit unless exempted.

## Next steps for Daniel

1. Confirm the premise: open `/aion` and `/settings/aion` and check whether a Brain tab still shows a paused message. I found none in `src/`.
2. Add a Voice section to `src/app/(dashboard)/settings/aion/AionSettingsView.tsx`, wired to `saveAionVoiceConfig`.
3. Add a preview server action that calls `generateFollowUpDraft` (`src/app/api/aion/lib/generate-draft.ts:25`) with the unsaved voice and the most recent active deal's context.
4. Thread `config.learned` into `buildFollowUpPrompt` (`generate-draft.ts:52`) and its two callers (`draft-follow-up/route.ts:55`, `dispatch-handlers.ts:120`).
5. Decide whether previews should skip `recordAionAction`.
6. Update `planning-primer.md` "Current notable state"; it is eight months stale.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts`
- `src/app/api/aion/draft-follow-up/route.ts`, `lib/generate-draft.ts`, `learn-from-edit/route.ts`
- `src/app/(dashboard)/settings/aion/page.tsx`
- Not read (gitignored): `docs/reference/follow-up-engine-design.md` section 26

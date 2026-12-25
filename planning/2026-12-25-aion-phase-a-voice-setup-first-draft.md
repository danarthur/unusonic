# Aion Phase A: minimum path to voice setup and first real draft

_Researched: 2026-12-25 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

I could not read the design doc (gitignored). Note: the question's premises are stale. The primer is dated 2026-04-10, and the code has moved well past it.

## Current state

Most of Phase A is already built:

- `aion_config` exists. It is a `Json` column on `workspaces` (`src/types/supabase.ts:7895`), with typed shape `AionConfig` including `voice { description, example_message, guardrails }`, `learned`, `follow_up_playbook`, `onboarding_state`, `kill_switch` (`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:10-75`).
- Read and write paths exist: `getAionConfig` (`aion-config-actions.ts:84`), `getAionConfigForWorkspace` (`:106`), `saveAionVoiceConfig` (`:178`), `resetAionVoiceConfig` (`:214`), `updateAionConfigForWorkspace` (`:262`).
- Voice setup runs inside chat, not a form. The chat route computes `getOnboardingState(aionConfig)` (`src/app/api/aion/chat/route.ts:124`) and builds a greeting and system prompt from it (`:128`, `:188`). The `save_voice_config` tool persists description, example and guardrails, and sets `onboarding_state = 'complete'` once a test draft is approved (`src/app/api/aion/chat/tools/core.ts:114-138`).
- Drafting is live. `/api/aion/draft-follow-up` has auth, an `active` tier gate, a kill-switch check and voice loading (`src/app/api/aion/draft-follow-up/route.ts:21-60`), then calls `generateFollowUpDraft` (`src/app/api/aion/lib/generate-draft.ts`). `follow-up-card.tsx:348` calls it from the Deal Lens.
- Edit learning exists: `/api/aion/learn-from-edit` stores vocabulary swaps in `aion_config` (`learn-from-edit/route.ts:98`).
- The "Brain Mode is paused" string no longer exists anywhere in `src`. `AionVoice` is mounted inside `AionInput` (`AionInput.tsx:199`). The chat surface is `AionSidebar` and `ChatInterface`.
- Wk 11 section 3.8 changed onboarding: if the stored voice is empty, `getAionConfig` synthesizes a default voice from the workspace name and sets `voice_default_derived` (`aion-config-actions.ts:67-71`, `aion-config-helpers.ts`). The forced 4-step flow is skipped. It is reachable only through "Tune Aion's voice" in the sidebar overflow (`AionSidebar.tsx:1002`).

## Intended state

Daniel opens Aion, pastes three paragraphs about his client voice, and sees a draft in that voice with no further setup. Today's design makes explicit setup optional and opt-in, which is a deliberate choice from Wk 11. The intended experience is not blocked by missing infrastructure. It is either already working or hidden behind one extra step.

## The gap

- No missing table, route or component. The premise "unblock Phase A" is obsolete.
- Voice capture is chat-only, with no single "paste your voice" surface. Because a default voice is synthesized, a new owner never sees the setup prompt unless they find the overflow menu.
- No evidence in the repo that the loop (setup, then deal draft, then edit, then learn) has been exercised end to end on a real workspace. I found no e2e test across `save_voice_config` into `generateFollowUpDraft`.
- Possible blocker: the draft route needs the `active` Aion tier (`draft-follow-up/route.ts:38`). If Daniel's workspace is not on that tier, the draft returns 403 ("Upgrade your plan to use Aion drafts").
- Unverified: whether `generate-draft.ts` composes the saved `voice` via `compose-aion-voice.ts` on every call. I did not trace this fully.

## Options

### Option A: Verify and smoke-test only
- **What it is:** Run the existing flow by hand (tune voice, then draft from a deal's follow-up card), and log every break.
- **Effort:** small
- **Main risk:** Finds problems but leaves the discoverability gap.
- **Unlocks:** An accurate list of real defects instead of guesses.

### Option B: Dedicated voice setup form on the Aion surface
- **What it is:** A three-field panel (description, example message, guardrails) calling the existing `saveAionVoiceConfig`, with a "Preview draft" button that runs `generateFollowUpDraft` against a sample deal.
- **Effort:** medium
- **Main risk:** Duplicates the chat-based onboarding that Wk 11 deliberately built.
- **Unlocks:** The exact "write three paragraphs, see a draft" moment. Also gives the learn-from-edit loop a visible home.

### Option C: Make the existing chat flow the default first-visit path
- **What it is:** Surface `AionFirstVisitPrompt.tsx` (already present) for workspaces where `voice_default_derived` is true, so owners are offered tuning once.
- **Effort:** small
- **Main risk:** Chat-driven setup is slower than a form for someone who already has the three paragraphs written.
- **Unlocks:** Discoverability with almost no new code.

## Recommendation

Do Option A today, then Option B only if A shows the chat flow is the friction. A tells you in about 30 minutes whether any of this is broken. Everything the premise says is missing is already shipped, so writing a new plan before testing would be rework. If the chat flow works but feels slow, build B as a thin form over `saveAionVoiceConfig` with a draft preview. That is the smallest thing that matches the three-paragraphs goal, and it reuses all the existing plumbing. I would skip C unless first-visit discovery turns out to be the actual complaint, since `AionFirstVisitPrompt` may already cover it. The tradeoff accepted: a second voice-setup surface to maintain, in exchange for a faster time to first draft.

## Next steps for Daniel

1. Check the workspace tier is `active`; otherwise the draft route returns 403 (`src/app/api/aion/draft-follow-up/route.ts:38`).
2. Open Aion, use "Tune Aion's voice" (`AionSidebar.tsx:1002`), paste the three paragraphs, and approve a test draft.
3. Inspect `workspaces.aion_config` in the SQL editor and confirm `voice` and `onboarding_state: 'complete'` are saved.
4. Open a deal with a queued follow-up and click draft in `follow-up-card.tsx`; compare the output against your voice.
5. Read `src/app/api/aion/lib/generate-draft.ts` and confirm it uses `compose-aion-voice.ts` with the saved voice.
6. Replace this queue item with whatever step 2 to 4 turned up, or with the Option B form if the chat flow is the friction.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts`
- `src/app/api/aion/chat/route.ts`, `src/app/api/aion/chat/tools/core.ts`
- `src/app/api/aion/draft-follow-up/route.ts`, `src/app/api/aion/lib/generate-draft.ts`
- `src/app/api/aion/learn-from-edit/route.ts`
- `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx`
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx`

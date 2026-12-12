# Aion Phase A: Voice Setup and First Draft

_Researched: 2026-12-12 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**Note on interpretation:** This question was written around 2026-04-10 per the primer. As of 2026-12-12, the described blockers no longer exist. This doc records what was built, identifies the remaining gap, and recommends the next concrete step.

## Current state

The entire Phase A infrastructure exists and is wired.

**Schema:** `aion_config` column is present on `public.workspaces` as `Json` (`src/types/supabase.ts:7895`). The `AionConfig` type (`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:50`) covers `voice`, `learned`, `follow_up_playbook`, `kill_switch`, and `learn_owner_cadence`.

**Voice config actions:** `saveAionVoiceConfig()` (`aion-config-actions.ts:178`) writes the three voice fields (`description`, `example_message`, `guardrails`) via the server client. `getAionConfigForWorkspace()` (`aion-config-actions.ts:106`) reads it via service role for API routes.

**Default synthesis:** When `voice` is unset, `applyVoiceDefaultIfEmpty()` (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`) synthesizes a voice from the workspace name and sets `voice_default_derived: true`. This happens in-memory on every read; nothing is written to the DB.

**Onboarding state machine:** A 5-state machine (`no_voice → no_example → no_guardrails → needs_test_draft → configured`) lives at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:225`. Crucially, `getOnboardingState()` (line 247) returns `'configured'` immediately when `voice_default_derived === true` — meaning new workspaces with no stored voice skip the conversational onboarding.

**Chat route:** `/api/aion/chat/route.ts` is a full LLM orchestrator (not a stub). It reads the onboarding state at line 124, feeds it to `buildGreeting()` and `buildSystemPrompt()`. The greeting at `src/app/api/aion/chat/route/prompts.ts:309` has onboarding-aware prompts for each state. `save_voice_config` and `draft_follow_up` tools exist at `src/app/api/aion/chat/tools/core.ts:118` and `:318` respectively.

**Draft route:** `/api/aion/draft-follow-up/route.ts` is fully functional — auth, tier gate, kill-switch check, `generateFollowUpDraft()` call. The generator at `src/app/api/aion/lib/generate-draft.ts:52` injects the workspace voice into the system prompt when present.

**Brain tab:** `AionPageClient.tsx` renders `ChatInterface`, which renders the full session-aware chat. The sidebar at `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:973` exposes "Tune Aion's voice" in the header overflow. Clicking it calls `resetAionVoiceConfig()` which clears `voice` and `voice_default_derived`, making the next chat session open with the `no_voice` onboarding greeting.

## Intended state

The original goal: open the Brain tab, write three paragraphs about communication style, and immediately see a follow-up draft that respects that voice. The machinery for this exists. What was intended is reachable today via "Tune Aion's voice" → reset → new chat → conversational onboarding → test draft. The design intent is a no-gate, conversational capture flow.

## The gap

- The workspace-name default synthesis (`applyVoiceDefaultIfEmpty`) means every workspace starts as `voice_default_derived: true` → `'configured'` → the conversational onboarding never fires on first open.
- The path to explicit voice setup ("Tune Aion's voice") is a secondary overflow item in the sidebar — it is not surfaced to users who do not know to look for it.
- For the `needs_test_draft` state (all three voice fields filled, explicit save not yet completed), Aion is instructed to generate a test draft via `draft_follow_up`. That path works if there is a deal in the queue, but fails silently with "No deals in the follow-up queue" on a fresh workspace (`core.ts:334`).
- No visible indicator when a workspace is using the synthesized default vs a user-tuned voice.

## Options

### Option A: Voice-not-customized banner in the Brain tab landing

- **What it is:** When `aionConfig.voice_default_derived === true` (synthesized default), render a soft one-line notice in the Brain tab above the input — "Aion is using a default voice for this workspace. Tune it to match how you write." with a "Tune" button that calls `resetAionVoiceConfig()` and starts a new chat. Banner disappears once voice is explicitly saved.
- **Effort:** Small — read `aion_config` server-side in the Brain page (already done for other gates), pass a `voiceIsDefault` prop to `ChatInterface`, conditionally render a banner.
- **Main risk:** `aion_config` is read once on page load; a user who saves voice in another tab will see a stale banner until refresh.
- **Unlocks:** First-run discoverability. The 3-paragraph experience the question described is reachable without knowing the sidebar overflow exists.

### Option B: Standalone voice setup form in `/settings/aion`

- **What it is:** A three-field form (description, example message, guardrails) added to `AionSettingsView.tsx`, bypassing the conversational flow entirely. Already has the action (`saveAionVoiceConfig`); just needs the form UI.
- **Effort:** Small-medium — form component, field validation, success toast, `revalidatePath`.
- **Main risk:** Duplicates the conversational capture path and may confuse users about which one "counts." The conversational path has richer context (Aion asks follow-up questions); a raw form does not.
- **Unlocks:** A direct path for power users who know what they want to write. Useful as a secondary edit surface even if the banner approach (Option A) is the primary first-run flow.

### Option C: Remove the default synthesis bypass for new workspaces

- **What it is:** Flip the logic in `synthesizeDefaultVoice` / `applyVoiceDefaultIfEmpty` so that workspaces with no stored voice start in `no_voice` state rather than `voice_default_derived: true`. The conversational onboarding fires on first open.
- **Effort:** Small code change — one-liner in `aion-config-helpers.ts:39`.
- **Main risk:** Existing workspaces that have been using the synthesized default would be dropped back into onboarding on next chat. That is disruptive. A migration guard (check `created_at` or the presence of any `cortex.aion_sessions`) would be needed to scope the change to truly new workspaces only, adding complexity.
- **Unlocks:** Clean first-run voice setup without any new UI. The "needs_test_draft" test-draft path would also activate once guardrails are set.

## Recommendation

**Option A with Option B as a secondary edit surface.**

The default synthesis bypass was added for good reason — it prevents new users from being gated by onboarding before they see any value. Reverting that (Option C) would punish existing workspaces and add migration complexity. A banner is the right level of friction: visible enough to convert owners who care, light enough to not block owners who do not.

Build Option A first: add `voiceIsDefault: boolean` to the Brain page server component, pass it as a prop, render a one-line `StagePanel` notice with a "Tune" action. That is a 30-minute change. Then add the form fields to `AionSettingsView` (Option B) as an edit path for users who prefer not to do it conversationally. Together they close the discoverability gap without any forced gate.

The `needs_test_draft` empty-queue failure (`core.ts:334`) is a separate, narrower bug — if there are no deals, Aion should offer to draft a hypothetical or explain why a deal is needed, rather than returning a bare error. Fix it when the voice onboarding traffic picks up; it is not blocking today.

## Next steps for Daniel

1. Open the Brain tab on a fresh workspace (or reset voice via the sidebar overflow). Confirm the `no_voice` greeting fires and the conversational onboarding runs end-to-end.
2. Add `voiceIsDefault: boolean` to the Brain page server component (`src/app/(dashboard)/aion/page.tsx`) by reading `aionConfig.voice_default_derived` from `getAionConfig()`.
3. Pass the prop to `AionPageClient` → `ChatInterface` and render a `StagePanel` notice with a "Tune" button that calls `resetAionVoiceConfig()` and calls `startNewChat()`.
4. Add voice form fields to `AionSettingsView.tsx` using `saveAionVoiceConfig` — description textarea, example textarea, guardrails textarea, save button.
5. Fix the `draft_follow_up` empty-queue error message in `src/app/api/aion/chat/tools/core.ts:334` to return a soft explanation rather than a bare error.
6. Smoke-test: reset voice, open Brain tab, describe voice in three chat turns, confirm Aion saves each field and offers a test draft.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionConfig` type, `saveAionVoiceConfig`, `resetAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `synthesizeDefaultVoice`, `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts` — `OnboardingState`, `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts` — `buildGreeting`, onboarding-state greeetings
- `src/app/api/aion/chat/tools/core.ts` — `save_voice_config`, `draft_follow_up` tools
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, voice injection
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:973` — "Tune Aion's voice" affordance
- `src/types/supabase.ts:7895` — `aion_config Json` column on `workspaces`

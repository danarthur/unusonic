# Aion Phase A — voice setup and first draft

_Researched: 2026-12-07 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? The goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**How I understood it:** The queue item's premise is out of date. I'm treating this as: what is the actual current state of voice setup + first draft, and what's genuinely missing to deliver the described experience?

## Current state

**`public.workspaces.aion_config` exists.** It is a live JSONB column typed as `AionConfig` in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:50`. The column stores `voice` (description, example_message, guardrails), `learned` (vocab, patterns), `follow_up_playbook`, `onboarding_state`, and `kill_switch`.

**The chat route at `/api/aion/chat` is a fully-featured 464-line route** (`src/app/api/aion/chat/route.ts:1`) with authentication, streaming, model selection, tool-calling, and rolling conversation summarization. It is not a stub.

**A 5-state voice onboarding machine is wired:** `no_voice → no_example → no_guardrails → needs_test_draft → configured`. `getOnboardingState` is at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`. The cold-open greeting at `src/app/api/aion/chat/route/prompts.ts:311` returns "how would you describe your style?" when state is `no_voice`.

**`save_voice_config` tool is wired** in `src/app/api/aion/chat/tools/core.ts:118`. Saves `voice.description`, `voice.example_message`, `voice.guardrails`, and optionally sets `onboarding_state = 'complete'`.

**`draft_follow_up` tool is wired** in `src/app/api/aion/chat/tools/core.ts:318`. Falls back to the top-priority deal in the follow-up queue when no `dealId` is passed. The `/api/aion/draft-follow-up` standalone route at `src/app/api/aion/draft-follow-up/route.ts:1` is complete and voice-aware.

**`learn-from-edit` is complete** (`src/app/api/aion/learn-from-edit/route.ts:1`). Learns vocabulary and episodic patterns from draft edits.

**The "Brain tab" referenced in the queue entry no longer exists.** Aion is a full standalone page at `/aion`. `AionPageClient` at `src/app/(dashboard)/aion/AionPageClient.tsx:66` renders `ChatInterface` directly.

**The critical blocker for the described goal:** `applyVoiceDefaultIfEmpty` in `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` synthesizes a placeholder voice from the workspace name on every config read when no explicit voice is stored. `getOnboardingState` returns `'configured'` immediately when `voice_default_derived === true` (`aion-chat-types.ts:248`). This means existing workspaces never enter the conversational voice setup flow on cold open — they get the normal greeting, not the onboarding prompt, with a placeholder voice they cannot see.

## Intended state

The described experience: Daniel opens the Aion page, writes how he communicates, Aion saves that as `voice.description`, asks for an example message, asks for guardrails, then generates a draft using the workspace's real follow-up queue. The intent is a first-turn feedback loop where the voice config is set by the owner and immediately reflected in draft output.

The current pipeline achieves this once it is entered. The missing piece is a legible entry point: owners on new workspaces land in a synthesized-default state with no indication that their voice is placeholder copy.

## The gap

- Owners with an existing workspace see a synthesized default voice (`voice_default_derived: true`) and no indicator that it is a placeholder.
- The only way to enter the explicit voice setup flow is via "Tune Aion's voice" in the AionSidebar overflow menu — an affordance Daniel may not know exists.
- The Settings page (`/settings/aion`) handles beta consent only; there is no form to inspect or edit the current voice config.
- If the follow-up queue is empty, `draft_follow_up` returns `{ error: 'No deals in the follow-up queue.' }` with no graceful fallback for new workspaces.

## Options

### Option A: Voice review form in the Aion sidebar

- **What it is:** Add a collapsible "Voice" section to `AionSidebar` that shows the current `voice.description`, `voice.example_message`, and `voice.guardrails` as editable textareas. When the owner saves, calls `saveAionVoiceConfig` and clears `voice_default_derived`. Add a banner if the voice is currently synthesized: "Aion is using a default voice — tune it to match how you write."
- **Effort:** Small (1–2 days). `saveAionVoiceConfig` exists. The sidebar already renders in every Aion session.
- **Main risk:** Form in a sidebar feels secondary. Owners may still not find it.
- **Unlocks:** Owners can inspect and correct the synthesized voice. The first-draft quality immediately improves for teams already using Aion.

### Option B: Synthesized-default banner on cold open

- **What it is:** When `aionConfig.voice_default_derived === true`, the cold-open greeting (which currently goes to the workspace state) instead includes one extra sentence: "I'm using a default voice for now — tell me how you actually write to clients to sharpen my drafts." This keeps everything in-chat. No new UI surface.
- **Effort:** Small (a few hours). One branch in `buildGreeting` at `prompts.ts:301`. The system prompt onboarding block already knows to call `save_voice_config` once the owner responds.
- **Main risk:** The owner answers the voice question, Aion saves it — but the follow-up queue may still be empty, so `draft_follow_up` errors. Need a fallback message for empty-queue workspaces.
- **Unlocks:** Every owner who opens Aion with a fresh workspace gets prompted on first message. Requires minimal code.

### Option C: Dedicated voice setup route at `/aion/setup`

- **What it is:** A multi-step form page that collects description, example, and guardrails, saves via `saveAionVoiceConfig`, and redirects to `/aion`. Linked from the first-time greeting and the Settings page.
- **Effort:** Medium (2–3 days). New route, new components, needs to integrate with the onboarding state machine.
- **Main risk:** Adds a disconnected surface. The power of voice setup is the in-chat feedback loop — a form can't show you a sample draft.
- **Unlocks:** Clearer first-run flow but loses the demo value of watching Aion generate a draft immediately after setup.

## Recommendation

**Ship Option B first, add the empty-queue fallback, then follow with Option A.**

Option B is two hours of code and closes the most damaging gap: an owner who opens Aion today sees a greeting that never hints their voice is placeholder copy. The cold-open is the natural place to surface this — it fires on every first message, it is in context, and the pipeline for saving is already wired.

The one addition B needs: when `draft_follow_up` hits an empty queue, return a text block that says "Your follow-up queue is empty right now — add a deal and I'll draft for the first one that needs attention" instead of a raw error string. That is a one-line change in `core.ts:334`.

Option A (sidebar form) is worth shipping after B because it gives owners a persistent place to inspect and edit the voice they set in chat. Voice config is not a one-time setup; it evolves. The form does not replace the in-chat flow — it supplements it.

Option C adds friction without adding the demo-value of a live draft, so deprioritize it.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts:301` and add a branch in `buildGreeting` for `voice_default_derived === true` that appends a voice-prompt sentence to the state-line greeting. Keep it one sentence: "I'm drafting with a default voice — describe how you write to clients to tune it."
2. Open `src/app/api/aion/chat/tools/core.ts:334` and replace `return { error: 'No deals in the follow-up queue.' }` with a user-readable text response so the empty-queue case lands gracefully in chat.
3. Test the full flow: reset voice config via `resetAionVoiceConfig`, open `/aion`, send a first message, verify Aion asks about voice, save it, verify `aion_config.voice` is updated in the DB.
4. Add an `AionVoiceSection` component to `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx` with read-edit-save for the three voice fields (Option A — can be a follow-on PR).
5. Update the planning primer (`planning-primer.md`) to reflect current state: `aion_config` exists, chat route is live, Brain tab is now `/aion`.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionConfig` type, `saveAionVoiceConfig`, `getAionConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `applyVoiceDefaultIfEmpty`, `synthesizeDefaultVoice`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding state branches in system prompt
- `src/app/api/aion/chat/route/prompts.ts:301` — `buildGreeting`
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` tool
- `src/app/(dashboard)/aion/AionPageClient.tsx` — renders `ChatInterface` at `/aion`

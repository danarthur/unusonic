# Aion voice setup: direct form + test draft

_Researched: 2026-12-09 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

**Most of the question's pre-conditions no longer hold.** Significant infrastructure shipped between the question being queued (April 2026) and this run (December 2026).

What exists today:

- `aion_config` JSONB column on `public.workspaces` — fully live. Read via `getAionConfig` and `getAionConfigForWorkspace` (`src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84-120`).
- `AionVoiceConfig` type (`description`, `example_message`, `guardrails`) — defined at `aion-config-actions.ts:12-16`.
- `saveAionVoiceConfig` / `resetAionVoiceConfig` / `updateAionConfigForWorkspace` — all shipped, all writing through the system client for the `workspaces` RLS gap (`aion-config-actions.ts:178-291`).
- `/api/aion/draft-follow-up` — authenticated, tier-gated, voice-injecting route at `src/app/api/aion/draft-follow-up/route.ts`. Calls `generateFollowUpDraft` which builds the system prompt with `voice.description`, `voice.example_message`, and `voice.guardrails` (`src/app/api/aion/lib/generate-draft.ts:52-90`).
- 5-state onboarding machine (`no_voice → no_example → no_guardrails → needs_test_draft → configured`) at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:225-257`.
- Wk 11 §3.8 bypass: `getAionConfig` synthesizes a default voice from the workspace name and sets `voice_default_derived = true`, which short-circuits the state machine to `configured` (`aion-config-helpers.ts:20-45`). New workspaces never enter the 4-step chat flow.
- Brain tab is live at `/aion` as `ChatInterface` — not paused (`src/app/(dashboard)/aion/AionPageClient.tsx:66-76`).
- "Tune Aion's voice" affordance in the sidebar overflow calls `resetAionVoiceConfig`, clearing the voice and the bypass flag so the state machine can re-enter onboarding via chat (`src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:31-32`).

What does NOT exist:

- A direct form UI for voice capture. `/settings/aion` (`AionSettingsView.tsx`) covers consent and cadence only — no voice config section.
- A "Generate test draft" button that fires against a placeholder deal (not a live deal from the queue).
- Note: `AionVoice.tsx` is a mic/transcription component, not a voice setup form.

## Intended state

Per the queue item, Daniel should be able to: open the Brain tab (or settings), write 3 paragraphs describing his communication style, and immediately see a follow-up draft that reflects that voice. The backend (`saveAionVoiceConfig` + `/api/aion/draft-follow-up`) supports this end-to-end. The missing piece is a direct-write UI that bypasses the multi-turn chat onboarding and fires a test draft against a placeholder deal context rather than waiting for a real follow-up to arise.

## The gap

- `/settings/aion` has no voice config section — no textareas for `description`, `example_message`, `guardrails`.
- No "Generate test draft" affordance anywhere in the UI.
- The current path to explicit voice setup is conversational (Aion guides through 4 chat steps after `resetAionVoiceConfig`), which requires multiple turns and a live deal for a real draft.
- The Wk 11 §3.8 bypass means new workspaces never discover the voice setup path at all — they get a generic synthesized default and move on.

## Options

### Option A: Voice config section in `/settings/aion`

- **What it is:** Add a "Voice & style" section to `AionSettingsView.tsx` with three labeled textareas (`description`, `example_message`, `guardrails`), a save button calling `saveAionVoiceConfig`, and a "Generate test draft" button that calls `/api/aion/draft-follow-up` with a canned `AionDealContext` (placeholder client, 7-day stale proposal, reason = "testing your voice config").
- **Effort:** Small — backend is complete; this is UI + one client fetch. 1–2 hours.
- **Main risk:** Settings discovery is passive — Daniel has to know to look there. The sidebar "Tune Aion's voice" overflow can link to it, but won't surface the form automatically.
- **Unlocks:** A permanent, editable voice home. Any team member can inspect or update the voice without touching the chat. The test draft gives immediate feedback without needing a pending follow-up.

### Option B: Inline voice capture banner in the Brain tab landing state

- **What it is:** When `voice_default_derived = true` (workspace has never explicitly set a voice), show a dismissable banner in `AionLandingStarters` prompting voice setup. Clicking it reveals the same form inline in the chat surface, saves via `saveAionVoiceConfig`, and fires a test draft.
- **Effort:** Small-medium — needs chat landing state changes and a new conditional render path in `ChatInterface.tsx` or `AionLandingStarters.tsx`.
- **Main risk:** Chat surface is already busy (greeting chips, landing starters, scope header). Inline form injection risks visual conflict and complicates the existing AionLandingStarters design.
- **Unlocks:** Surfaces voice setup at first Aion use, before users ever visit settings.

### Option C: Reactivate the conversational 4-step onboarding for new workspaces

- **What it is:** Remove or gate the Wk 11 §3.8 bypass. For workspaces without an explicit voice, let `getOnboardingState` return `no_voice`, which causes the chat route to guide Daniel through the 4-step flow. The final step fires a draft from the first real follow-up in the queue.
- **Effort:** Medium — reverting the bypass is trivial, but the chat route needs to reliably call `saveAionVoiceConfig` after collecting all three fields. Currently the 4-step teaching is in the system prompt, not enforced by structured tool calls.
- **Main risk:** The bypass was added deliberately (Wk 11) because multi-turn setup is friction for new users who just want to ask Aion a question. Reverting it means every new workspace hits the 4-step block before they can chat.
- **Unlocks:** Fully conversational voice capture that mirrors the original design doc vision.

## Recommendation

**Option A.** The backend is complete. This is a pure UI gap, and it's small.

Add a "Voice & style" section to `AionSettingsView.tsx`. Three labeled textareas with existing copy from `synthesizeDefaultVoice` as placeholder text (they're already well-tuned for the domain). Wire save to `saveAionVoiceConfig`. Wire the test draft button to call `/api/aion/draft-follow-up` with a canned deal context — something like: `{ deal: { title: "Voice test", status: "proposal_sent", event_date: null }, client: { contact_first_name: "Alex" }, proposal: { status: "sent", total: null, view_count: 0, item_summary: [] }, followUp: { reason: "Testing your voice config", suggested_channel: "email", recent_log: [] } }`. Display the draft inline below the button.

The tradeoff: settings is a destination, not a first-visit surface. Option B would be more discoverable, but injecting a form into the chat landing is riskier to the existing greeting UX and can follow Option A. Ship the form first, evaluate whether discovery is a problem in practice.

One update also worth making when shipping this: the sidebar "Tune Aion's voice" overflow currently calls `resetAionVoiceConfig` and dumps the user back into chat onboarding. After Option A ships, change it to route to `/settings/aion#voice` instead — the form is a better destination than a chat-guided reset.

## Next steps for Daniel

1. Open `src/app/(dashboard)/settings/aion/AionSettingsView.tsx`. Add a `VoiceConfigSection` below the cadence section — three `<textarea>` fields bound to `description`, `example_message`, `guardrails`.
2. Wire save to `saveAionVoiceConfig` from `aion-config-actions.ts`. Seed field defaults from `getAionConfig()` on load (the page already has server-rendered `state`; pass `voice` as a prop).
3. Add a "Generate test draft" button. On click, fetch `POST /api/aion/draft-follow-up` with the canned deal context above plus `workspaceId` from the existing settings context.
4. Show the draft in a `<pre>` or `AionMarkdown` block inline below the button.
5. In `AionSidebar.tsx`, change the "Tune Aion's voice" `onClick` handler to `router.push('/settings/aion')` instead of calling `resetAionVoiceConfig`.
6. Smoke-test: fill in the form, click "Save", click "Generate test draft", verify the draft reflects the description you wrote.

## References

- `src/app/(dashboard)/settings/aion/AionSettingsView.tsx` — current settings page (consent + cadence only)
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12-16, 178-206` — `AionVoiceConfig` type, `saveAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:20-45` — `synthesizeDefaultVoice`, Wk 11 §3.8 bypass
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:225-257` — 5-state onboarding machine
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation endpoint
- `src/app/api/aion/lib/generate-draft.ts:52-90` — voice injection into system prompt
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:31-32` — "Tune Aion's voice" overflow

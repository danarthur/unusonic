# Aion Phase A — voice setup form and first real draft

_Researched: 2026-12-03 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**Note:** The primer context embedded in this question is significantly outdated. The codebase has advanced well past Phase A. This doc re-scopes the question to what's actually missing.

## Current state

**`aion_config` exists and is fully wired.** The column is typed at `src/types/supabase.ts:7895` and read/written by `getAionConfig()` / `saveAionVoiceConfig()` in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84–206`. The `AionVoiceConfig` type (`aion-config-actions.ts:12`) has exactly three fields: `description`, `example_message`, `guardrails` — the "3 paragraphs" of the question.

**The chat route is live**, not a stub. `/api/aion/chat/route.ts` is a full multi-turn handler with an onboarding state machine that already handles all five states: `no_voice → no_example → no_guardrails → needs_test_draft → configured` (`src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:225`). Each state has a forcing prompt in `src/app/api/aion/chat/route/prompts.ts:284–292`.

**The `save_voice_config` and `draft_follow_up` tools exist** (`src/app/api/aion/chat/tools/core.ts:118–649`). The chat can save voice input and generate a draft in the same session.

**The `/api/aion/draft-follow-up` route exists and uses voice config** (`src/app/api/aion/draft-follow-up/route.ts:53–68`). It calls `generateFollowUpDraft` with `aionConfig.voice` already injected into the system prompt.

**The onboarding forcing block is bypassed by default.** `applyVoiceDefaultIfEmpty()` synthesizes a default voice from the workspace name on every config read (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`), setting `voice_default_derived: true`. `getOnboardingState()` returns `'configured'` when that flag is set (`aion-chat-types.ts:248`), so the 4-step forcing flow never fires for new workspaces.

**The only entry point to voice setup is the sidebar overflow.** `resetAionVoiceConfig()` exists (`aion-config-actions.ts:214`) and is wired to a "Tune Aion's voice" item in `AionSidebar.tsx:31`. Clicking it clears the stored voice so the next new chat session enters `no_voice` state. No form exists — after reset, the user must work through the conversational flow one question at a time.

## Intended state

Daniel opens the Aion tab (or sidebar overflow), sees a voice setup form with three textareas labelled around how he talks to clients, writes 3 paragraphs, hits submit, and immediately sees a follow-up draft for a real deal — without having to do 4+ chat turns first.

The 3-field shape (`description` / `example_message` / `guardrails`) already matches `AionVoiceConfig` exactly. The draft machinery (`draft-follow-up` route, `generateFollowUpDraft`) already works. The gap is a form surface that lets the owner fill all three fields in one pass and trigger a draft on save.

## The gap

- No standalone voice setup form component exists in the codebase.
- The existing "Tune Aion's voice" action only resets config and relies on the chat to handle onboarding one question at a time (not one-shot).
- No "submit voice → trigger draft" connection exists outside the chat session.
- For a new workspace, `voice_default_derived` bypasses onboarding entirely — there is no prompt to set up voice at all.

## Options

### Option A: Voice setup form in the Aion sidebar overflow
- **What it is:** Add a `VoiceSetupForm` component (3 textareas) that opens as a modal or inline panel when the user clicks "Tune Aion's voice" in the AionSidebar overflow. On submit: call `saveAionVoiceConfig()`, then fire `sendChatMessage` with a synthetic prompt that triggers the `draft_follow_up` tool for the top queued deal.
- **Effort:** Small — one new component (~120 lines), one edit to `AionSidebar.tsx`, no schema or API changes.
- **Main risk:** The draft requires a deal in the follow-up queue; a fresh workspace with no deals shows "nothing to draft." Need a graceful empty state.
- **Unlocks:** One-shot voice setup from within the Aion tab, with an immediate draft as proof of concept.

### Option B: Remove the `voice_default_derived` bypass so all new workspaces enter the conversational onboarding
- **What it is:** Delete (or flag-gate) the auto-synthesis in `applyVoiceDefaultIfEmpty`. New workspaces start in `no_voice` state; the first chat turn asks about communication style and walks through the 4-step conversational flow. No new UI needed.
- **Effort:** Tiny — 2–3 line change to `aion-config-helpers.ts`.
- **Main risk:** Every new workspace now gets the forced onboarding flow on first open, which may feel abrupt if the user just wants to ask a quick question. Can't see a draft in a single session pass.
- **Unlocks:** Conversational voice onboarding for all new workspaces with zero new UI.

### Option C: Dedicated `/settings/aion/voice` page
- **What it is:** A full settings page (sibling of `AionSettingsView`) with 3 textareas, a "preview draft" section that calls `/api/aion/draft-follow-up` server-side when the user submits, and a live diff showing before/after the voice change.
- **Effort:** Medium — new page, new server action to preview a draft, navigation wiring.
- **Main risk:** Harder to discover (requires navigation to settings); separates voice setup from the Aion chat where drafts are actually used.
- **Unlocks:** Clean editing surface for voice config, good for returning tuning sessions.

## Recommendation

**Option A.** The 3-field `AionVoiceConfig` shape maps perfectly to "write 3 paragraphs." The form can live right inside the existing sidebar overflow action — zero new navigation, no route changes, no schema work. After submit, sending a synthetic `draft_follow_up` message into the chat gives Daniel the immediate proof-of-concept he described.

Option B is a valid background change but doesn't satisfy "immediately see a draft" — the conversational flow still requires 4 turns. Option C is the right long-term home for voice editing but adds unnecessary friction for the first-time setup moment.

One thing to manage: the draft requires a deal in the queue. If the workspace has no active deals, the form should still save the voice config and confirm it's saved — the draft offer becomes "ask Aion to draft a message once you have an active deal." That's honest and doesn't block the core feature.

## Next steps for Daniel

1. Create `src/app/(dashboard)/(features)/aion/components/VoiceSetupForm.tsx` — 3 labelled textareas (`description`, `example_message`, `guardrails`) + a submit button that calls `saveAionVoiceConfig(voice)`.
2. In `AionSidebar.tsx`, change the "Tune Aion's voice" `onClick` from calling `resetAionVoiceConfig()` directly to opening `VoiceSetupForm` pre-populated with the current `voice` from `getAionConfig()`. Call `resetAionVoiceConfig()` only when the user clears the form.
3. On form submit success, call `sendChatMessage({ text: '[voice-setup-complete]', workspaceId })` — the chat route can interpret this synthetic trigger and immediately run `draft_follow_up` for the top queue item.
4. Add a `voice-setup-complete` branch to the chat route prompt handling (alongside the existing onboarding state branches) in `src/app/api/aion/chat/route/prompts.ts`.
5. Add an empty-state path: if the follow-up queue is empty when `voice-setup-complete` fires, respond with "Voice saved. When you have deals in your pipeline, I'll draft against your style — ask me any time." 
6. Test: reset voice config, open the form, fill the 3 fields, submit, verify the draft renders in the chat thread and quotes the voice context in its system prompt.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionVoiceConfig` type, `saveAionVoiceConfig`, `resetAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `applyVoiceDefaultIfEmpty`, `synthesizeDefaultVoice`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:225` — `OnboardingState`, `getOnboardingState`
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx` — "Tune Aion's voice" overflow action
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` tool
- `src/app/api/aion/draft-follow-up/route.ts` — full draft-follow-up route
- `src/app/api/aion/lib/generate-draft.ts` — `buildFollowUpPrompt` with voice injection
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding forcing block

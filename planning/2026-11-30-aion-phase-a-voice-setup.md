# Aion Phase A — voice setup form and first draft

_Researched: 2026-11-30 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

**Premise is outdated.** Both blockers named in the question have already shipped.

`public.workspaces.aion_config` exists. Migration `supabase/migrations/pre-baseline/20260407140000_aion_voice_foundation.sql:7` added the column. The full `AionVoiceConfig` shape — `description`, `example_message`, `guardrails` — is typed at `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12`.

The Brain tab is not paused. `/aion` renders `AionPageClient` → `ChatInterface` with a live `/api/aion/chat` route. The route is authenticated, model-routed, and pulls `aion_config` per turn.

The 4-step chat-based voice onboarding state machine is complete: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. State derivation lives at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`. The chat route injects the current state into the system prompt and the greeting responds to it (`src/app/api/aion/chat/route/prompts.ts:284`).

The draft-follow-up route is wired end to end: `src/app/api/aion/draft-follow-up/route.ts` authenticates, gates on tier, reads `aionConfig.voice`, calls `generateFollowUpDraft` from `src/app/api/aion/lib/generate-draft.ts`. The follow-up card at `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx:348` already calls it.

**The Wk 11 §3.8 bypass.** `applyVoiceDefaultIfEmpty` in `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` synthesizes a voice from the workspace name when no stored voice exists, and sets `voice_default_derived: true`. `getOnboardingState` treats that flag as `configured` (`aion-chat-types.ts:248`), so the 4-step forcing block never fires for most workspaces. The only way to re-enter the chat onboarding is the "Tune Aion's voice" overflow in the Aion sidebar, which calls `resetAionVoiceConfig`.

**What is missing.** There is no standalone form for voice config. `saveAionVoiceConfig` (`aion-config-actions.ts:178`) is a server action with no form surface wired to it. The settings/aion page (`src/app/(dashboard)/settings/aion/AionSettingsView.tsx`) covers only card-beta consent and cadence opt-in — it has no voice fields. The "write 3 paragraphs" experience described in the question does not exist as a UI.

## Intended state

Daniel opens a voice setup form, writes in his own words how he communicates with clients (description), pastes an example message, and optionally adds rules. On save, the voice is stored and a draft is generated for his top queue item so he can verify it immediately. This form is reachable from `/settings/aion` or via the sidebar "Tune Aion's voice" overflow, not buried in a chat flow.

## The gap

- No form renders the three `AionVoiceConfig` fields (description, example_message, guardrails).
- `saveAionVoiceConfig` is called only from chat tools — no direct UI path.
- After saving voice, there is no automatic "here is a test draft" step outside of chat onboarding.
- The "Tune Aion's voice" sidebar overflow only resets the config; it re-enters chat onboarding on the next fresh chat, with no form shortcut.

## Options

### Option A: Voice form in settings/aion

- **What it is:** Add a `VoiceSetupForm` component to `src/app/(dashboard)/settings/aion/`. Three textareas: description (how you write), example (paste a message you sent), guardrails (rules). On submit, calls `saveAionVoiceConfig`. Shows current stored values on load so it doubles as an edit form.
- **Effort:** Small — the server action exists, the settings page exists, only the form component is new. One new file, one import in `AionSettingsView`.
- **Main risk:** No inline draft preview; Daniel writes the form but has to go find the follow-up card to see the effect. The "immediately see a draft" part of the goal is not met.
- **Unlocks:** A direct, discoverable path to voice config without chatting.

### Option B: Voice form in settings/aion + post-save draft preview

- **What it is:** Same as Option A, plus: after a successful `saveAionVoiceConfig` call, the form fetches the top item from `ops.follow_up_queue` for the workspace, calls `/api/aion/draft-follow-up` with that deal context, and renders the resulting draft inline as a preview card.
- **Effort:** Medium — the form + settings integration (Option A, small) plus a client-side fetch to `draft-follow-up` and a preview render. The draft-follow-up route already handles auth and voice injection, so the client call is straightforward.
- **Main risk:** The preview requires at least one item in the follow-up queue. If the queue is empty, the preview is unavailable; handle gracefully with "No pending follow-up to preview."
- **Unlocks:** The exact experience described in the question. Voice → save → draft in one flow.

### Option C: Surface the chat onboarding more prominently

- **What it is:** Keep the existing chat onboarding but add a CTA in the Aion sidebar (or as an inline banner in `ChatInterface` when `voice_default_derived === true`) that says "Aion is using a default voice — tune it." Clicking calls `resetAionVoiceConfig` and starts a new session, triggering the `no_voice` greeting.
- **Effort:** Small — banner/CTA only, no new form or fetch.
- **Main risk:** Chat onboarding is multi-turn (3–4 exchanges minimum). The "write 3 paragraphs" experience is replaced by a back-and-forth. Less tactile than a form; harder to edit later.
- **Unlocks:** Surfaces existing onboarding for workspaces that got the synthesis bypass, without new form work.

## Recommendation

**Option B.** The goal is explicit and specific: Daniel writes, saves, sees a draft. Option A gets halfway there but leaves him hunting for the effect. Option C delivers the right path but through a weaker medium — chat onboarding is good for first-time users who don't know what voice config is, but Daniel knows exactly what he wants to write.

The practical cost of adding the draft preview (the delta between A and B) is low: the route exists, the fetch is straightforward, and the queue is live. The tradeoff you accept is the empty-queue edge case, but that is an unlikely day-one state.

One tradeoff worth naming: the form does not replace the chat-based "teach me" flow for ongoing learning. Learned vocabulary and patterns accumulate through chat. The form is a one-time setup shortcut, not a replacement for Aion's conversational memory. That is intentional and correct.

## Next steps for Daniel

1. Add `src/app/(dashboard)/settings/aion/VoiceSetupForm.tsx` — three `<textarea>` fields bound to `AionVoiceConfig`, pre-populated from `getAionConfig()`, submitting to `saveAionVoiceConfig`. Use `useTransition` + `toast` for feedback.
2. Import and render `VoiceSetupForm` in `AionSettingsView.tsx` above the beta card section. Gate on `isAdmin` if restricting to owners only.
3. After `saveAionVoiceConfig` succeeds, the form component fetches `GET /api/aion/follow-up-queue?limit=1` (or calls `getFollowUpQueue` via a server action) to get the top queued deal.
4. If a deal is returned, `POST /api/aion/draft-follow-up` with its context. Render the response in an inline card below the form — a read-only preview with the draft body and channel label.
5. If the queue is empty, show a soft-state note: "No pending follow-ups right now — your voice is saved and will apply to the next draft."
6. Update the sidebar "Tune Aion's voice" overflow to link to `/settings/aion` instead of calling `resetAionVoiceConfig` directly, so returning to form is one click.

## References

- `supabase/migrations/pre-baseline/20260407140000_aion_voice_foundation.sql` — aion_config column
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `saveAionVoiceConfig`, `getAionConfig`, `AionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `synthesizeDefaultVoice`, `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts` — `OnboardingState`, `getOnboardingState`
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation endpoint
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, `buildFollowUpPrompt`
- `src/app/(dashboard)/settings/aion/AionSettingsView.tsx` — target file for form integration
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:975` — "Tune Aion's voice" overflow

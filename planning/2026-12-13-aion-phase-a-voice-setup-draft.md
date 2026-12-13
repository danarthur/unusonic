# Aion Phase A: voice setup + first real draft

_Researched: 2026-12-13 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

The planning primer is significantly out of date. The following are live today:

**`aion_config` exists.** `public.workspaces.aion_config` is a `Json` column in the generated types (`src/types/supabase.ts`). `AionVoiceConfig` (`description`, `example_message`, `guardrails`) is fully typed at `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12`. Read (`getAionConfigForWorkspace`) and write (`saveAionVoiceConfig`) server actions are implemented at `aion-config-actions.ts:106` and `aion-config-actions.ts:178`.

**The chat route is live.** `/api/aion/chat/route.ts` is a full implementation — authenticated, tier-gated, kill-switch-checked. The 16-line stub mentioned in the primer was replaced.

**The 4-step chat onboarding flow is implemented.** `getOnboardingState()` at `aion-chat-types.ts:247` drives a state machine (`no_voice → no_example → no_guardrails → needs_test_draft → configured`). `buildSystemPrompt()` at `chat/route/prompts.ts:284` injects the appropriate onboarding instruction at each step. `buildGreeting()` returns a matching first message.

**The draft route is fully wired.** `/api/aion/draft-follow-up/route.ts` authenticates the caller, tier-gates, checks the kill switch, reads `aion_config.voice`, and calls `generateFollowUpDraft()`. That function at `lib/generate-draft.ts:52` injects the workspace voice (description, example, guardrails) into the system prompt before calling the model.

**The Brain tab is live.** `AionPageClient.tsx:66` renders `ChatInterface` with `viewState="chat"`. There is no paused banner.

**The critical detail:** `applyVoiceDefaultIfEmpty()` at `aion-config-helpers.ts:35` synthesizes a voice from the workspace name on every config read. When `voice_default_derived === true`, `getOnboardingState` immediately returns `configured` (`aion-chat-types.ts:248`). This means **the 4-step chat onboarding never fires** for any workspace that has a name. The only entry point to re-trigger it is the sidebar overflow "Tune Aion's voice" button, which calls `resetAionVoiceConfig()`.

**No voice setup form exists.** `AionSettingsView.tsx` manages consent/cadence controls only. There is no form where Daniel can write his communication style and immediately see a draft.

## Intended state

Daniel opens Aion (or `/settings/aion`), sees a form with three fields matching the `AionVoiceConfig` schema — communication style description, an example message, and hard rules/guardrails. He fills them in one sitting (the "3 paragraphs" framing). On save, the system immediately generates a draft using the top item from the follow-up queue and renders it inline so he can see his voice reflected. All backend for this exists; only the form UI is missing.

## The gap

- No voice setup form — the only way to set voice is the hidden "Tune Aion's voice" sidebar overflow
- Chat onboarding never fires for workspaces with auto-synthesized voice (all existing workspaces)
- The "3 paragraphs at once" experience doesn't exist — the chat flow collects voice over 3-4 sequential turns
- The test draft at `needs_test_draft` requires an active follow-up queue item; no fallback for empty queues

## Options

### Option A: Surface the existing chat onboarding

- **What it is:** Add a prominent "Set up your voice" link or button in `/settings/aion` and/or the Aion sidebar. It calls `resetAionVoiceConfig()` and routes to the Aion chat where the 4-step onboarding fires.
- **Effort:** Small — one button, one route call, no new UI
- **Main risk:** The experience is still 3-4 chat turns. The "write 3 paragraphs" goal isn't met — it's a conversation, not a form. After step 4, a test draft still requires a queued follow-up item.
- **Unlocks:** Voice-aware drafts end-to-end with minimal new code

### Option B: Add a voice setup form to `/settings/aion`

- **What it is:** A three-field form in `AionSettingsView` — description, example message, guardrails. Submit calls `saveAionVoiceConfig`. On save, the page fetches the top follow-up queue item server-side and calls `/api/aion/draft-follow-up` to render a preview draft inline.
- **Effort:** Medium — new form component (~100 lines), one new server action to fetch the top queue item, draft preview component (can reuse the follow-up card's draft display)
- **Main risk:** If the follow-up queue is empty the draft preview has no context. Needs a graceful fallback ("Save your voice — draft preview appears when you have an active deal in the follow-up queue").
- **Unlocks:** Exactly the stated goal — write in one sitting, see a draft immediately

### Option C: Voice setup banner inside the Aion chat

- **What it is:** Modify `buildGreeting()` for the `configured + voice_default_derived === true` case to return a banner: "Your voice is auto-configured. Want to describe how you actually write?" with a chip to start the 4-step tuning flow. This skips the hidden overflow.
- **Effort:** Small — modify `buildGreeting` and `getOnboardingState` to pass a `voice_default_derived` flag through
- **Main risk:** Still a chat-turn flow, not "write 3 paragraphs at once." The experience feels like being interrupted, not invited. Doesn't fix the form gap.
- **Unlocks:** Discoverability; voice tuning is reachable without digging in overflows

## Recommendation

Option B. The backend is 100% complete — `saveAionVoiceConfig`, `getAionConfigForWorkspace`, `/api/aion/draft-follow-up`, and `generateFollowUpDraft` are all production-ready. The only thing standing between Daniel and the stated goal is a form UI. That's a focused half-day build.

The tradeoff accepted: a draft preview with an empty queue needs a graceful fallback. This is a cosmetic gap, not a functional one — the voice saves regardless, and the draft preview simply shows when there's queue context. Skip a "dummy deal" approach; the form confirmation ("Voice saved. Open a deal to see it in action") is enough for now.

Do not start with Option A: it doesn't meet the stated goal. Option C is a good follow-on (one more discovery path) but should come after the form exists.

## Next steps for Daniel

1. Open `src/app/(dashboard)/settings/aion/AionSettingsView.tsx` and add a `VoiceSetupForm` section below the main card — three `<textarea>` fields for `description`, `example_message`, `guardrails`.
2. Wire the submit button to `saveAionVoiceConfig()` from `aion-config-actions.ts:178` — this action already exists and handles the merge correctly.
3. Add a server action (new, in `aion-config-actions.ts` or a new file) that calls `getTopFollowUpItem(workspaceId)` — queries `ops.follow_up_queue` ordered by `priority DESC, created_at ASC`, limit 1 — and returns the `deal_id` + enough context to build an `AionDealContext`.
4. After a successful save, call `/api/aion/draft-follow-up` with that deal context and the saved voice, and render the result in a `DraftPreviewCard` below the form.
5. If the queue is empty, render: "Voice saved. The preview appears when you have a deal in your follow-up queue." No spinner, no fake draft.
6. Add a "Tune your voice" link to the existing `AionSidebar.tsx` overflow (the `Mic2` icon section around line 20) pointing to `/settings/aion#voice` — so the entry point exists in both places.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionVoiceConfig`, `saveAionVoiceConfig`, `getAionConfigForWorkspace`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `applyVoiceDefaultIfEmpty`, `synthesizeDefaultVoice`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding state injection
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation endpoint
- `src/app/api/aion/lib/generate-draft.ts:52` — `generateFollowUpDraft` with voice injection
- `src/app/(dashboard)/settings/aion/AionSettingsView.tsx` — target file for the form

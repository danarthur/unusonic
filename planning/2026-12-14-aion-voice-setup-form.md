# Aion Phase A: voice setup form + test draft

_Researched: 2026-12-14 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

The queue item premise is outdated. `aion_config` is live today.

**Column:** `public.workspaces.aion_config` is a `Json` column, fully typed at `src/types/supabase.ts:7895`. It is read and written by multiple production paths.

**Voice config pipeline:** `AionVoiceConfig = {description, example_message, guardrails}` is defined at `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12`. `saveAionVoiceConfig` saves it via the server client at `:178`. `getAionConfigForWorkspace` reads it at `:106`.

**Draft generation:** `/api/aion/draft-follow-up/route.ts` is fully implemented — authenticated, tier-gated, kill-switch aware. It calls `generateFollowUpDraft` from `src/app/api/aion/lib/generate-draft.ts`, which injects `voice.description`, `voice.example_message`, and `voice.guardrails` into the system prompt at `:63`.

**Default voice synthesis:** When no voice is stored, `applyVoiceDefaultIfEmpty` (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`) synthesizes a default voice from the workspace name and sets `voice_default_derived: true`. This flag tells `getOnboardingState` to return `configured`, which skips the 4-step conversational onboarding in the chat route (Wk 11 §3.8 short-circuit, `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:248`).

**What "Brain tab" is now:** There is no separate Brain tab component. `AionPageClient` renders `ChatInterface` directly at `src/app/(dashboard)/aion/AionPageClient.tsx:73`. The primer's paused-state note was accurate as of 2026-04-10; the full chat interface is live today.

**Voice re-tuning path:** "Tune Aion's voice" in the sidebar overflow (`src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:975`) calls `resetAionVoiceConfig`, which clears `voice` and `voice_default_derived`, re-entering the 4-step conversational flow. That flow exists in the chat route but requires a full conversation sequence; there is no form-based shortcut.

## Intended state

Daniel opens the Aion page. Because his workspace has only the auto-synthesized default voice (`voice_default_derived: true`), a voice intake panel is visible. He writes 3 paragraphs — tone, what he never says, a typical greeting. He submits. Within a few seconds, a test follow-up draft appears that uses his stated voice, alongside a summary of how Aion understood his style. He can edit the draft inline or accept it and move to the next follow-up.

The result: `aion_config.voice` is populated with his prose, `voice_default_derived` is cleared, and the draft-follow-up path works from that moment forward.

## The gap

- No form or panel exists for voice prose input.
- The existing `saveAionVoiceConfig` action expects 3 discrete fields; there is no path that accepts raw prose and immediately produces a draft.
- `AionLandingStarters` renders when the chat is empty, but it shows inventory CTAs (`src/app/(dashboard)/(features)/aion/components/AionLandingStarters.tsx`), not a voice setup prompt.
- No server action or API route chains voice save + test draft generation in one call.

## Options

### Option A: Settings page form
- **What it is:** Add a `VoiceSetupForm` to `/settings/aion` — three labeled textareas (description, example message, guardrails) backed by `saveAionVoiceConfig`. No test draft inline; user navigates to Aion chat to see the effect.
- **Effort:** Small — one new component, no new server actions.
- **Main risk:** Friction. Daniel context-switches to settings, fills in fields whose labels feel abstract, and never sees confirmation that it worked. Low completion rate.
- **Unlocks:** Voice config is writable via UI for the first time. Useful as a fallback or admin affordance, but doesn't deliver the intended feedback loop.

### Option B: Aion chat landing panel with live draft
- **What it is:** Add a `VoiceIntakePanel` that renders in the Aion chat landing when `voice_default_derived === true`. A single textarea: "Describe how you write to clients." On submit: (1) store the prose as `voice.description` in `aion_config` via `saveAionVoiceConfig`; (2) fetch the most recent pending follow-up from `ops.follow_up_queue`; (3) call `generateFollowUpDraft` and render the result as a `DraftPreviewCard`. No AI extraction needed — `buildFollowUpPrompt` already injects `voice.description` as-is into the system prompt.
- **Effort:** Medium — new `VoiceIntakePanel` component, one new server action to chain save + draft, wire into `ChatInterface` or `AionPageClient` gated on `voice_default_derived`.
- **Main risk:** Fetching the most recent follow-up for a new workspace may return nothing. Needs a graceful empty state ("No pending follow-ups — save your voice and Aion will use it on the next one").
- **Unlocks:** The exact experience described. After this, voice is set, `voice_default_derived` is cleared, and the chat + draft routes use the real voice.

### Option C: One-shot chat message extraction
- **What it is:** Modify the chat route so that a user's first long message (≥150 chars) in a `no_voice` state is treated as voice prose. The model responds: "Got it — I stored your style and here is a test draft." No new UI, no new form.
- **Effort:** Small-medium — requires chat route surgery in `src/app/api/aion/chat/route.ts` and the prompts/tools layer.
- **Main risk:** Magic behavior not surfaced to users. The panel option makes the invite explicit; a hidden chat shortcut is discoverable only by accident or documentation.
- **Unlocks:** Same end state, but only via chat. Settings and sidebar re-tune path remain unchanged.

## Recommendation

Build Option B. The experience described in the queue item is fundamentally a panel interaction, not a chat interaction — the user writes once, sees a result, and continues. Chat onboarding is good for iteration; it is not good for a first commit of "here is how I sound." A panel makes the purpose explicit and removes ambiguity.

The implementation is simpler than it looks: `voice.description` already accepts arbitrary text in the prompt injection path (`generate-draft.ts:63`), so no AI extraction step is needed to make the first draft work. Store the prose verbatim, generate the draft, done. The 3-field structure (`example_message`, `guardrails`) remains available for future refinement through chat.

The empty-state risk is real but low-cost to handle: show the saved confirmation even without a draft, with copy like "Voice saved — Aion will use it on your next follow-up."

Option A is worth shipping as a companion (settings exposure for editing), but should not be the primary entry point. Option C is clever but invisible.

## Next steps for Daniel

1. Create `src/app/(dashboard)/(features)/aion/components/VoiceIntakePanel.tsx` — single textarea, submit button, loading state, inline draft preview using `DraftPreviewCard`.
2. Create `src/app/(dashboard)/(features)/aion/actions/voice-intake-action.ts` — server action that calls `saveAionVoiceConfig({description: prose, example_message: '', guardrails: ''})`, then fetches the top pending follow-up from `ops.follow_up_queue` and calls `generateFollowUpDraft`.
3. Add the follow-up fetch query to `voice-intake-action.ts` — `supabase.schema('ops').from('follow_up_queue').select('deal_id, reason, suggested_channel').eq('workspace_id', workspaceId).limit(1)` and pass through `getDealContextForAion` to build the `AionDealContext`.
4. Wire `VoiceIntakePanel` into `AionPageClient.tsx` — render it above `ChatInterface` when `voice_default_derived === true` (load `aionConfig` server-side and pass as a prop, same pattern as `AionSettingsView`).
5. After the panel saves, call `revalidatePath('/aion')` and hide the panel via local state — the synthesized default is gone so the panel won't reappear.
6. Optionally add a "Tune your voice" link in `AionSettingsView` that opens the same panel via a query param or modal — gives admins a discoverable re-entry point.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionVoiceConfig`, `saveAionVoiceConfig`, `getAionConfigForWorkspace`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `applyVoiceDefaultIfEmpty`, `synthesizeDefaultVoice`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`, `OnboardingState`
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, `buildFollowUpPrompt`
- `src/app/api/aion/draft-follow-up/route.ts` — authenticated draft endpoint
- `src/app/(dashboard)/aion/AionPageClient.tsx` — current Aion page entry point
- `src/app/(dashboard)/(features)/aion/components/DraftPreviewCard.tsx` — reusable draft card component
- `src/types/supabase.ts:7895` — `aion_config: Json` on `public.workspaces`

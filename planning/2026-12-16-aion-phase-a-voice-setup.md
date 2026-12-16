# Aion Phase A: voice setup and first draft

_Researched: 2026-12-16 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

_Note: the primer is dated 2026-04-10. The codebase has moved significantly since then. The findings below reflect the actual state as of this run._

## Current state

The question was asked when the Brain tab was paused and `aion_config` did not exist. Both are now live:

**`aion_config` column exists.** `public.workspaces.aion_config` is a JSONB column. `getAionConfig()` reads it; `saveAionVoiceConfig()` writes it (`aion-config-actions.ts:84`, `aion-config-actions.ts:178`). The shape is `AionVoiceConfig { description, example_message, guardrails }` (`aion-config-actions.ts:12`).

**`/api/aion/draft-follow-up` is fully gated and working.** Auth, tier gate, kill-switch check, voice injection, and usage recording are all in place (`draft-follow-up/route.ts:21-73`). `generateFollowUpDraft` injects the stored voice config into the system prompt at `generate-draft.ts:63`.

**A 5-state onboarding machine exists in the chat route.** States: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. Each state drives a specific greeting and forces a specific chat turn (`aion-chat-types.ts:247`, `prompts.ts:284-291`). The `needs_test_draft` step calls the `draft_follow_up` tool and shows a real draft before marking onboarding complete.

**BUT: the onboarding flow is bypassed for all workspaces.** `synthesizeDefaultVoice()` generates a placeholder voice from the workspace name (`aion-config-helpers.ts:20`), and `applyVoiceDefaultIfEmpty()` injects it on every read (`aion-config-helpers.ts:35`). `getOnboardingState` sees `voice_default_derived: true` and returns `'configured'` immediately — the 4-step forcing block never fires (`aion-chat-types.ts:248`).

**Brain tab is live.** `AionPageClient.tsx:66` renders `ChatInterface` directly. The paused state mentioned in the primer no longer exists.

**`learn-from-edit` captures vocabulary.** When a user edits a draft, `/api/aion/learn-from-edit` extracts vocabulary swaps and writes them to `aion_config.learned` (`learn-from-edit/route.ts:99`).

## Intended state

Daniel opens `/aion`, sees a prompt asking how he communicates with clients. He writes 3 paragraphs. Aion collects description, example, and guardrails across 3-4 turns, then immediately generates a draft using a real deal from his workspace. He approves or edits; `learn-from-edit` captures any changes. After that session, every follow-up draft is voice-matched.

The 4-step conversational flow for this already exists and is code-complete. The gap is purely that it is bypassed.

## The gap

- `getOnboardingState` short-circuits to `'configured'` for `voice_default_derived === true` — the existing 4-step onboarding conversation never fires for any workspace (`aion-chat-types.ts:248`)
- No UI affordance tells the user their voice is a placeholder, or invites them to tune it
- `resetAionVoiceConfig()` exists (`aion-config-actions.ts:214`) but is only surfaced from the AionSidebar overflow (hard to discover)
- The `needs_test_draft` step in the onboarding calls `draft_follow_up`, which requires at least one deal to generate meaningful context — not guaranteed for a brand-new workspace

## Options

### Option A: Landing card when voice is derived
- **What it is:** Add a card to the `/aion` landing pane when `voice_default_derived === true`. "Aion is working with a placeholder voice — set it up and I'll show you exactly how I'll sound." One button calls `resetAionVoiceConfig()` then `startNewChat()`. The chat route then sees `no_voice` and enters the onboarding flow naturally.
- **Effort:** Small — 2 file changes: `ChatInterface.tsx` (add conditional card), one new Server Action helper or reuse `resetAionVoiceConfig`
- **Main risk:** If a workspace has been using Aion for months with the derived default, resetting voice on click clears it and may feel disruptive
- **Unlocks:** The existing 4-step onboarding for every workspace on first visit; no changes to chat-route logic

### Option B: Explicit voice setup step in onboarding flow
- **What it is:** Remove the `voice_default_derived` bypass entirely from `getOnboardingState`. Every workspace that hasn't explicitly set a voice goes through the 4-step flow on first chat open. The derived default is still generated for the prompt injection path (so drafts always have something to work with), but the state machine ignores it.
- **Effort:** Small — 2-line change to `aion-chat-types.ts:248`, plus a Vitest update for the `'configured'` case in the existing test suite (`aion-config-actions.test.ts:97`)
- **Main risk:** Existing workspaces with the derived default that are already actively using Aion would suddenly see onboarding prompts in their next chat — a surprising regression
- **Unlocks:** Clean onboarding state machine; no special-case UI needed

### Option C: Standalone voice setup form in settings
- **What it is:** Add `/settings/aion/voice` — a 3-field form (`description`, `example_message`, `guardrails`) that pre-fills with the derived default and ends with a "Generate test draft" button. No chat interface involved.
- **Effort:** Medium — new settings page, form state, Server Action call, draft preview component, navigation from sidebar
- **Main risk:** Most complex path; duplicates the voice-setup UX that the chat onboarding already handles conversationally, in a less engaging format
- **Unlocks:** A settings-style path for owners who prefer forms over conversation; accessible from `/settings` without opening a chat

## Recommendation

**Option A.** It is the minimum change to unblock the scenario without regressing existing workspaces. The 4-step conversational onboarding is already built, tested, and voice-aware. Option B would force existing active workspaces through onboarding on their next chat — that's a real regression risk. Option C is overbuilt for a problem that is already solved in the chat layer.

The key implementation detail: before calling `resetAionVoiceConfig()` from the landing card, check whether the workspace has any `cortex.aion_sessions` rows (a quick `.count()` call on the system client). If sessions exist, the workspace has been using Aion with the derived default and probably doesn't want to be interrupted — in that case, skip the card entirely or move it to a less prominent position (a one-line link in the sidebar footer). If the workspace has zero sessions, show the card prominently. This distinction cleanly separates "truly first open" from "has been using Aion but never explicitly set voice."

The `needs_test_draft` state does require a deal for a good draft. When there are no deals, the chat model should gracefully offer a "placeholder" draft instead — a quick guard in the tool handler (`chat/tools/actions.ts`, which wraps the draft-follow-up call) would do it.

## Next steps for Daniel

1. Open `src/app/(dashboard)/(features)/aion/components/ChatInterface.tsx`. Find the landing/empty-state render path. Add a conditional: when `aionConfig.voice_default_derived === true` AND session count is zero, render a voice-setup prompt card before the landing starters.
2. The card action should call `resetAionVoiceConfig()` then trigger `startNewChat()`. Both are already available in the component via `useSession()` and the server action import.
3. Run `npm test -- aion-config-actions` to verify the onboarding state tests still pass after any change to `getOnboardingState`. The key assertion is at `aion-config-actions.test.ts:103`.
4. Manually test with a workspace that has `voice_default_derived: true`: visit `/aion`, confirm the card appears, click it, confirm the chat greets with the `no_voice` state ("How would you describe your style?"), walk through all 4 steps.
5. If the workspace has no deals when reaching `needs_test_draft`, confirm the chat model gracefully handles it — look at `src/app/api/aion/chat/tools/actions.ts` to add a guard that surfaces a generic draft when no deal context is available.
6. After confirming it works, consider linking to the voice setup path from `/settings/aion` ("Retune Aion's voice") for discoverability beyond first open.

## References

- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`, `voice_default_derived` bypass
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:20` — `synthesizeDefaultVoice`
- `src/app/api/aion/chat/route/prompts.ts:284` — 4-step onboarding prompt injection
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation gate
- `src/app/api/aion/lib/generate-draft.ts:63` — voice injection in system prompt
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:178` — `saveAionVoiceConfig`, `resetAionVoiceConfig`
- `src/app/(dashboard)/aion/AionPageClient.tsx` — Brain tab entry point

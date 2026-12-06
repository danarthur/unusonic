# Voice Setup + First Draft: Infrastructure Shipped, Discovery Gap Remains

_Researched: 2026-12-06 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

This question was written around 2026-04-10. The infrastructure it was asking about has been shipped. Key findings:

**`aion_config` exists.** Migration `supabase/migrations/pre-baseline/20260407140000_aion_voice_foundation.sql` added `aion_config jsonb NOT NULL DEFAULT '{}'` to `public.workspaces`. It holds `{ voice, learned, follow_up_playbook, onboarding_state, kill_switch }`.

**The Aion chat route is fully implemented.** `src/app/api/aion/chat/route.ts:59` is a complete streaming tool-calling system: auth, rate limiting, tier gating, voice injection into the system prompt, session management, model routing. Not a stub.

**Voice onboarding is fully built.** `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:224` defines the `OnboardingState` machine: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. The cold-open greeting in `src/app/api/aion/chat/route/prompts.ts:301` drives each step conversationally. The `save_voice_config` tool in `src/app/api/aion/chat/tools/core.ts:118` saves description/example/guardrails via chat and advances the state.

**Draft generation is fully wired.** `src/app/api/aion/draft-follow-up/route.ts` exists, is auth-gated, reads `aionConfig.voice`, calls `generateFollowUpDraft()` from `src/app/api/aion/lib/generate-draft.ts`. The `draft_follow_up` chat tool at `src/app/api/aion/chat/tools/core.ts:318` lets Aion generate a draft inline from chat.

**Learn-from-edit is wired.** `src/app/api/aion/learn-from-edit/route.ts` extracts vocabulary swaps and patterns when a user edits a draft.

**The `/aion` page is live.** `src/app/(dashboard)/aion/AionPageClient.tsx:66` renders `ChatInterface` directly — no "paused" state.

**The actual gap: new workspaces never see the onboarding.** `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` — `applyVoiceDefaultIfEmpty` synthesizes a generic voice from the workspace name on every config read and sets `voice_default_derived: true`. Because `getOnboardingState` returns `'configured'` immediately when that flag is true (`src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:248`), the 4-step onboarding never fires for any workspace created after Wk 11. The only entry point to the voice tuning flow is the sidebar overflow menu's "Tune Aion's voice" affordance — a tertiary action requiring two clicks to find.

## Intended state

Daniel opens Aion, writes 3 paragraphs about how he talks to clients, and immediately sees a draft that reflects that voice. This requires a clear, low-friction entry point to the voice tuning flow from the Aion surface itself — either a nudge card, a first-run prompt, or a settings panel. The synthesized default is a reasonable fallback for quick starts, but it should not silently suppress the tuning discovery.

## The gap

- `voice_default_derived: true` bypasses the 4-step onboarding for all workspaces (new and existing)
- The only way to trigger voice setup is sidebar overflow → "Tune Aion's voice" — not discoverable without being told
- No first-run nudge, dismissible card, or settings panel surfaces the voice config
- Drafts from new workspaces use `"Writing for {workspace name}. Sentence case..."` — a generic template, not Daniel's voice

## Options

### Option A: First-run voice nudge card

- **What it is:** When `voice_default_derived === true` and no message has been sent in the current session, render a dismissible inline card at the top of the chat thread: "Aion is using a default voice template. Tune it to match how you actually write." A single CTA calls `resetAionVoiceConfig()` server action, which clears `voice_default_derived` and re-enters `no_voice` state. The 4-step chat onboarding then fires naturally on next session open.
- **Effort:** Small — one new component (~60 lines), one state check in `ChatInterface.tsx`, no new API
- **Main risk:** Card gets dismissed and forgotten; tuning never happens
- **Unlocks:** Daniel's first real voice + draft in a single Aion session

### Option B: Inline voice form in AionSidebar

- **What it is:** An expandable form section in `AionSidebar.tsx` beneath the session list — three labeled text areas for `description`, `example_message`, and `guardrails`. Saves via the existing `saveAionVoiceConfig` server action on blur. Chat onboarding chips become supplementary rather than the primary path.
- **Effort:** Medium — 100-150 lines in AionSidebar.tsx, one new server action validation, re-read of voice design spec
- **Main risk:** Two surfaces for voice config (chat + form) can diverge; form overwrite during active onboarding is confusing
- **Unlocks:** Direct voice editing at any time without resetting the chat state

### Option C: Surfaced voice setup on the Aion landing pane

- **What it is:** When `configured` state has `voice_default_derived: true`, the `AionLandingStarters` renders a "Set up Aion's voice" starter chip alongside the standard action starters. Clicking it fires a synthetic user message that pushes Aion into the description ask. The `voice_default_derived` bypass is left intact — opting in is the user's choice.
- **Effort:** Small-medium — modify `AionLandingStarters.tsx` to accept config state, add chip logic
- **Main risk:** Chip is easy to miss or skip; same discovery problem as the sidebar overflow, just one click shallower
- **Unlocks:** Voice tuning is one click from the natural starting point without disrupting the workspace-level default

## Recommendation

Option A. It delivers the specific experience described in the question: Daniel opens Aion, sees the nudge, clicks "Tune it," types his 3 paragraphs, and within 3-4 conversational turns reaches `needs_test_draft` where Aion generates a real draft using his voice. The card can be rendered in `ChatInterface.tsx` before the message thread, checking `configUpdates?.voice_default_derived` or the initial `aionConfig` passed down from `AionPageClient`. Dismissal can be tracked via a `localStorage` key (single-device convenience; losing it on another device just re-shows the card, which is fine).

Option B is the right next step after voice is captured — once Daniel has his voice in, a form makes editing easier than resetting to onboarding. Build it in a second pass. Option C is weaker because it's still passive; a nudge card is more legible than a chip in a row of chips.

Accepting that the synthesized default keeps serving workspaces that never tune it. That is a reasonable default for new users who don't care about voice customization. The nudge card reaches the ones who do.

## Next steps for Daniel

1. **Check current state.** In the browser, open `/aion` and send a message. If the greeting surfaces workspace snapshot data (not "how do you talk to clients"), `voice_default_derived` is active on your workspace — confirming the gap.
2. **Add the nudge card.** In `src/app/(dashboard)/(features)/aion/components/ChatInterface.tsx`, before the message list, render `<VoiceNudgeCard />` when `aionConfig.voice_default_derived === true` and `messages.length === 0`. Pass `onDismiss` (localStorage flag) and `onTune` (calls `resetAionVoiceConfig`, then `router.refresh()`).
3. **Wire the CTA.** `resetAionVoiceConfig()` from `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:214` already does the right thing — clears voice + voice_default_derived + onboarding_state. Call it, then `router.refresh()` to reload the page and re-derive `no_voice` state.
4. **Test the flow.** After calling reset, start a new chat. Confirm the greeting is `"Hey. I'm Aion — ... How would you describe your style?"`. Type 3 paragraphs. After saving, skip through example + guardrails, then confirm the test draft looks like your actual voice.
5. **Optionally add a voice form.** File path: `src/app/(dashboard)/(features)/aion/components/VoiceConfigPanel.tsx`. Use `saveAionVoiceConfig` for saves. Mount in `AionSidebar.tsx` as a collapsible section below the session list.
6. **Mark onboarding complete.** After approving a draft, the `save_voice_config` tool already accepts `onboarding_complete: true`. Confirm that after the test draft step the greeting switches to the workspace-snapshot variant (the `'configured'` branch in `buildGreeting` at `src/app/api/aion/chat/route/prompts.ts:349`).

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `applyVoiceDefaultIfEmpty`, `synthesizeDefaultVoice`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:224` — `OnboardingState` machine, `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding branching in `buildSystemPrompt`; `301` — `buildGreeting`
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool; `318` — `draft_follow_up` tool
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:214` — `resetAionVoiceConfig`
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, `buildFollowUpPrompt`
- `src/app/api/aion/lib/tone-anchoring.ts` — observed-style tier system (complement to `voice_config`)
- `supabase/migrations/pre-baseline/20260407140000_aion_voice_foundation.sql` — `aion_config` column origin

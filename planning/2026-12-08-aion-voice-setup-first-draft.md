# Aion Phase A: Voice Setup + First Draft

_Researched: 2026-12-08 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**Note on premise drift:** Both premises are now false. The Brain tab (`/aion`) is fully live. `aion_config` exists as a JSONB column on `public.workspaces`. The queue item was written against an earlier codebase state. This doc reframes against what actually exists and identifies the real gap.

## Current state

The entire Phase A infrastructure is already shipped:

**`aion_config` column** — `public.workspaces.aion_config` is live, cast to `AionConfig` in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:50-74`. It carries `voice` (`description`, `example_message`, `guardrails`), `learned`, `follow_up_playbook`, `kill_switch`, and two flags relevant here: `onboarding_state` and `voice_default_derived`.

**5-state onboarding machine** — `getOnboardingState()` at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247-257` maps config to: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. Each state has a distinct greeting in `buildGreeting` (`src/app/api/aion/chat/route/prompts.ts:306-347`) and a distinct system-prompt block (`prompts.ts:284-292`).

**In-chat voice setup tools** — `save_voice_config` (`src/app/api/aion/chat/tools/core.ts:118-137`) saves description, example, guardrails, and can mark `onboarding_complete: true`. `draft_follow_up` (`core.ts:318`) calls `generateFollowUpDraft` which injects the voice config into the system prompt (`src/app/api/aion/lib/generate-draft.ts:52-75`).

**The `/api/aion/chat` route** is fully authenticated (`route.ts:60-66`), rate-limited, tier-gated, and tool-calling with Vercel AI SDK streaming. It is not a stub.

**The gap:** `applyVoiceDefaultIfEmpty` (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35-45`) auto-synthesizes a generic voice from the workspace name on every config read, then sets `voice_default_derived: true`. Because `getOnboardingState` returns `'configured'` immediately when `voice_default_derived === true` (`aion-chat-types.ts:248`), every new workspace skips the designed voice-onboarding flow entirely and lands in the pull-mode greeting. The "Tune Aion's voice" affordance in the sidebar overflow is the only current path back to the explicit flow — it's hidden.

## Intended state

Daniel opens the Brain tab, sees a greeting that acknowledges the auto-synthesized voice and offers to replace it with his real style, types 3 paragraphs, and immediately sees a draft for one of his active deals. This is the journey the 5-state machine already describes — it just never fires for new workspaces.

## The gap

- `voice_default_derived: true` → `getOnboardingState` returns `'configured'` → voice onboarding never surfaces
- `buildGreeting` for `'configured'` state has no branch for `voice_default_derived: true`
- "Tune Aion's voice" CTA is buried in AionSidebar overflow menu (not surfaced on first open)
- No direct path from greeting → `no_voice` onboarding flow without calling `resetAionVoiceConfig` first

## Options

### Option A: Voice-derived chip in the configured greeting

- **What it is:** Pass `config.voice_default_derived` from `route.ts` into `buildGreeting`. When `configured + voice_default_derived`, add a suggestion chip to the greeting: "Teach Aion your actual style." When Daniel clicks it, the message triggers `save_voice_config` with a fresh description and Aion progresses through the onboarding steps naturally until `draft_follow_up` fires.
- **Effort:** Small — two files: `route.ts` (pass the flag), `prompts.ts` (add chip + branch in `configured` case).
- **Main risk:** Chip is easy to dismiss. First-time users may not click it and proceed in auto-voice mode indefinitely.
- **Unlocks:** The designed flow with zero structural changes. Everything else already works.

### Option B: Surface the voice setup on first visit (banner in AionSidebar)

- **What it is:** In `AionSidebar.tsx`, when `config.voice_default_derived === true`, render a small banner above the message input: "Using auto-generated voice — tell Aion how you actually write to clients." A single CTA calls `resetAionVoiceConfig()` and starts a new session. The greeting fires in `no_voice` state.
- **Effort:** Small-medium — `AionSidebar.tsx` needs to read `aionConfig` (already available via `useAionConfig` or a prop) and render the banner. `resetAionVoiceConfig` is an existing server action.
- **Main risk:** Banner adds visual noise for users who prefer the auto-voice. Need a dismissal path.
- **Unlocks:** A higher-prominence first-visit path that leads directly into the voice setup chat.

### Option C: Remove `applyVoiceDefaultIfEmpty` for new workspaces

- **What it is:** Delete (or flag-gate) `applyVoiceDefaultIfEmpty` so new workspaces hit the real onboarding flow from first open. The `no_voice` greeting fires immediately. After completing setup, `save_voice_config(onboarding_complete: true)` locks in the config.
- **Effort:** Small — remove the auto-synthesis call, add a migration guard for workspaces that only have a synthesized voice (clear `voice_default_derived` so they re-enter setup).
- **Main risk:** Any workspace that opened Aion before and expected the auto-voice to persist will see the onboarding forcing block on their next open. Needs a migration or a "this is a synthesized voice" guard.
- **Unlocks:** The honest, intended first-run experience. No hidden CTA.

## Recommendation

**Option A first, Option B within the same PR.**

Option A is the minimum: 2-file change, no migration risk, ships the designed flow. Option B adds the visible banner which matters because new users won't know to look for the chip in a greeting they're scanning quickly. Together they give a chip in the conversation and a banner above the input — two independent affordances pointing at the same action.

Option C is cleaner long-term but risks disrupting the small set of real users who accepted the auto-voice and have built follow-up rules against it. That migration should happen deliberately, not as a side effect of this feature.

The `draft_follow_up` tool already works. The voice injection in `generate-draft.ts` already works. After Daniel writes his 3 paragraphs and Aion calls `save_voice_config`, the `needs_test_draft` greeting fires on the next session open and chips lead to `draft_follow_up`. The end-to-end flow is already plumbed — it just needs a surface to enter from.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts` around line 300. In `buildGreeting`, add an `aionConfig` parameter (or `voiceDerived: boolean`). In the `'configured'` case, when `voiceDerived === true`, append a chip: `{ label: 'Teach Aion your style', value: "Let me describe how I actually write to clients." }`.
2. In `src/app/api/aion/chat/route.ts` around line 128, pass `aionConfig.voice_default_derived` to `buildGreeting` (already has access to `aionConfig` at that point).
3. Confirm that after clicking the chip, the LLM calls `save_voice_config` with the description after a few turns. Check this by looking at `core.ts:118` — description is optional and merges.
4. After the voice is saved, verify that `voice_default_derived` is cleared. It is — `saveAionVoiceConfig` explicitly strips it (`aion-config-actions.ts:189`).
5. Optionally: add the sidebar banner in `AionSidebar.tsx` for a more prominent affordance. Read `aionConfig` from the existing config hook; render when `voice_default_derived === true` and no banner-dismissed key in localStorage.
6. Test the full path: open `/aion` on a fresh workspace, click the chip, write 3 sentences, confirm `save_voice_config` saved them, confirm the `needs_test_draft` greeting fires on next open, click "Yes, try one", confirm the draft includes your voice.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:50-120` — `AionConfig` type, `getAionConfigForWorkspace`, `saveAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35-45` — `applyVoiceDefaultIfEmpty` (the bypass)
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247-257` — `getOnboardingState` (skips on `voice_default_derived`)
- `src/app/api/aion/chat/route/prompts.ts:284-347` — onboarding forcing blocks + `buildGreeting`
- `src/app/api/aion/chat/tools/core.ts:118-137,318-350` — `save_voice_config` and `draft_follow_up` tools
- `src/app/api/aion/lib/generate-draft.ts:52-75` — `buildFollowUpPrompt` voice injection
- `src/app/api/aion/chat/route.ts:110-128` — where `aionConfig` and `onboardingState` are assembled

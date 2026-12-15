# Aion Phase A: voice setup + first real draft

_Researched: 2026-12-15 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

This question was written against April 2026 assumptions. The codebase as of December 2026 has implemented most of Phase A. Here is what exists:

**`aion_config` column exists.** `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84` reads `workspaces.aion_config` via `getAionConfig()`. The `AionVoiceConfig` type (`description`, `example_message`, `guardrails`) is defined at `:12`. Auto-synthesized default voice exists via `synthesizeDefaultVoice()` in `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:21` — a workspace is never voiceless on first read.

**4-step chat onboarding exists.** `src/app/api/aion/chat/route/prompts.ts:284–292` injects an `=== ONBOARDING ===` block into the system prompt based on `onboardingState` (`no_voice → no_example → no_guardrails → needs_test_draft → configured`). Matching greeting messages are built by `buildGreeting()` at `:301`. The `no_voice` greeting at `:311` offers three chips (Casual and friendly / Professional but warm / Let me describe it).

**`save_voice_config` chat tool exists.** `src/app/api/aion/chat/tools/core.ts:118` — Aion calls this to persist `description`, `example_message`, and `guardrails` to `workspaces.aion_config`. It handles partial updates and can set `onboarding_state: complete` in one call.

**Draft generation is live.** `src/app/api/aion/draft-follow-up/route.ts:1` — authenticated, tier-gated, voice-injected. `src/app/api/aion/lib/generate-draft.ts:52` builds the system prompt with the full `AionVoiceConfig` block when present.

**Learn-from-edit is live.** `src/app/api/aion/learn-from-edit/route.ts:1` — LLM-extracted vocabulary swaps written back to `aion_config.learned` when drafts are edited.

**The "Brain tab" is gone.** It has been replaced by the full `/aion` chat page, rendering `ChatInterface` via `src/app/(dashboard)/aion/AionPageClient.tsx:66`.

## Intended state

The original goal: Daniel opens Aion, writes 3 paragraphs about his communication style, and immediately sees a draft for a real pending deal. The mental model is a **single-shot form or prompt** — dump everything, get a draft back — not a 4-turn back-and-forth.

What exists is a conversational 4-step onboarding that asks one question at a time. It technically accepts everything in one message (the LLM extracts fields), but the greeting design and chip prompts lead Daniel to answer one field per turn.

The gap between current and intended is narrow: it is a UX/prompt-design gap, not an infrastructure gap.

## The gap

- Greeting for `no_voice` state asks only "How would you describe your style?" — does not invite a full dump.
- The `needs_test_draft` greeting asks "want me to draft a test message?" — it waits for user confirmation instead of generating immediately.
- No path from voice save → "here is a live draft for your most urgent deal" in one motion.
- The `save_voice_config` tool already accepts all three fields at once; the LLM just isn't prompted to extract them from a single free-form response.

## Options

### Option A: Prompt change only

- **What it is:** Rewrite the `no_voice` greeting in `prompts.ts:311` to say "Tell me about your style, paste an example message, and any rules — I'll save all three in one go." Update the `needs_test_draft` greeting to auto-pick the top follow-up and generate the draft inline without waiting for confirmation (use `draft_follow_up` in the system prompt directive instead of offering a chip).
- **Effort:** Small — two greeting strings + one system prompt directive, no schema change, no new routes.
- **Main risk:** The LLM may still split the multi-field response across turns if it doesn't correctly identify all three fields from a single input. Needs a test with real input.
- **Unlocks:** The "3 paragraphs → draft" moment with zero new infrastructure.

### Option B: Voice setup form in settings

- **What it is:** Add a `VoiceSetupForm` component to `/settings/aion` with three textareas (style description, example message, guardrails). On submit, calls `saveAionVoiceConfig()` directly. After saving, navigates to `/aion` with a `?intent=test-draft` param that triggers an immediate draft in the chat interface.
- **Effort:** Medium — new component, new URL param handler in `AionPageClient`, synthetic message dispatch (pattern exists at `PinOpenDispatcher:17`).
- **Main risk:** Adds a parallel configuration surface to maintain alongside the chat onboarding. Users may start with the form and then not know the chat can also update voice.
- **Unlocks:** A settings-native path for voice setup that feels form-shaped, not chat-shaped. Good for structured re-tuning.

### Option C: Combined: form launches into chat

- **What it is:** A short "get started" card within the `/aion` chat surface (not in settings) that appears when `onboardingState === 'no_voice'`. It has a single free-text area: "How do you talk to clients?" Submitting it fires a synthetic message, Aion extracts description + example + guardrails via `save_voice_config`, then immediately drafts for the most urgent deal.
- **Effort:** Medium-large — new UI component in the chat surface, synthetic message path, state detection.
- **Main risk:** Largest surface change. The chat interface already handles `no_voice` gracefully; adding a form-card makes the entry point ambiguous.
- **Unlocks:** Best "first run" experience, but most work for marginal gain over Option A.

## Recommendation

**Ship Option A first.** The infrastructure is entirely in place. The only real gap is that the `no_voice` greeting prompts for one field and the `needs_test_draft` greeting waits for user confirmation.

Specifically:
1. Rewrite the `no_voice` greeting at `prompts.ts:311` to invite a free-form dump: "Tell me how you talk to clients — your style, an example message, and anything I should never do. I'll set up your voice in one go."
2. Update the `needs_test_draft` system prompt directive at `prompts.ts:291` to say "Pick the highest-priority pending follow-up, generate a draft, and present it. Do not ask for permission first."
3. Update the `save_voice_config` tool description at `core.ts:120` to add "If the user provides style + example + rules in one message, extract all three and save in a single call."

This is a 20-line change. If the resulting chat UX still feels too slow (Daniel wants a form, not a chat), revisit Option B in a focused settings sprint — the `saveAionVoiceConfig` server action is already written and form-ready.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts` → `buildGreeting()` at line 311. Rewrite the `no_voice` case greeting to invite a full free-form dump.
2. In the same file, find the `needs_test_draft` system prompt directive at line 291. Change it to: "Pick the highest-priority deal with a pending follow-up, call draft_follow_up, and present the draft. Do not ask for permission first."
3. Open `src/app/api/aion/chat/tools/core.ts` → `save_voice_config` at line 120. Add to the description: "If the user provides all three fields in one message, extract and save in a single call."
4. Test by opening `/aion` in a fresh workspace (or resetting voice via `resetAionVoiceConfig`), paste 3 paragraphs of style + example + rules, confirm the draft appears.
5. If the LLM misses fields, add a few-shot extraction note to the `no_voice` onboarding block at `prompts.ts:285`.

## References

- `src/app/api/aion/chat/route/prompts.ts:284–292` — onboarding state injection
- `src/app/api/aion/chat/route/prompts.ts:311–338` — `no_voice` and `needs_test_draft` greetings
- `src/app/api/aion/chat/tools/core.ts:118–144` — `save_voice_config` tool
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation endpoint
- `src/app/api/aion/lib/generate-draft.ts:52` — voice injection into draft prompt
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12` — `AionVoiceConfig` type
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:21` — `synthesizeDefaultVoice`

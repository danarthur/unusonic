# Aion Phase A: Voice Setup to First Draft

_Researched: 2026-11-29 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

**The premise of this question is outdated.** Significant progress has been made since the primer was written. The system is largely built:

- `aion_config` is a live JSONB column on `public.workspaces`. `getAionConfigForWorkspace` and `saveAionVoiceConfig` are fully implemented in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:1`.

- The `AionVoiceConfig` type (`description`, `example_message`, `guardrails`) is defined and stored at `aion-config-actions.ts:12`.

- A 5-state onboarding machine (`no_voice → no_example → no_guardrails → needs_test_draft → configured`) is fully implemented in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`.

- `/api/aion/chat/route.ts:59` is a full production endpoint — authenticated, rate-limited, tier-gated, with multi-step tool calling (`streamText`, `stopWhen: stepCountIs(10)`).

- The `save_voice_config` tool exists in `src/app/api/aion/chat/tools/core.ts:118`. It is included in every tool set and can save `description`, `example_message`, and `guardrails` in a single call.

- The `draft_follow_up` tool exists in `core.ts:318`. It falls back to the top queue item when no `dealId` is passed. It enriches the draft with semantic memory and playbook rules and injects the saved voice config.

- `src/app/api/aion/lib/generate-draft.ts:52` already builds the follow-up system prompt with voice config injected.

- The `buildGreeting` function in `src/app/api/aion/chat/route/prompts.ts:301` already returns a state-specific greeting for `no_voice` with suggestion chips.

- The system prompt includes per-state onboarding blocks at `prompts.ts:284`.

**The `/api/aion/chat` route is not a 16-line stub.** The primer is out of date.

## Intended state

Daniel opens the Brain tab, types a few paragraphs covering his communication style, an example message, and rules. In the same response, Aion saves his voice config and immediately shows a follow-up draft that uses it — without an extra confirmation turn. The draft uses the top deal in the follow-up queue.

## The gap

Three specific gaps block the stated "write → immediately see draft" flow:

- **The onboarding system prompt does not chain.** `prompts.ts:285` says `'Ask about communication style. Save via save_voice_config.'` for `no_voice`. It does not say "after saving, immediately call draft_follow_up in this same turn." The LLM will save and then wait.

- **The `needs_test_draft` onboarding block says "offer" not "do."** `prompts.ts:291` says `'Offer a test draft. Use draft_follow_up.'` — the word "offer" causes the LLM to suggest it and wait for user acknowledgment. That's an extra turn.

- **Empty queue breaks onboarding.** `core.ts:334` returns `{ error: 'No deals in the follow-up queue.' }` when the queue is empty. For a workspace that just onboarded (or one with no pending follow-ups), this would error out during the test-draft step, leaving the user with a confusing message at the worst moment in the flow.

## Options

### Option A: One-turn chain in the system prompt

- **What it is:** Change the `no_voice` and `needs_test_draft` onboarding blocks in `prompts.ts` (two lines). For `no_voice`: after describing what to save, add "If the user provides enough detail to fill all three voice fields in one message, save all three and call draft_follow_up in the same turn — do not wait." For `needs_test_draft`: change "Offer a test draft" to "Call draft_follow_up immediately — do not wait for confirmation." Also add a fallback in `draft_follow_up` (one code path, ~5 lines): when queue is empty, query the most recently updated active deal and use that instead of returning an error.
- **Effort:** Small — 3 files, ~15 lines changed.
- **Main risk:** Prompt instruction changes are soft — the LLM may or may not obey them consistently. If it doesn't chain in one turn reliably, Daniel still sees the draft after two turns, not one.
- **Unlocks:** The stated goal with minimal churn. Everything else in the system stays the same.

### Option B: Dedicated voice setup form in the sidebar

- **What it is:** Add a `VoiceSetupPanel` component that renders when `onboarding_state === 'no_voice'` (or any pre-`configured` state). Three textareas with labels, a submit button that calls `saveAionVoiceConfig` directly, and then immediately calls `/api/aion/draft-follow-up` to show a draft card in the chat. Bypasses the LLM for the setup phase entirely.
- **Effort:** Medium — new component (~120 lines), wired into `AionSidebar` or `ChatInterface`, client calls two server actions in sequence.
- **Main risk:** Adds a parallel path to the conversational flow. The 5-state machine still exists; the form becomes a shortcut that may diverge from what the LLM-guided path produces. Needs design work to fit Stage Engineering.
- **Unlocks:** A deterministic setup experience. The user always sees a draft immediately because it's a direct API call, not LLM guidance. Also easier to test.

### Option C: Client-side auto-trigger after configUpdate

- **What it is:** When the chat client receives a `configUpdates` payload with `voice` fields set (emitted by `save_voice_config` in `structured:` stream chunk), and `onboarding_state` transitions to `needs_test_draft`, auto-dispatch a synthetic `[test-draft]` message. The route already handles `[arg-edit]` and `[open-pin]` synthetic patterns (`synthetic-messages.ts`). Add a `[test-draft]` handler that calls `generateFollowUpDraft` directly and streams back a `draft_preview` block.
- **Effort:** Medium — new synthetic pattern in `synthetic-messages.ts` (~30 lines), client dispatch logic in `ChatInterface` (~20 lines).
- **Main risk:** The client needs to reliably detect the state transition. `configUpdates` is currently sent as part of the structured response; wiring a client-side effect to it is fragile if the streaming pipeline changes.
- **Unlocks:** Fully deterministic one-turn experience from the user's perspective, with clean separation from the LLM path.

## Recommendation

**Option A first.** The gap between the current state and the goal is two prompt instructions and one empty-queue fallback. The system already has multi-step tool calling enabled (`stepCountIs(10)`), so the LLM can call `save_voice_config` and then `draft_follow_up` in the same streamed response — it just needs to be told to do so.

The risk of LLM inconsistency is real but acceptable for now. If testing shows the LLM reliably chains the tools when instructed (and it should — the instruction is clear and the tools have no data dependency on each other), this ships the stated goal in under an hour.

If Option A proves flaky after one round of testing (LLM delays the draft to a second turn more than ~20% of the time), escalate to Option C, not B. Option C gives determinism without the form-design overhead, and the synthetic message pattern is already established in the codebase. Option B is worthwhile only if Daniel wants the voice setup to live outside the chat flow entirely (settings page, onboarding wizard), which is a larger product decision.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts:284`. Change the `no_voice` block: append `'When the user provides style + example + rules in one message, save all three fields with save_voice_config, then call draft_follow_up immediately without waiting for a reply.'`
2. Change the `needs_test_draft` block at `prompts.ts:291`: replace `'Offer a test draft.'` with `'Call draft_follow_up immediately — do not wait for confirmation. After showing the draft, call save_voice_config with onboarding_complete: true.'`
3. Open `src/app/api/aion/chat/tools/core.ts:332`. When `queue.length === 0`, instead of returning an error, query any active deal from `ops.deals` (status not `lost`) ordered by `updated_at desc` limit 1. Return a friendly fallback context rather than an error. This prevents the onboarding draft step from failing for new workspaces.
4. Test manually: open `/aion` on a workspace with `aion_config.voice` cleared (`resetAionVoiceConfig()`). Write one message covering style + example message + rules in three paragraphs. Verify a draft appears in the same response.
5. If the LLM does not chain in one turn consistently, ship Option C: add a `[test-draft]` synthetic message handler that fires client-side when `configUpdates.voice` is set and all three fields are populated.

## References

- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding state blocks
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` tool
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:1` — `AionConfig`, `saveAionVoiceConfig`, `updateAionConfigForWorkspace`
- `src/app/api/aion/lib/generate-draft.ts:52` — `buildFollowUpPrompt` (voice injection)
- `src/app/api/aion/chat/route/synthetic-messages.ts` — existing synthetic message patterns (reference for Option C)

# Aion Phase A: Voice Setup to First Real Draft

_Researched: 2026-12-02 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**How I understood it:** The question was written against a stale primer. The actual codebase is significantly more advanced. I re-scoped this to: given the current state, what does it take to actually hit that "3 paragraphs → first draft" experience?

## Current state

**The primer is out of date.** The Brain tab is not paused, `aion_config` exists, and the route is not a stub.

**What is live:**
- `public.workspaces.aion_config` (JSONB) is read by `getAionConfig()` at `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84` and written by `saveAionVoiceConfig()` at `:178`.
- `/api/aion/chat/route.ts` is a 464-line authenticated route with tool calling, model routing, session management, and streaming.
- `/api/aion/draft-follow-up/route.ts` exists, is auth-gated, and injects `aionConfig.voice` into `generateFollowUpDraft()` at `src/app/api/aion/lib/generate-draft.ts:52`.
- The 5-state onboarding machine (`no_voice → no_example → no_guardrails → needs_test_draft → configured`) is implemented in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`.
- `save_voice_config` and `draft_follow_up` are both registered tools in `src/app/api/aion/chat/tools/core.ts:118` and `:318`.
- The `no_voice` greeting is live: "Hey Daniel. I'm Aion... Let's start with how you talk to clients." at `src/app/api/aion/chat/route/prompts.ts:311`.

**The critical behavior Daniel would hit today:** Any workspace with a name gets `voice_default_derived: true` injected by `applyVoiceDefaultIfEmpty()` at `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`. This causes `getOnboardingState()` to immediately return `configured` — bypassing the entire onboarding flow. Daniel would open `/aion` and see a `configured` greeting, not a voice setup prompt. The entry point to voice setup is "Tune Aion's voice" in the sidebar overflow (`src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:1043`), which calls `resetAionVoiceConfig()`.

## Intended state

Daniel opens the Brain tab, writes 3 paragraphs describing how he communicates, and within that same conversation turn sees a real draft for an active deal that uses his stated voice. No form, no sidebar navigation — the chat surface does the whole job.

The designed flow handles this, but requires 3–4 sequential turns (description → example → guardrails → test draft). The question's mental model is one-shot: write everything at once, get the draft.

## The gap

- **Entry point is hidden.** New workspaces skip the onboarding flow entirely. Voice setup is reachable only from a 3-dot sidebar menu most users won't discover.
- **No one-shot path.** The onboarding system prompt (`src/app/api/aion/chat/route/prompts.ts:284`) says only "Ask about communication style. Save via save_voice_config." It does not instruct Aion to handle a comprehensive multi-paragraph dump, extract all 3 fields at once, and immediately chain to draft generation.
- **`needs_test_draft` chain is fragile.** The `draft_follow_up` tool requires at least one deal in `ops.follow_up_queue` or a `pageContext.entityId`. An empty queue returns `{ error: 'No deals in the follow-up queue.' }` at `src/app/api/aion/chat/tools/core.ts:334`. A workspace with no deals stalls here with no graceful fallback.
- **Primer drift.** `planning-primer.md` describes Phase 2 prerequisites as "not started." This will mislead future queue items.

## Options

### Option A: Enrich the onboarding system prompt (small)

- **What it is:** Update the `=== ONBOARDING ===` block in `prompts.ts:284` to handle one-shot input: "If the user provides a comprehensive description covering style, an example, and rules, extract all three fields in a single `save_voice_config` call, then immediately call `draft_follow_up`." Also update the `no_voice` greeting chips to offer "I'll describe it all at once."
- **Effort:** Small — two changes: `prompts.ts` (5–10 lines) and `prompts.ts:311` greeting chips.
- **Main risk:** LLM extraction accuracy. A dense paragraph may confuse example vs. description. No structural enforcement.
- **Unlocks:** Daniel writes freely → Aion extracts voice → calls `draft_follow_up` in the same turn. The existing drafted flow gets materially better.

### Option B: Surface the entry point earlier in the greeting

- **What it is:** When `voice_default_derived === true`, add a one-time card to the `configured` greeting that says "Your Aion voice is set to a default. Want to teach me how you actually sound?" — with a chip that calls `resetAionVoiceConfig()` server-side then opens a fresh chat in `no_voice` state.
- **Effort:** Medium-small — a new greeting path in `buildGreeting` for `voice_default_derived`, plus a server action that resets and redirects. Requires passing the flag through to the greeting builder.
- **Main risk:** Two-step (reset → new chat) is slightly disjointed. Also requires threading `voice_default_derived` through the route into `buildGreeting`, which currently only receives `onboardingState`.
- **Unlocks:** Every workspace discovers voice setup on first chat without navigating the sidebar.

### Option C: Combined fix — both A and B

- **What it is:** A + B together. Surface the entry point (Option B), then handle one-shot input gracefully once inside (Option A). Also add a note to the primer that the codebase is ahead of it.
- **Effort:** Medium. Roughly half a day across 3 files.
- **Main risk:** Wider diff for a two-change problem. If the entry point fix (B) has a bug, it blocks both.
- **Unlocks:** Full end-to-end path: discovers voice setup → one-shot input → immediate draft.

## Recommendation

**Start with Option A.** It directly addresses Daniel's stated goal (3 paragraphs → draft) and can be validated in one manual test session. Option B improves discoverability but is not the blocker — if Daniel knows to click "Tune Aion's voice," the flow already exists. Option C is the right eventual state but introduces more surface area than the minimum path warrants right now.

The one-shot prompt change also leaves the architecture intact — the 5-state machine, the tools, the route are all fine. It's a constraint on what the LLM is asked to do, not a structural change.

After Option A is validated, file a follow-up queue item for Option B. The entry point problem is real and will affect new users, but it's a discoverability sprint, not a capability gap.

Also update the primer — it's the root cause of why the queue item started from wrong premises.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts` around line 284. Update the `no_voice` and `needs_test_draft` ONBOARDING blocks to handle one-shot input and chain to draft generation in one LLM step.
2. Update the `no_voice` greeting at `prompts.ts:311` — add a fourth chip: "I'll describe it all in one go" (value: a prompt that coaches Daniel to write description + example + rules in 2–3 paragraphs).
3. Test the happy path manually: click "Tune Aion's voice" in the sidebar → one message with style + example + rules → confirm Aion calls `save_voice_config` with all three fields populated → `draft_follow_up` fires in the same turn.
4. Add a graceful fallback in `draft_follow_up` for empty queue — either draft from any active deal (not just queue items) or return a placeholder draft for voice review.
5. Update `planning-primer.md` to reflect current state: `aion_config` exists, chat route is live, Phase 1 is shipped. Remove the "16-line stub" reference.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — voice config read/write
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `synthesizeDefaultVoice`, `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState` 5-state machine
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding system prompt injection
- `src/app/api/aion/chat/route/prompts.ts:311` — `no_voice` greeting + chips
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` tool
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, voice injection into LLM prompt
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:1043` — "Tune Aion's voice" affordance

# Aion Phase A: voice setup + first real draft

_Researched: 2026-12-04 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**Restatement:** The queue item was written in April 2026. Significant ground has been covered since. `aion_config` exists and voice + drafts are both wired. The real question is: what's missing between today's state and Daniel opening the Brain tab, entering prose about his communication style, and seeing a test draft of a real follow-up?

## Current state

**`aion_config` column exists.** `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:94` queries `public.workspaces.aion_config`. The `AionVoiceConfig` type (`aion-config-actions.ts:12`) has three fields: `description`, `example_message`, `guardrails`. `saveAionVoiceConfig` (`aion-config-actions.ts:178`) writes them. `resetAionVoiceConfig` (`aion-config-actions.ts:214`) clears them and strips `voice_default_derived`.

**Voice setup onboarding state machine exists.** `getOnboardingState` at `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` has a 5-state flow: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. The chat route (`src/app/api/aion/chat/route.ts:124`) reads this state and passes it to `buildSystemPrompt` as `Onboarding: ${onboardingState}`.

**BUT the flow is bypassed for all new workspaces.** `applyVoiceDefaultIfEmpty` (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`) synthesizes a voice from the workspace name when no voice is stored, setting `voice_default_derived: true`. `getOnboardingState` at `aion-chat-types.ts:247` returns `'configured'` immediately when `voice_default_derived === true`. Every new workspace skips voice setup entirely.

**Draft-follow-up route is fully implemented.** `/api/aion/draft-follow-up/route.ts` is auth-gated, tier-gated, reads `aion_config.voice` via `getAionConfigForWorkspace`, and calls `generateFollowUpDraft` which injects voice into the system prompt (`src/app/api/aion/lib/generate-draft.ts:63`). The `follow-up-card.tsx` in the Deal page already has a "Generate draft" button that calls this route.

**The Brain tab is a chat interface, not a form.** `src/app/(dashboard)/aion/AionPageClient.tsx` renders `ChatInterface` with no voice setup prompt or form before the first message. There is no dedicated UI for "write 3 paragraphs about how you talk to clients." The only route back to the conversational voice setup is the sidebar overflow "Tune Aion's voice" affordance, which calls `resetAionVoiceConfig`.

## Intended state

The goal: Daniel opens the Brain tab fresh, sees a prompt to describe his communication style, writes in natural prose (the "3 paragraphs" maps to `description` + `example_message` + `guardrails`), and immediately sees an Aion-generated follow-up draft for a real deal. This creates a tight feedback loop — input style, see output quality — before Aion is used on live follow-ups.

The design doc reference (`docs/reference/follow-up-engine-design.md §26`) is not in the clone, but the intent is clear from the state machine and the existing prompt structure.

## The gap

- `voice_default_derived` bypass: new workspaces auto-skip voice setup and go straight to `configured`.
- No form UI: the only voice input path is conversational (Aion asks questions one at a time). There is no "here are three fields, fill them in" affordance.
- No auto-test-draft: after completing voice setup, nothing automatically triggers a sample follow-up draft. The user has to navigate to a deal with an active queue item and click "Generate draft" manually.
- The "3 paragraphs" goal implies prose-first input, but `AionVoiceConfig` stores structured fields. Those map one-to-one to the 3 paragraphs, but there is no prose-to-fields UI.

## Options

### Option A: Surface the existing conversational flow
- **What it is:** Remove the `voice_default_derived` bypass (or gate it behind "first time user has sent a chat message"). Add a first-visit prompt card in the Brain tab (before any messages) with a CTA: "Set up Aion's voice — takes 2 minutes." CTA calls `resetAionVoiceConfig` and starts a new chat session. The existing 5-step onboarding flow in the system prompt handles the rest. After `needs_test_draft`, Aion's system prompt should auto-trigger a draft of the first queue item.
- **Effort:** Small — no new server code. UI-only: one prompt card component in `AionPageClient`, plus ensuring `buildGreeting` handles `needs_test_draft` by calling the draft tool.
- **Main risk:** Conversational onboarding is slower than a form. 5 round-trips to collect 3 fields. Users who don't want to chat may find it tedious.
- **Unlocks:** Working voice setup flow with zero new infrastructure; the auto-test-draft can follow immediately.

### Option B: Add a voice setup form in the Brain tab
- **What it is:** A dedicated form shown on first visit (when `!aion_config.voice || voice_default_derived`). Three labeled textareas: "How you communicate" (`description`), "An example message you've sent" (`example_message`), "Rules — what Aion must never do" (`guardrails`). On submit, calls `saveAionVoiceConfig`. Then immediately fetches a test draft against the first deal in the follow-up queue. All in one screen before the chat opens.
- **Effort:** Medium — new `VoiceSetupForm` component, a server action to fetch the first queue item + call draft-follow-up, and routing logic in `AionPageClient` to show form vs chat.
- **Main risk:** Adds a UI surface that needs to be maintained. The 3-field structure doesn't match "write 3 paragraphs naturally" — users may leave fields half-filled or confused about boundaries.
- **Unlocks:** Clean onboarding that is visually distinct from the chat; the test draft lands in the same screen flow.

### Option C: Accept prose in the description field, skip structured split
- **What it is:** Simplify `AionVoiceConfig` to a single `prose` field (or just use `description` as a large text block). The form is one textarea: "Describe how you talk to clients." No `example_message` or `guardrails` splits — those can be learned conversationally later. `generateFollowUpDraft` injects the whole block as-is under a `Voice:` header. After saving, immediately show a test draft.
- **Effort:** Small — schema change is backward-compatible (keep the other fields, add `prose` or just widen `description`). One textarea form. Update `buildFollowUpPrompt` to prefer prose over structured fields.
- **Main risk:** Less structure means less control. Guardrails ("never invent prices") are important for safety and are easy to miss in a prose blob. The LLM has to infer intent instead of reading a clear `Strict rules:` block.
- **Unlocks:** The fastest path to Daniel writing naturally; works immediately; structured fields can be layered on later.

## Recommendation

**Option A: surface the existing conversational flow, but fix two gaps.**

The infrastructure is there. The 5-step onboarding machine, the voice config writes, and the draft-follow-up route are all implemented. The problem is two specific lines of code and one missing greeting handler:

1. `aion-config-helpers.ts:39` — the `voice_default_derived` synthesis bypass. Gate it on a flag or just remove it; new users should hit the conversational flow.
2. `aion-chat-types.ts:247` — the `voice_default_derived` early-return in `getOnboardingState`. Remove it once the bypass is gone.
3. `buildGreeting` in `prompts.ts` for `needs_test_draft` state — make sure it emits a "here's a test draft for your oldest queued deal" message, calling the draft tool inline. That closes the loop without any additional navigation.

The form approach (Option B) is better UX long-term, but it's the wrong order. Build the conversational path first, ship it, watch how Daniel actually uses it, then decide if a form is worth the surface area. Option C is a shortcut that trades safety guardrails for convenience — wrong tradeoff for a system that generates client-facing messages.

The tradeoff accepted: conversational onboarding is slower. The payoff: zero new infrastructure, the system self-documents its own fields by asking about them, and the guardrails question (turn 3) is non-negotiable for a tool writing client messages.

## Next steps for Daniel

1. **Confirm the `voice_default_derived` bypass is intentional or legacy** — check `aion-config-helpers.ts:35`. If it was always meant to be temporary, remove it and the guard at `aion-chat-types.ts:247`.
2. **Check `buildGreeting` in `src/app/api/aion/chat/route/prompts.ts`** for how it handles `needs_test_draft` — does it already call a draft tool or just describe the state in the system prompt? If the latter, wire it to call `draft-follow-up` with the first queue item.
3. **Add a first-visit UI prompt in `AionPageClient.tsx`** — a simple `StagePanel` with copy like "Let's set up how Aion writes on your behalf" and a "Get started" button that calls `resetAionVoiceConfig` and opens a new chat.
4. **Test end-to-end**: reset voice config, open Brain tab, complete the 5 turns, confirm a draft appears at step 4 (`needs_test_draft`).
5. **Gate the voice setup prompt** on `state.onboarding !== 'configured'` so it doesn't appear for workspaces that have already set voice.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12` — `AionVoiceConfig` type
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:178` — `saveAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:214` — `resetAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` — `applyVoiceDefaultIfEmpty` (the bypass)
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`
- `src/app/api/aion/draft-follow-up/route.ts` — draft generation endpoint
- `src/app/api/aion/lib/generate-draft.ts:63` — voice injection in prompt
- `src/app/(dashboard)/aion/AionPageClient.tsx` — Brain tab entry point
- `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx` — existing draft trigger in Deal page

# Aion Phase A: Voice Setup and First Draft — Gap Analysis

_Researched: 2026-12-10 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**How I understood it:** This question was written against an older snapshot. Both premises are now false. I'm restating the actual problem: given that the foundational plumbing is live, what is preventing the intended first-time experience from working end-to-end?

## Current state

**Brain tab is live.** `AionPageClient.tsx:66-76` renders a `ChatInterface` with `viewState="chat"`. Nothing is paused.

**`aion_config` column exists.** `aion-config-actions.ts:94` reads `workspaces.aion_config` with the full `AionConfig` type including `voice` (description, example_message, guardrails), `learned` (vocabulary, patterns), and `follow_up_playbook`.

**Voice onboarding flow is implemented.** `prompts.ts:284-294` and `prompts.ts:309-348` implement a 4-step chat-driven flow: `no_voice` → `no_example` → `no_guardrails` → `needs_test_draft`. Each step has a specific greeting message and system prompt injection that teaches the model how to respond.

**But Wk 11 §3.8 changed the trigger.** `aion-config-helpers.ts:35-45` shows `applyVoiceDefaultIfEmpty` now synthesizes a default voice from the workspace name on every read, setting `voice_default_derived: true`. This means every new workspace opens Aion in `configured` state and sees a pull-mode greeting — the 4-step onboarding is **never entered automatically** anymore. The only re-entry path is "Tune Aion's voice" in the sidebar settings overflow (`AionSidebar.tsx:998-1011`), which calls `resetAionVoiceConfig()`.

**Draft generation is fully wired.** `draft-follow-up/route.ts:21-73` has auth, tier gating, kill-switch check, and generation. `generate-draft.ts:36-45` calls `generateText` with `buildFollowUpPrompt` that injects `voice.description`, `voice.example_message`, and `voice.guardrails`. The `draft_follow_up` chat tool exists at `core.ts:318` and is exported at `core.ts:649`, so Aion can generate a draft inline in chat.

**Learn-from-edit is wired.** `learn-from-edit/route.ts` extracts vocab swaps from draft diffs and writes them to `aion_config.learned.vocabulary`.

## Intended state

The queue question describes: Daniel opens the Brain tab → writes 3 paragraphs about his client communication style → immediately sees a follow-up draft that uses that voice.

This is a **deliberate voice-tuning session** with an instant reward loop. The existing chat flow supports this, but only after the user knows they need to reset. The intended experience is that it surfaces on first meaningful use — before Aion starts generating drafts with the synthesized default.

## The gap

- Wk 11 §3.8 eliminated auto-entry into the 4-step onboarding. A new owner lands in `configured` state immediately, using a synthesized voice they never reviewed.
- The only way to deliberately do the voice exercise is via "Tune Aion's voice" in the sidebar — a tertiary overflow menu item with no accompanying copy that explains why this matters.
- No explicit moment in the product tells the owner "Aion is drafting follow-ups using a guessed voice — here's how to make it yours."
- The `needs_test_draft` step (which produces the first real draft) is only reachable after completing `no_voice` + `no_example` + `no_guardrails` in sequence.

## Options

### Option A: Surface "teach Aion your voice" on the first draft interaction

When a user clicks "Draft" on the Follow-Up card for the first time AND `voice_default_derived: true`, intercept with a one-screen inline prompt: "Before I draft, tell me how you write. 2–3 sentences is enough." After they submit, generate the draft using that text as the voice description. Skip example_message and guardrails for now — a minimal voice is still better than the synthesized default.

- **What it is:** A one-time intercept on the first draft CTA. Writes `voice.description` from the user's free-form input, clears `voice_default_derived`. Then generates the draft.
- **Effort:** Small — one new component in the Follow-Up card, one server action update, one backend condition check.
- **Main risk:** Users who bypass the Follow-Up card (ask Aion in chat directly) never hit this intercept.
- **Unlocks:** Every subsequent draft uses a real, user-authored voice. `learn-from-edit` accumulates actual signal.

### Option B: Surface the full 4-step voice setup as a first-chat modal

When a workspace has `voice_default_derived: true` AND has never entered the onboarding (check `onboarding_state` is absent), show a full-screen overlay on the first Aion page visit: "Before we start, let me learn your style." Walk through description → example → guardrails → test draft. After the test draft is approved, open normally.

- **What it is:** A one-time first-visit modal that runs the existing 4-step flow in a UI wrapper instead of chat.
- **Effort:** Medium — new modal component, state machine for the 4 steps, server action for each step, skip/defer path.
- **Main risk:** Friction on first visit. If the user dismisses, they're back to the synthesized default with no path forward they can see.
- **Unlocks:** All three voice fields populated from the start. `learn-from-edit` has a richer signal base.

### Option C: Re-enable onboarding entry for `voice_default_derived` workspaces, but make it chat-native

Reverse the Wk 11 §3.8 behavior for the specific scenario where `voice_default_derived: true` AND `onboarding_state` is not set: treat this as `no_voice` in `getOnboardingState`. The existing greeting (`prompts.ts:312-321`) asks "how would you describe your style?" — that is the 3-paragraph invitation Daniel wants. The test draft is already the final step.

- **What it is:** Remove one condition in the onboarding-state resolver so the 4-step flow re-activates for first-visit workspaces. No new components needed.
- **Effort:** Small — one logic change in the onboarding-state helper, one test update.
- **Main risk:** Every workspace currently in `voice_default_derived` state re-enters the onboarding on their next chat. This may feel like a regression for users who already use Aion happily.
- **Unlocks:** The described scenario works as designed. No UI work required.

## Recommendation

Option A. It respects the Wk 11 §3.8 decision (the synthesized default is real and useful for users who start generating drafts without deliberate setup), while creating a natural moment to capture a real voice: the first time the user actually wants a draft. That moment has high intent — the user clicked "Draft" — so a brief one-screen ask adds almost no friction. The ask should be a single textarea: "How do you write to clients? A few sentences. I'll use this every time I draft for you." Two seconds to read, ten seconds to write. Then Aion generates the draft using what they wrote. No multi-step flow, no gatekeeping.

Option C is the fastest fix but affects existing users who may have settled into the synthesized default. Option B is the most thorough but adds real first-visit friction.

The learn-from-edit loop (`learn-from-edit/route.ts`) already refines voice over time — so the first draft does not need to be perfect. It just needs to be visibly shaped by Daniel's own words, not a generic synthesis.

## Next steps for Daniel

1. Find or confirm where the Follow-Up Card's "Draft" button lives (`src/app/(dashboard)/(features)/events/components/aion-deal-card.tsx` or `src/features/`). Check whether a first-draft intercept point already exists.
2. Add a check in the draft CTA handler: if `aion_config.voice_default_derived === true`, show an inline voice-capture textarea before calling `draft-follow-up`.
3. Write a server action (or extend `saveAionVoiceConfig`) to accept a plain text string, convert it to `voice.description`, and clear `voice_default_derived`.
4. After saving voice, call `draft-follow-up` with the new config in-band so the draft appears in the same interaction without page reload.
5. Add a "skip" affordance so Daniel can generate a draft first and tune later (the synthesized default is acceptable).
6. Verify the `learn-from-edit` path fires when Daniel edits the resulting draft — this is the real flywheel.

## References

- `src/app/(dashboard)/aion/AionPageClient.tsx:66` — Brain tab entry point (ChatInterface, live)
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84–100` — `getAionConfig`, reads `workspaces.aion_config`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35–45` — `applyVoiceDefaultIfEmpty` (Wk 11 §3.8 behavior)
- `src/app/api/aion/chat/route/prompts.ts:284–294` — onboarding state injection into system prompt
- `src/app/api/aion/chat/route/prompts.ts:309–348` — per-state greeting messages (no_voice → needs_test_draft)
- `src/app/api/aion/draft-follow-up/route.ts` — standalone draft generation route (auth + tier gated, live)
- `src/app/api/aion/lib/generate-draft.ts:36–45` — draft generation, voice injection
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` chat tool
- `src/app/api/aion/learn-from-edit/route.ts` — vocab-swap learning from draft edits
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:982–1011` — "Tune Aion's voice" overflow (current re-entry path)

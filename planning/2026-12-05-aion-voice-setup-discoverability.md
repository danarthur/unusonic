# Aion Phase A: voice setup and first draft

_Researched: 2026-12-05 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

The queue entry's premise is several months out of date. The infrastructure it describes as missing is fully shipped:

**`aion_config` exists and is in active use.** `getAionConfig` and `saveAionVoiceConfig` in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84–206` read and write `public.workspaces.aion_config`, which holds `voice` (description, example_message, guardrails), `learned`, `follow_up_playbook`, and control flags.

**The 5-state onboarding machine is wired.** `getOnboardingState` in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` maps `no_voice → no_example → no_guardrails → needs_test_draft → configured`. The chat route at `src/app/api/aion/chat/route.ts:124` reads that state on every turn. `buildGreeting` in `src/app/api/aion/chat/route/prompts.ts:301` returns a state-appropriate greeting that walks through each question. `buildSystemPrompt` injects per-state instructions at lines 284–292.

**The write tools are live.** `save_voice_config` and `draft_follow_up` both exist in `src/app/api/aion/chat/tools/core.ts:118` and `:318`. `save_voice_config` calls `updateAionConfigForWorkspace`; `draft_follow_up` calls the `draft-follow-up` route. Voice is injected into draft generation in `src/app/api/aion/lib/generate-draft.ts:63–75`.

**The Brain tab is the Aion page.** `src/app/(dashboard)/aion/AionPageClient.tsx:66` renders `ChatInterface` with `viewState="chat"`. Nothing is paused; the page is live.

**The bypass is the real blocker.** `applyVoiceDefaultIfEmpty` in `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` synthesizes a default voice from the workspace name and sets `voice_default_derived: true` on every config read where no explicit voice is stored. Because `getOnboardingState` returns `'configured'` immediately when `voice_default_derived === true` (`aion-chat-types.ts:248`), the 4-step collection flow never fires for any workspace that hasn't explicitly reset their voice. The entry point today is the AionSidebar overflow menu → "Tune Aion's voice", which calls `resetAionVoiceConfig`.

## Intended state

Daniel opens the Aion tab. If his workspace has only a synthesized default voice (never explicitly tuned), Aion greets him with a prompt to describe how he actually writes — not a generic workspace-snapshot greeting. He writes 3 paragraphs. Aion saves them as `voice.description`, `voice.example_message`, and `voice.guardrails` via `save_voice_config`. It then offers a test draft for his top-priority deal. He sees the draft and confirms it sounds right. That's the end of onboarding.

The whole pipeline exists. The only gap is that the initial greeting bypasses the voice collection for synthesized-default workspaces.

## The gap

- `applyVoiceDefaultIfEmpty` sets `voice_default_derived: true` on every read, so `getOnboardingState` returns `'configured'` before the user has ever typed a word
- The 4-step voice collection (no_voice → no_example → no_guardrails → needs_test_draft) is unreachable from first open — it requires the sidebar overflow "Tune Aion's voice" action
- No surface tells a user with only a default voice that they should tune it; discoverability is zero

## Options

### Option A: Add a nudge chip to the greeting when voice is default-derived

**What it is:** In `buildGreeting` for the `'configured'` case (which is currently a plain workspace-snapshot greeting), detect `voice_default_derived === true` and append a suggestion chip: `{ label: "Tune my voice", value: "Let me describe how I write to clients." }`. The user clicks it, Aion receives the message, and the existing follow-up training block in `buildSystemPrompt` picks it up naturally.

**Effort:** Small. One change to `buildGreeting` signature (pass `voiceDefaultDerived: boolean`), plus a chip appended in the `'configured'` branch.

**Main risk:** The user ignores the chip and the voice stays synthetic forever. No forcing function.

**Unlocks:** The described experience becomes reachable from first open with zero architectural change.

### Option B: Restore the forcing block for default-derived workspaces

**What it is:** Change `getOnboardingState` so that `voice_default_derived === true` returns `'no_voice'` instead of `'configured'`. The 4-step collection fires for every workspace that has never explicitly set their voice. Remove or scope `applyVoiceDefaultIfEmpty` so it only runs for Aion's draft generation (not for state-machine evaluation).

**Effort:** Small-to-medium. Requires separating the "voice for drafting" path (which should always have a fallback) from the "voice for onboarding state" path (which should distinguish derived from real).

**Main risk:** Breaks existing workspaces that have been using the synthesized default and would suddenly enter an onboarding loop. Needs a migration flag or a date gate.

**Unlocks:** A fully guided, mandatory first-time voice setup. Stronger learning signal — every workspace that completes this has a real voice on file.

### Option C: Add a dedicated voice setup surface in settings or the sidebar

**What it is:** Build a "Tell Aion how you write" form in `src/app/(dashboard)/settings/aion/` — a 3-textarea form for description, example, and guardrails, with a preview of the generated draft. Rendered as a `StagePanel`, wired to `saveAionVoiceConfig`.

**Effort:** Medium. New UI component, new route segment, navigation link.

**Main risk:** A settings form is lower-intent than a conversational prompt — users fill it in perfunctorily. The chat-driven approach extracts richer signal.

**Unlocks:** A UI path for teams where the workspace owner doesn't want to do onboarding through chat. Also reachable from mobile.

## Recommendation

**Option A: add the nudge chip.** The described goal — write 3 paragraphs, see a draft — is achievable today through the sidebar overflow. Option A makes it reachable on first open without breaking any existing workspace.

The tradeoff against Option B: a mandatory forcing block would produce better voice data, but it needs a migration gate for existing workspaces, and the chip approach still exercises every part of the pipeline. If the chip gets ignored in practice (Daniel can see this in `aion.*` telemetry after a week), that's the signal to flip to Option B. Start cheap, escalate from data.

Option C is the right answer only if the chat-driven approach proves uncomfortable for non-technical staff — not a problem worth solving speculatively.

One concrete addition worth pairing with Option A: after the user completes the 3-step voice collection via the chip path, add a chip at the `needs_test_draft` stage that immediately calls `draft_follow_up` for the top queue item. This closes the loop from "describe your style" to "here is a draft" in a single session. That tool call path already exists (`draft_follow_up` in `core.ts:318`), so the only new work is the chip in the `needs_test_draft` greeting branch.

## Next steps for Daniel

1. Open `src/app/api/aion/chat/route/prompts.ts:301`. Find `buildGreeting`. Pass a `voiceDefaultDerived: boolean` parameter.
2. In the `'configured'` branch of `buildGreeting`, append a `suggestions` message block when `voiceDefaultDerived === true`:
   ```ts
   { type: 'suggestions', text: 'Your voice is using a default template.', chips: [
     { label: 'Tune my voice', value: "Let me describe how I actually write to clients." }
   ]}
   ```
3. Update the caller in `src/app/api/aion/chat/route.ts:128` to pass `aionConfig.voice_default_derived === true` to `buildGreeting`.
4. In the `'needs_test_draft'` greeting branch, change the `'Yes, try one'` chip to call `draft_follow_up` for the top queue item — the tool handles the lookup when no `dealId` is passed.
5. Smoke-test: open `/aion` on a workspace without an explicit voice → should see the nudge chip. Click it → describe style → Aion saves via `save_voice_config` → arrives at `needs_test_draft` → draft appears.
6. After a week, check `aion.*` telemetry for chip click-through rate. If < 20%, consider Option B (forcing block with migration gate).

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` — `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts:284–295` — onboarding state cues in system prompt
- `src/app/api/aion/chat/route/prompts.ts:301` — `buildGreeting` state machine
- `src/app/api/aion/chat/tools/core.ts:118` — `save_voice_config` tool
- `src/app/api/aion/chat/tools/core.ts:318` — `draft_follow_up` tool
- `src/app/api/aion/lib/generate-draft.ts:52` — `buildFollowUpPrompt` with voice injection

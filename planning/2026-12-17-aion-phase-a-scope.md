# Aion Phase A — voice setup + first draft: status and next step

_Researched: 2026-12-17 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**How I understood it:** The question was written in April 2026 when the Aion system was a stub. By December 2026 the system is fully built. This doc records what shipped, identifies the one real gap that remains, and proposes the next concrete step.

## Current state

Everything described as "not started" in the queue item is live.

**`aion_config` column.** `public.workspaces.aion_config` exists and is fully typed as `AionConfig { voice, learned, follow_up_playbook, onboarding_state, kill_switch, voice_default_derived }`. Read via `getAionConfigForWorkspace` in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:106` (system client), write via `saveAionVoiceConfig` at `:178`.

**Brain tab.** `src/app/(dashboard)/aion/AionPageClient.tsx:66` renders a live `ChatInterface` — full streaming, tool-calling, intent routing, model selection. Not paused.

**5-state onboarding machine.** `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` defines `getOnboardingState`: `no_voice → no_example → no_guardrails → needs_test_draft → configured`. Each state has a greeting (`src/app/api/aion/chat/route/prompts.ts:309`) and a forcing block in the system prompt (`:284`). Aion asks about style, requests a sample message, then rules — saving each step via the `save_voice_config` tool (`src/app/api/aion/chat/tools/core.ts:118`).

**Test draft at `needs_test_draft`.** The greeting offers "draft a test message for my top priority deal" — which routes to the `draft_follow_up` tool (`core.ts:318`). The tool calls `/api/aion/draft-follow-up`, which loads the workspace voice config and injects it into the generation prompt (`src/app/api/aion/lib/generate-draft.ts:52`).

**Voice default bypass.** When `aion_config.voice` is empty, `applyVoiceDefaultIfEmpty` (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35`) synthesizes a default from the workspace name and sets `voice_default_derived: true`. `getOnboardingState` returns `configured` immediately — the 3-step capture never fires. Owners who want to tune can click "Tune Aion's voice" in the sidebar overflow (`src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:979`), which calls `resetAionVoiceConfig` and re-enters the `no_voice` sequence.

**Tone anchoring.** A second, independent signal — `src/app/api/aion/lib/tone-anchoring.ts:60` — builds a preamble from observed outbound messages (last 3 recipient-specific, or last 5 workspace-wide). Used by `draft-follow-up` and the voice-draft flow. Separate from voice config: config is what the user told Aion; tone anchoring is what Aion observed.

**Edit learning.** `/api/aion/learn-from-edit/route.ts:1` extracts vocabulary swaps and tone patterns from draft edits and merges them into `aion_config.learned` after every accepted-with-changes draft.

## Intended state

As originally specified: owner opens Aion, writes how they talk to clients, sees a draft that sounds like them. This is exactly what the 5-state onboarding delivers when it fires.

The gap is not functionality — it is reach. The onboarding only fires for workspaces that never stored a voice. Any workspace that signed up after the voice-default synthesis was added gets a generated default on first read, skips onboarding, and may never know their drafts are running on a template placeholder.

## The gap

- Workspaces with `voice_default_derived: true` land at `configured` and never see the onboarding flow.
- "Tune Aion's voice" is in a sidebar overflow menu — discoverable only by owners who go looking.
- No in-product signal distinguishes "voice I set up" from "voice Aion synthesized for me."
- At `needs_test_draft`, if the workspace has zero active deals the test draft produces nothing useful. No fallback or explanation.

## Options

### Option A: Surface a voice-tune nudge for derived-default workspaces

- **What it is:** When `voice_default_derived === true`, show a dismissable banner or first-turn chip in the Aion chat greeting: "I'm using a default voice — teach me how you actually write." Clicking it calls `resetAionVoiceConfig` and starts the 3-step flow.
- **Effort:** Small. One `configUpdates` check in `ChatInterface` or a chip in the `configured` greeting branch when `voice_default_derived`.
- **Main risk:** Annoying owners who are happy with the synthesized default. Needs a permanent dismissal path.
- **Unlocks:** Every new workspace owner encounters voice onboarding exactly once, in context.

### Option B: Add a dedicated voice-setup form in Aion settings

- **What it is:** A three-field form in `/settings/aion` — style paragraph, example message, guardrails — that calls `saveAionVoiceConfig` directly. Matches the "writes 3 paragraphs" mental model in the queue item.
- **Effort:** Medium. New settings section, Zod validation, server action plumbing already exists.
- **Main risk:** Duplicates the conversational onboarding. Two entry points for the same data become two things to maintain.
- **Unlocks:** A direct "set up voice" affordance that's bookmarkable and shareable with team members.

### Option C: Validate end-to-end before adding any surface

- **What it is:** Run the existing flow for real: use "Tune Aion's voice" in the sidebar to reset, go through all 5 states, approve the test draft, check that the next follow-up draft from the Deal tab sounds noticeably different. File bugs against whatever breaks.
- **Effort:** Small — this is testing, not building.
- **Main risk:** Discovers nothing (the happy path works, edge cases are buried).
- **Unlocks:** Confidence that the shipped code works as designed, and a prioritized bug list if it doesn't.

## Recommendation

**Start with Option C, then Option A.**

The system is built. Before adding more surface area, validate that the existing path actually delivers the described experience. Spend 20 minutes in the app: reset voice via sidebar, go through the 3-step onboarding, approve the test draft, then open a Deal and trigger a follow-up draft. If it sounds right — the voice config is working. If the test draft ignores the voice you just entered, that's the bug to fix first.

Once the path is confirmed clean, ship Option A: a single chip or banner in the `configured` greeting when `voice_default_derived === true`. This is 10–20 lines in the greeting builder and closes the discoverability gap permanently. Option B (the form) adds real complexity for marginal gain — the conversational onboarding already captures the same three fields in a better UX.

## Next steps for Daniel

1. Open `/aion` → sidebar overflow → "Tune Aion's voice" → reset and go through the 3-step onboarding. Confirm all 5 states fire in order.
2. At `needs_test_draft`: pick an active deal, approve the test draft. Verify the draft references your voice description.
3. Open any Deal → trigger a follow-up from the Aion card. Confirm the draft sounds like your configured voice, not the synthesized default.
4. If step 2 or 3 produce a draft that ignores the voice config, grep `buildFollowUpPrompt` in `src/app/api/aion/lib/generate-draft.ts:52` — the voice injection is there; check that `aionConfig.voice` is non-null when the route fires.
5. If the path is clean, add a chip to the `configured` greeting in `src/app/api/aion/chat/route/prompts.ts:349` when `config.voice_default_derived === true`. Link it to a user message that triggers `resetAionVoiceConfig`.
6. Remove `aion_config` from the "doesn't exist" column of any internal docs that still reflect April 2026 state.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionConfig` type, `saveAionVoiceConfig`, `getAionConfigForWorkspace`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `synthesizeDefaultVoice`, `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts` — `OnboardingState`, `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts` — greeting builder, onboarding forcing blocks
- `src/app/api/aion/chat/tools/core.ts` — `save_voice_config`, `draft_follow_up` tool definitions
- `src/app/api/aion/lib/generate-draft.ts` — `generateFollowUpDraft`, `buildFollowUpPrompt`
- `src/app/api/aion/lib/tone-anchoring.ts` — observed outbound tone anchoring (orthogonal to voice config)
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:979` — "Tune Aion's voice" overflow affordance

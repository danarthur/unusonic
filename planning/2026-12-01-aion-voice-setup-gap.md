# Aion Phase A — voice setup and first draft unblock

_Researched: 2026-12-01 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

**How I understood it:** The question was written from the 2026-04-10 state described in the primer. Both premises are now outdated — see Current State below. I've re-scoped to the actual gap today.

---

## Current state

The Phase A pipeline is fully shipped. `aion_config` is a live JSONB column on `public.workspaces`. `AionVoiceConfig` (`description`, `example_message`, `guardrails`) is typed in `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12`. `saveAionVoiceConfig` and `getAionConfigForWorkspace` are live server actions (`:178`, `:106`).

The `/api/aion/chat/route.ts` reads `aion_config`, derives `OnboardingState` via `getOnboardingState` (defined in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`), and passes it to `buildSystemPrompt` and `buildGreeting`. The five onboarding states (`no_voice → no_example → no_guardrails → needs_test_draft → configured`) each produce a distinct system-prompt instruction block (`src/app/api/aion/chat/route/prompts.ts:284`) and a custom greeting (`prompts.ts:309`). The `save_voice_config` and `draft_follow_up` tools are wired to execute during those turns (`src/app/api/aion/chat/tools/core.ts:125`).

`/api/aion/draft-follow-up/route.ts` is live with auth, tier-gating, kill-switch check, and voice injection. `src/app/api/aion/lib/generate-draft.ts` builds the final prompt by inserting `voice.description`, `voice.example_message`, and `voice.guardrails` into the system prompt. The "Brain tab" referenced in the question is now the full Aion chat at `/aion`.

**The actual blocker:** `getOnboardingState` has a Wk 11 §3.8 short-circuit: when `voice_default_derived === true`, it returns `'configured'` immediately — bypassing the 4-step chat onboarding (`aion-chat-types.ts:248`). `applyVoiceDefaultIfEmpty` sets that flag for every workspace that has never saved an explicit voice (`src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:36`). Every new workspace therefore lands at `configured` state and gets the pull-mode greeting — not the voice-setup flow.

Re-entry exists but is buried: the sidebar overflow (SlidersHorizontal icon) exposes "Tune Aion's voice", which calls `resetAionVoiceConfig` (strips `voice`, `voice_default_derived`, `onboarding_state`) and tells the user to start a new chat (`AionSidebar.tsx:998`). That re-enters `no_voice` state and the full 4-step flow. But there is no first-visit prompt pointing to this.

---

## Intended state

Daniel opens the Aion chat for the first time (or after a fresh account), writes 3 paragraphs about how he talks to clients, and within that same session gets an Aion-generated follow-up draft that mirrors his voice. After that session, all draft generation in the follow-up queue and deal cards draws from the saved voice.

---

## The gap

- New workspaces hit `configured` immediately via `voice_default_derived`; the 3-paragraph voice-setup flow never fires
- "Tune Aion's voice" is the only re-entry path; it lives two clicks deep in a sidebar overflow
- No first-visit prompt, banner, or empty-state treatment signals that the default voice is synthetic and can be personalized
- The 4-step chat onboarding IS built and works correctly — it just needs a visible trigger

---

## Options

### Option A: First-visit banner in Aion chat
- **What it is:** When the chat loads and `voice_default_derived === true`, render a soft banner above the chat input: "We've drafted a default voice from your workspace name. Want to teach Aion how you actually write?" + a "Personalize" button that calls `resetAionVoiceConfig` and opens a new session. The existing `no_voice` onboarding flow handles the rest.
- **Effort:** Small — one new component (~50 lines), one hook reading `aion_config` from the existing `getAionConfig` server action, one client `useTransition` calling `resetAionVoiceConfig`.
- **Main risk:** The banner needs to disappear once dismissed (even without personalizing), so it doesn't re-nag on every visit. A `localStorage` or `sessionStorage` dismiss key handles that.
- **Unlocks:** The described first-run journey works without any other changes.

### Option B: Remove the default-derived skip; require voice setup on first chat
- **What it is:** Delete the `voice_default_derived` branch in `getOnboardingState`. Every new workspace starts at `no_voice` and must complete the 4-step onboarding before accessing the operational chat.
- **Effort:** Small — two-line deletion in `aion-chat-types.ts:248` and removal of the synthesized-default injection in `aion-config-helpers.ts:35`.
- **Main risk:** Blocks all operational use (search, deal queries, analytics) until voice is configured. Existing workspaces that relied on the derived default would be forced back into onboarding on next chat open. High regression surface.
- **Unlocks:** Every workspace is guaranteed to have an explicit voice.

### Option C: Dedicated voice setup screen at `/aion/setup`
- **What it is:** A standalone page with three labelled textareas (description, example message, guardrails) that calls `saveAionVoiceConfig` directly. Rendered as a step in the first `/aion` visit when `voice_default_derived === true`. Skips the chat-driven flow entirely.
- **Effort:** Medium — new page, new form component, navigation wiring.
- **Main risk:** Duplicates the chat-driven onboarding. Two paths to maintain. The chat flow has better conversational scaffolding; a bare form loses that.
- **Unlocks:** A direct form-based voice setup path.

---

## Recommendation

Option A. The 4-step chat onboarding is already built and conversationally richer than a form. The only missing piece is a visible entry point. A first-visit banner when `voice_default_derived === true` closes that gap in under an hour of work. It preserves the current UX (new workspaces can start using Aion immediately without being blocked), while making the personalization path obvious.

Option B risks regressing workspaces that set up voice weeks ago via the sidebar overflow and now have `voice_default_derived: false` correctly — but it would force every new workspace through onboarding, which breaks the "try it immediately" intent. Option C creates maintenance debt for a path that the chat flow already handles better.

One tradeoff to accept: the banner requires reading `aion_config` on the client side of the Aion page, which adds one server-action call on load. That's acceptable given the page already hydrates other server state.

---

## Next steps for Daniel

1. Add `aionConfig` as a prop to `AionPageClient` (or fetch inside a Suspense boundary) — read `voice_default_derived` from `getAionConfig()` in the page's server component at `src/app/(dashboard)/aion/page.tsx`.
2. Create `src/app/(dashboard)/aion/components/VoiceSetupPrompt.tsx` — a dismissable banner that renders when `voice_default_derived === true`. Dismiss stores a key in `localStorage` so it doesn't re-appear on page refresh; the banner body is a single call to `resetAionVoiceConfig` + `router.push('/aion')` with a fresh session.
3. Mount `VoiceSetupPrompt` in `AionPageClient.tsx:66` above the `ChatInterface`.
4. Test the loop: open `/aion` as a fresh workspace → banner appears → click "Personalize" → new chat opens at `no_voice` state → write 3 sentences → Aion responds with `no_example` prompt → paste example → `no_guardrails` → accept or add rule → `needs_test_draft` → Aion drafts for top deal.
5. Confirm existing workspaces with `voice_default_derived: false` (already personalized) don't see the banner.

---

## References

- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247` — `getOnboardingState`, the `voice_default_derived` skip
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:35` — `applyVoiceDefaultIfEmpty`, where the skip originates
- `src/app/api/aion/chat/route/prompts.ts:284` — onboarding system prompt injections
- `src/app/api/aion/chat/route/prompts.ts:309` — per-state greeting copy
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:998` — "Tune Aion's voice" affordance (current re-entry)
- `src/app/api/aion/lib/generate-draft.ts` — voice config injection into draft prompt
- `src/app/api/aion/draft-follow-up/route.ts` — full draft endpoint (auth + tier-gate + voice)

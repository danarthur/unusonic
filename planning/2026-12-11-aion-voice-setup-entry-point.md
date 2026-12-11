# Aion Phase A: voice setup entry point

_Researched: 2026-12-11 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Specifically: given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Context: the goal is to have Daniel open the Brain tab, write 3 paragraphs about how he talks to clients, and immediately see an Aion-generated follow-up draft that respects that voice.

## Current state

The question was written against a stale primer (April 2026). Phase A is largely shipped. Here is what actually exists:

**`aion_config` column exists.** `public.workspaces.aion_config` is a live JSONB column. `getAionConfig()` reads it; `saveAionVoiceConfig()`, `resetAionVoiceConfig()`, and `updateAionConfigForWorkspace()` write it. `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:84–120`.

**Full chat route is live.** `/api/aion/chat/route.ts` is a production route — authenticated, tier-gated, streaming, tool-calling over Vercel AI SDK. Not a stub. `src/app/api/aion/chat/route.ts:59–464`.

**5-state onboarding machine exists.** `no_voice → no_example → no_guardrails → needs_test_draft → configured`. Defined in `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:224–257`. When `onboardingState` is `no_voice`, the system prompt appends an `=== ONBOARDING ===` block directing Aion to ask about communication style and save via `save_voice_config`. `src/app/api/aion/chat/route/prompts.ts:284–292`.

**`save_voice_config` and `draft_follow_up` tools exist.** Both are in `src/app/api/aion/chat/tools/core.ts:118` and `:318`. Aion can collect voice during conversation, save it to `aion_config`, and generate a draft that injects the stored `description`, `example_message`, and `guardrails` into the follow-up prompt.

**Voice synthesis bypass is active for new workspaces.** `synthesizeDefaultVoice()` auto-derives a generic voice from the workspace name and `applyVoiceDefaultIfEmpty()` sets `voice_default_derived: true`. Because `getOnboardingState()` returns `'configured'` immediately when that flag is set, new workspaces skip the 4-step chat onboarding entirely. `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts:20–45`.

**Re-entry point exists but is buried.** "Tune Aion's voice" lives in the sidebar header overflow menu (3-dot area), which calls `resetAionVoiceConfig()`. This drops the stored voice and `voice_default_derived` flag; the next chat turn enters `no_voice` and the forcing block fires. `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:973–1044`.

**`isNewWorkspace` prop exists but is never used.** `AionLandingStarters` accepts the prop and renders different CTAs for new workspaces, but `ChatInterface.tsx:402` calls it with no props. `src/app/(dashboard)/(features)/aion/components/AionLandingStarters.tsx:61–70`.

## Intended state

Daniel opens the Aion tab on a fresh workspace, sees a prominent invitation to teach Aion his voice, writes three paragraphs about how he talks to clients, and immediately receives a draft that sounds like him. The 4-step conversational sequence (`no_voice → needs_test_draft`) already drives this correctly once it fires. The only friction is reaching it.

## The gap

- New workspaces auto-synthesize a default voice and skip the onboarding sequence entirely.
- The `isNewWorkspace` starter variant exists in `AionLandingStarters.tsx` but `ChatInterface.tsx` never passes the flag.
- The existing `NEW_WORKSPACE_STARTERS` don't include a "set up your voice" CTA.
- "Tune Aion's voice" (the re-entry path) is hidden in a sidebar overflow.
- Result: Daniel opens the tab, gets generic starters, and would only discover voice setup by accident.

## Options

### Option A: Wire the existing `isNewWorkspace` path + add a voice-setup starter

- **What it is:** Pass `isNewWorkspace` from `ChatInterface` when `aionConfig.voice_default_derived === true`. Add a "Set up how I write to clients" CTA to `NEW_WORKSPACE_STARTERS`. Clicking it calls `resetAionVoiceConfig()` then sends a triggering chat message; the system prompt's `no_voice` block fires, Aion guides through the 3-paragraph sequence, then calls `draft_follow_up`.
- **Effort:** Small — two files touched (`ChatInterface.tsx` and `AionLandingStarters.tsx`), one server action call added to the click handler.
- **Main risk:** `resetAionVoiceConfig` wipes the synthesized default; if the user clicks by accident and exits, they lose no real data (the default was synthesized) but the next cold open will show the onboarding forcing block rather than the normal chat.
- **Unlocks:** The stated goal — write 3 paragraphs, see a draft — via the already-built onboarding sequence.

### Option B: Add a voice config form to `/settings/aion`

- **What it is:** Three textareas (`description`, `example_message`, `guardrails`) wired to `saveAionVoiceConfig()`. A "Generate test draft" button that calls `/api/aion/draft-follow-up` with a placeholder deal context. Place it in the existing `AionSettingsView`.
- **Effort:** Medium — new settings section, placeholder deal context required for the test draft (or omit the draft and just save).
- **Main risk:** No real deal context means the test draft is abstract; the demo value is weaker. Settings are also lower-discovery than the chat landing page.
- **Unlocks:** A permanent, editable voice config form. Good for future refinement but doesn't address the first-run discovery gap.

### Option C: Remove auto-synthesis for new workspaces

- **What it is:** Delete the `voice_default_derived` bypass so all new workspaces start at `no_voice`. The 4-step forcing block fires on first chat open automatically — no extra UI needed.
- **Effort:** Small — one-line change to `applyVoiceDefaultIfEmpty`, but affects all new users.
- **Main risk:** Every new workspace is now in forced onboarding mode until they complete voice setup. Existing workspaces with `voice_default_derived: true` are unaffected (they already bypassed). The onboarding sequence works, but forcing it on first open may feel abrupt if someone just wants to try a quick search.
- **Unlocks:** Voice setup becomes the default new-workspace experience with no surface changes needed.

## Recommendation

Go with **Option A**. The building blocks are already correct — the gap is purely a missing wire between `ChatInterface` and `AionLandingStarters`. Two file changes. The key detail is the click handler: it needs to call `resetAionVoiceConfig()` before sending the trigger message, so the chat route sees `no_voice` rather than the synthesized `configured` state. This is safe because there is no real user-authored voice to lose.

Option C is tempting for its simplicity but removes the graceful new-user path where someone can skip setup and just start chatting. Option A preserves that choice while adding a clear first-run invitation. Option B is the right long-term companion (an editable form is good UX) but it doesn't solve discovery.

The tradeoff being accepted: voice setup still isn't the default forced experience. If analytics later show that too many workspaces never set up voice, revisit Option C.

## Next steps for Daniel

1. Open `src/app/(dashboard)/(features)/aion/components/AionLandingStarters.tsx`. Add `{ label: "Set up how I write to clients", value: "__voice_setup__" }` to `NEW_WORKSPACE_STARTERS`.
2. Open `src/app/(dashboard)/(features)/aion/components/ChatInterface.tsx`. Find the `<AionLandingStarters onStart={handleChipTap} />` call at line 402. Pass `isNewWorkspace={aionConfig?.voice_default_derived === true}` — this requires `aionConfig` to be in scope (may need a prop or context read).
3. In the `handleChipTap` or `onStart` handler in `ChatInterface`, intercept `"__voice_setup__"`: call `resetAionVoiceConfig()`, then fire the standard chat send with text `"Let's set up how I write to clients."`.
4. Verify: in a workspace with `voice_default_derived: true`, the landing page shows the voice-setup starter. Click it, write 3 paragraphs when prompted, confirm you see `save_voice_config` calls and a final `draft_follow_up` card.
5. (Optional follow-on) Add voice config textareas to `/settings/aion` using `saveAionVoiceConfig()` for owners who want to edit their voice outside of chat.

## References

- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts` — `AionConfig`, `AionVoiceConfig`, `saveAionVoiceConfig`, `resetAionVoiceConfig`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-helpers.ts` — `synthesizeDefaultVoice`, `applyVoiceDefaultIfEmpty`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:224–257` — `OnboardingState`, `getOnboardingState`
- `src/app/api/aion/chat/route/prompts.ts:284–292` — onboarding forcing block
- `src/app/api/aion/chat/tools/core.ts:118` and `:318` — `save_voice_config`, `draft_follow_up`
- `src/app/(dashboard)/(features)/aion/components/AionLandingStarters.tsx` — `NEW_WORKSPACE_STARTERS`, `isNewWorkspace` prop
- `src/app/(dashboard)/(features)/aion/components/ChatInterface.tsx:402` — where `AionLandingStarters` is rendered
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:973–1044` — existing "Tune Aion's voice" re-entry

# Aion voice setup and first draft: what is actually left

_Researched: 2026-12-26 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

(I could not read the design doc; it is gitignored. The findings below come from the code only.)

## Current state

Both premises in the question are stale. The primer's "current notable state" dates from 2026-04-10 and the code has moved a long way.

- `workspaces.aion_config` exists: baseline migration `supabase/migrations/20260101000000_baseline_schema.sql:15058` and typed at `src/types/supabase.ts:7895`.
- No Brain tab or "Brain Mode is paused" string remains in `src`. `ChatInterface` is mounted at `src/app/(dashboard)/aion/AionPageClient.tsx:73`, `src/app/(dashboard)/chat/page.tsx:6` and `src/app/(dashboard)/lobby/LobbyClient.tsx:79`.
- `/api/aion/draft-follow-up` is a real route: auth, tier gate (`canExecuteAionAction(..., 'active')`), kill switch, voice injection (`src/app/api/aion/draft-follow-up/route.ts:29-66`). Shared generator at `src/app/api/aion/lib/generate-draft.ts:25`, which injects voice description, example and guardrails into the prompt.
- Voice config type is `{description, example_message, guardrails}` (`aion-config-actions.ts:12-16`). It maps onto "three paragraphs" directly. Save path: `saveAionVoiceConfig` (`aion-config-actions.ts:178`).
- Voice is only set through chat. The chat prompt walks `no_voice` -> `no_example` -> `no_guardrails` -> `needs_test_draft` and calls the `save_voice_config` tool (`src/app/api/aion/chat/route/prompts.ts:284-291`, `src/app/api/aion/chat/tools/core.ts:118`; state machine at `aion/lib/aion-chat-types.ts:247-257`).
- Onboarding is skipped by default. When no voice is stored, `applyVoiceDefaultIfEmpty` synthesizes a generic voice from the workspace name and sets `voice_default_derived` (`aion-config-helpers.ts:34-45`), and `getOnboardingState` then returns `configured` (`aion-chat-types.ts:248`). Drafts therefore use the generic default until someone triggers a reset.
- The only tune entry point is "Tune Aion's voice" in the sidebar. It wipes the voice, then asks you to "start a new chat" (`AionSidebar.tsx:1002-1008`). `/settings/aion` has consent, cadence and backfill sections and no voice editor (`settings/aion/AionSettingsView.tsx`).
- The draft button lives in the Deal Lens follow-up card and posts to the route (`events/components/follow-up-card.tsx:348`). The route needs the `active` (Growth) tier.
- Edit learning exists. `/api/aion/learn-from-edit` extracts vocabulary swaps (`learn-from-edit/route.ts:1-12`). It is called only from `ChatInterface.tsx:283`. `follow-up-card.tsx` computes edit distance (`:378`) but I found no call to learn-from-edit there.

## Intended state

Per the question: one place to write a few paragraphs about how you talk to clients, save, and see a draft on a real deal in that voice, without a multi-turn chat interview. The adjacent pattern is the Sidebar "Tune voice" flow plus the existing draft route; the new surface should reuse both and add no new tables or routes.

## The gap

- No direct-entry voice form. Setup requires a chat interview, and the default-derived voice means a fresh workspace never enters it.
- No "preview a draft with this voice" step next to the form. A test draft exists only as the last chat onboarding step.
- Free-form text does not map to the three fields. A one-shot extraction step is missing.
- Drafts made from the deal card do not feed learn-from-edit.
- Unconfirmed: Daniel's workspace tier must be Growth or above, or the draft route returns 403.

## Options

### Option A: Voice form on /settings/aion with live preview
- **What it is:** Add a "Voice" section to `AionSettingsView` with three textareas (description, example, guardrails) wired to `saveAionVoiceConfig`, plus a "Preview draft" button that calls `/api/aion/draft-follow-up` against a chosen active deal.
- **Effort:** small (about a day; one client component, one deal picker).
- **Main risk:** Three labeled fields feel like a form, not "write what's in your head".
- **Unlocks:** Fastest end-to-end test of voice quality; a stable surface for later voice edits.

### Option B: One free-text box, LLM splits it into the three fields
- **What it is:** Same settings section, but one large textarea. A small server action uses the fast model with a Zod schema to split the text into `{description, example_message, guardrails}`, shows the result for confirmation, then saves and previews.
- **Effort:** medium (adds one extraction action and a confirm step).
- **Main risk:** Extraction can mangle an example message; it must stay editable before saving.
- **Unlocks:** Matches Daniel's "write 3 paragraphs" flow and works for non-technical owners at onboarding.

### Option C: Fix the chat path only
- **What it is:** Make "Tune Aion's voice" start the onboarding chat in place, with no new surface.
- **Effort:** small.
- **Main risk:** Keeps the slowest, least deterministic path as the only one.
- **Unlocks:** Little beyond today.

## Recommendation

Option B, built in two steps with Option A as step one. Ship the three-field form and preview first, since that closes the loop on real drafts quickly. Then layer the free-text splitter on top as a "paste and fill" button that populates the same three fields. Everything downstream already exists: save action, route, prompt injection, kill switch and tier gate. I'm accepting a settings-page surface instead of the Brain tab, which no longer exists as described; the sidebar link can deep-link to it. Skip option C. I would also wire `learn-from-edit` into `follow-up-card.tsx` in the same pass, because it is the surface where edits actually happen. Do not build new tables or routes.

## Next steps for Daniel

1. Confirm the premise: check that `aion_config` exists in the live DB and that your workspace tier allows `active` Aion mode (`src/shared/lib/tier-config.ts`).
2. Try today's path: open a deal with a follow-up card and press draft, to hear the synthesized default voice.
3. Add a `VoiceSection` component under `src/app/(dashboard)/settings/aion/` and render it in `AionSettingsView.tsx`.
4. Wire it to `saveAionVoiceConfig` and add a "Preview draft" button that calls `/api/aion/draft-follow-up`.
5. Add a `splitVoiceFromText` server action (fast model, Zod-validated output) behind a "Paste and fill" button.
6. Call `/api/aion/learn-from-edit` from `follow-up-card.tsx` near the edit-distance logic at line 378.

## References

- `src/app/api/aion/draft-follow-up/route.ts`, `src/app/api/aion/lib/generate-draft.ts`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:247`
- `src/app/api/aion/chat/route/prompts.ts:284`, `src/app/api/aion/chat/tools/core.ts:118`
- `src/app/(dashboard)/settings/aion/AionSettingsView.tsx`
- `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx`
- `src/app/api/aion/learn-from-edit/route.ts`
- `planning-primer.md` (state section is out of date and should be refreshed)

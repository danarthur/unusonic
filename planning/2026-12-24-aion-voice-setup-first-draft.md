# Aion voice setup and first draft: what is actually left

_Researched: 2026-12-24 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is currently paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup + first real draft? Goal: Daniel opens the Brain tab, writes 3 paragraphs about how he talks to clients, and immediately sees an Aion-generated follow-up draft that respects that voice.

I could not read the design doc (gitignored). Note the premise is stale: the primer is dated 2026-04-10 and most of Phase A has since shipped. This doc re-scopes to what is actually missing.

## Current state

- `aion_config` exists: `jsonb NOT NULL DEFAULT '{}'` on `public.workspaces` (`supabase/migrations/20260101000000_baseline_schema.sql:15058`).
- Typed config with `voice {description, example_message, guardrails}`, `learned`, `follow_up_playbook`, `kill_switch`: `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12-82`. Actions `saveAionVoiceConfig`, `resetAionVoiceConfig`, `updateAionConfigForWorkspace`, `toggleAionKillSwitch` exist (same file, ~178-292).
- `/api/aion/draft-follow-up` is real: auth, tier gate, kill switch, loads voice, generates, records usage (`src/app/api/aion/draft-follow-up/route.ts:22-72`). Voice is injected into the prompt in `src/app/api/aion/lib/generate-draft.ts:55-63`.
- The Follow-Up Card calls it (`src/app/(dashboard)/(features)/events/components/follow-up-card.tsx:348`), and edits feed `/api/aion/learn-from-edit` (`src/app/api/aion/learn-from-edit/route.ts`), which writes vocabulary swaps back into `aion_config.learned`.
- Voice setup is chat-driven: the `save_voice_config` tool (`src/app/api/aion/chat/tools/core.ts:118-142`) plus a 5-state onboarding machine (`aion-chat-types.ts:225-257`). A "Tune Aion's voice" reset lives in the sidebar menu (`AionSidebar.tsx:1043`).
- The Brain tab is not the surface anymore. Aion lives at `src/app/(dashboard)/aion/page.tsx` and a sidebar; `ChatInterface.tsx` and `AionInput.tsx` are wired. I found no "Brain Mode is paused" string in `src`.
- Important side effect: when no voice is stored, `applyVoiceDefaultIfEmpty` synthesizes a generic voice from the workspace name and sets `voice_default_derived` (`aion-config-helpers.ts:19-42`). `getOnboardingState` then returns `configured` (`aion-chat-types.ts:248`), so the chat route never forces voice onboarding for a new workspace.
- `src/app/(dashboard)/settings/aion/page.tsx` renders consent and feature state only; it has no voice editor.

## Intended state

Owner writes free-form paragraphs about how they talk to clients, once, in a place meant for it. The next draft visibly reflects them, and the owner can confirm that without hunting. Edits then refine the voice over time (the learn-from-edit loop already does this). Per the primer, the surface should use `stage-panel` and the Stage voice (sentence case, no exclamation marks).

## The gap

- No direct voice editor. Voice can only be set by being interviewed in chat, one field at a time, and the interview is skipped by default because of the synthesized voice.
- Free-form input is not mapped onto the three structured fields (description / example / guardrails). A 3-paragraph dump has nowhere to land except via the chat tool and the model's own parsing.
- No "preview a draft in this voice" step outside a real deal. The Follow-Up Card needs a deal with a queue item.
- No visible indicator that a draft used the default voice rather than a configured one.

## Options

### Option A: Voice editor in Settings with live preview
- **What it is:** Add a "Voice" panel to `settings/aion` with three fields (or one paste box that a single `generateObject` call splits into the three), a Save via `saveAionVoiceConfig`, and a "Preview" button that runs `generateFollowUpDraft` against a canned sample deal context.
- **Effort:** small to medium (one component, one preview route reusing `generate-draft.ts`).
- **Main risk:** A canned sample deal may not exercise the voice the way a real deal does.
- **Unlocks:** Deterministic, testable voice setup that is independent of chat; the "default voice" banner can link straight to it.

### Option B: Fix the chat onboarding path only
- **What it is:** Stop synthesizing a default for fresh workspaces (or make `voice_default_derived` trigger a one-time nudge), and let the existing chat flow collect voice and show a test draft.
- **Effort:** small.
- **Main risk:** Chat interviews are slow, and "write 3 paragraphs" is awkward in a 4-step turn-by-turn flow. It also reverses the Wk 11 §3.8 decision to skip forcing onboarding.
- **Unlocks:** Nothing new; polishes what exists.

### Option C: Preview-on-real-deal only
- **What it is:** Keep chat setup. Add a "Draft in your voice" action to the Follow-Up Card that shows which voice (default or configured) was used and links to the setup.
- **Effort:** small.
- **Main risk:** Setup is still hidden behind chat; the owner can't iterate on voice without a live deal.
- **Unlocks:** Honest labeling of default vs configured voice.

## Recommendation

Option A, with Option C's "voice used" label as a small add-on. The infrastructure is done (column, actions, draft route, learning loop); the only missing piece is a direct, one-sitting way to enter voice and see its effect. A single paste box split by one model call matches Daniel's "3 paragraphs" mental model better than a three-field form, but keep the three fields visible and editable after the split so the stored shape does not change. Preview should use the same `generateFollowUpDraft` function the real route uses so there is no drift. I am accepting a canned sample context as an imperfect preview; the Follow-Up Card remains the real test. Do not revert the synthesized default; it prevents a dead-end for new workspaces.

## Next steps for Daniel

1. Update `planning-primer.md`: remove "Brain tab paused", "`aion_config` doesn't exist" and "`/api/aion/route.ts` stub" (stale), so future runs start from fact.
2. Confirm in the app that `/aion` is the surface you meant by "Brain tab" and that the sidebar "Tune Aion's voice" flow behaves as described above.
3. Add `src/app/(dashboard)/settings/aion/VoiceEditor.tsx` using `saveAionVoiceConfig` and `getAionConfig`; mount it in `AionSettingsView`.
4. Add `/api/aion/voice-preview/route.ts` that calls `generateFollowUpDraft` with a fixed sample `AionDealContext` and the unsaved voice.
5. Add a "using default voice" hint in `follow-up-card.tsx` keyed off `voice_default_derived`.
6. Check `docs/reference/follow-up-engine-design.md` section 26 for anything still unbuilt in Phase A that I could not see.

## References

- `aion-config-actions.ts`, `aion-config-helpers.ts`, `aion-chat-types.ts`
- `src/app/api/aion/draft-follow-up/route.ts`, `lib/generate-draft.ts`, `learn-from-edit/route.ts`
- `src/app/api/aion/chat/tools/core.ts`
- `follow-up-card.tsx`, `AionSidebar.tsx`, `settings/aion/page.tsx`

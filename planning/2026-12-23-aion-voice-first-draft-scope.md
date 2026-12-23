# Aion Phase A: what is actually left to unblock voice setup and a first real draft

_Researched: 2026-12-23 · Unusonic Research Agent_

## The question

Scope Phase A of the Aion agent architecture (section 26 of `docs/reference/follow-up-engine-design.md`). Given the Brain tab is paused and `public.workspaces.aion_config` doesn't exist, what's the minimum path to unblock voice setup plus a first real draft? Goal: Daniel writes 3 paragraphs about how he talks to clients and immediately sees an Aion-generated follow-up draft that respects that voice.

Note: I could not read `docs/` (gitignored). The premises in this question are stale; the primer is dated 2026-04-10 and the code has moved on. This doc answers the question as "what is the real remaining gap".

## Current state

Most of Phase A has shipped.

- `aion_config jsonb NOT NULL DEFAULT '{}'` exists on workspaces (`supabase/migrations/20260101000000_baseline_schema.sql:15058`; originally `pre-baseline/20260407140000_aion_voice_foundation.sql:7`).
- Typed config with `voice {description, example_message, guardrails}`, `learned`, `kill_switch` and playbook: `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts:12-73`. Save/reset: `saveAionVoiceConfig` (`:178`), `resetAionVoiceConfig` (`:214`).
- When no voice is stored, a default is synthesized from the workspace name (`aion-config-helpers.ts:~15-30`), and `getOnboardingState` treats that as `configured` (`aion-chat-types.ts:249`). So the explicit 4-step flow (`no_voice` to `needs_test_draft`, `aion-chat-types.ts:226-256`) never forces itself on a new user. It is reachable only via "Tune Aion's voice" in the sidebar menu (`AionSidebar.tsx:998-1044`), which resets voice and expects the next chat to run the flow.
- `/api/aion/route.ts` no longer exists. Replaced by `/api/aion/chat` (464 lines), `/api/aion/draft-follow-up` (auth + tier gate + kill switch + voice injection, `route.ts:22-62`), and `lib/generate-draft.ts`, which injects voice, example and guardrails into the prompt (`generate-draft.ts:62-72`).
- Follow-Up Card calls the draft route (`events/components/follow-up-card.tsx:348`).
- `ChatInterface`, `AionInput`, `AionVoice` are wired (`LobbyClient.tsx:12`, `AionPageClient.tsx:5`, `chat/page.tsx:1`). No "Brain Mode is paused" string remains in `src`.
- Edit learning exists: `/api/aion/learn-from-edit` writes vocabulary swaps into `aion_config.learned`.

Real defects found while tracing the loop:

1. `learn-from-edit` requires `body.workspaceId` (`learn-from-edit/route.ts:49-52`) but `ChatInterface` never sends it (`ChatInterface.tsx:283-295`). Every call returns 400 and is swallowed. The learning loop is dead from chat.
2. The Follow-Up Card, where drafts are actually generated, never calls `learn-from-edit` (only `ChatInterface` does, per grep).
3. `draft-follow-up` and `learn-from-edit` take `workspaceId` from the request body and then use the service-role client (`aion-config-actions.ts:~104`). I saw no workspace-membership check for the authenticated user. This looks like a cross-tenant read/write risk. Verify before relying on it.

## Intended state

Per the question: the owner states how they write once, in free text, and the first draft visibly reflects it, with edits refining it over time. The current model asks for three structured fields (description, example, guardrails) via a chat-driven flow, plus a synthesized default. The missing piece is not infrastructure; it is a direct, low-friction entry point and a visible "draft with this voice" proof moment.

## The gap

- No direct voice setup form. The only path is reset-then-chat-flow, which is indirect and undiscoverable.
- No immediate preview: nothing takes the saved voice and renders a sample draft on a real deal right there.
- Learning loop broken (missing `workspaceId`) and not wired to the Follow-Up Card.
- Missing membership checks on two body-supplied `workspaceId` routes.
- Primer and queue seed are outdated, which wastes planning effort.

## Options

### Option A: Voice settings panel with live test draft
- **What it is:** One panel (sidebar menu or settings) with the three voice fields, a "Save and preview" button that calls `saveAionVoiceConfig` then `draft-follow-up` against the most recent open deal.
- **Effort:** small to medium
- **Main risk:** Needs a sensible deal to preview against; empty workspaces need a canned sample context.
- **Unlocks:** Daniel's exact scenario in one screen; a place to show `learned` swaps later.

### Option B: Fix the chat-driven flow only
- **What it is:** Keep "Tune Aion's voice" reset, make the flow discoverable, add the test-draft step prompt.
- **Effort:** small
- **Main risk:** Chat-as-form stays slow; three paragraphs typed into a conversation is awkward.
- **Unlocks:** Little beyond today.

### Option C: Free-text voice with LLM extraction
- **What it is:** One large textarea; Aion extracts description, example and guardrails into the existing schema, then shows the draft.
- **Effort:** medium
- **Main risk:** Extraction errors silently shape every draft; needs a review step.
- **Unlocks:** The best onboarding UX; fits "write 3 paragraphs".

## Recommendation

Do the security and learning-loop fixes first, then Option A, with Option C as a follow-up. The fixes are tiny and the membership gap is the only item here that is a real risk, so it should not wait. Option A reuses everything that exists (`saveAionVoiceConfig`, `draft-follow-up`, `generate-draft.ts`) and delivers the exact "write, then see a draft" moment without new schema. Option C is a nicer front-end for the same backend, so build it once A proves the loop. I am accepting a three-field form instead of true free text for now, and a canned preview context for empty workspaces.

## Next steps for Daniel

1. Confirm the membership gap: open `src/app/api/aion/draft-follow-up/route.ts` and `learn-from-edit/route.ts` and check whether `workspaceId` is validated against the user's workspaces (compare how `chat/route.ts` resolves it).
2. Add that check (use `getActiveWorkspaceId` or a `get_my_workspace_ids` lookup) to both routes.
3. Add `workspaceId` to the body in `ChatInterface.tsx:283`, and add a `learn-from-edit` call to `follow-up-card.tsx` after a send or copy with an edited draft.
4. Build a voice panel component under `src/app/(dashboard)/(features)/aion/components/` that calls `saveAionVoiceConfig`, then fetches a draft for the latest deal.
5. Update `planning-primer.md` "Current notable state" so future runs do not plan against removed stubs.
6. Replace the queue seed with the next real question (candidates: Option C extraction, or the legacy renames listed in the primer).

## References

- `planning-primer.md`, `planning-queue.md`
- `src/app/(dashboard)/(features)/aion/actions/aion-config-actions.ts`, `aion-config-helpers.ts`
- `src/app/(dashboard)/(features)/aion/lib/aion-chat-types.ts:226-256`
- `src/app/(dashboard)/(features)/aion/components/AionSidebar.tsx:973-1044`, `ChatInterface.tsx:281-295`
- `src/app/api/aion/draft-follow-up/route.ts`, `learn-from-edit/route.ts`, `lib/generate-draft.ts`
- `src/app/(dashboard)/(features)/events/components/follow-up-card.tsx:348`

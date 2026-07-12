# AgentFlow Gap Analysis: Agent Identity & Delegated Authorization

**Type:** Read-only architectural gap analysis. No feature code was written.
**Date:** 2026-07-12
**Scope graded:** the four target capabilities (agent-as-principal, derived/attenuated credentials, delegation chain, decision-level audit) against the current codebase.
**Method:** end-to-end trace of the auth path, the RBAC/RLS layer, the AI-proxy path, the data model, and the logging surface. Every claim cites a file (and line where useful). Inferences are marked **(inferred)**.

---

## 0. TL;DR for the impatient

- The strategic prerequisite you assumed exists — a clean authorization chokepoint (an "RLS engine" that takes a principal and returns a decision) — **does not exist in application code.** The `src/middleware/rls/`, `withRLS`, `getRLSQuery`, `useRLS`, and `RLSGuard` symbols described at length in `CLAUDE.md` and `docs/development/RLS_IMPLEMENTATION_GUIDE.md` **are not implemented.** `grep` for them returns only the docs. Real authorization is split across three unrelated places: (1) Postgres RLS policies (`supabase/migrations/*`), (2) a hand-rolled app-layer tenant wrapper (`src/lib/db/tenant-db.ts`), and (3) ad-hoc `isUserAdmin` / `if (userId !== ...)` checks in routes and actions.
- All four target capabilities grade **absent**. Three are **greenfield**; the fourth (decision audit) has a dead table already in the schema, so it is greenfield-with-a-head-start.
- The identity model has exactly **two** principal kinds: a Supabase **user** (`userId: string`) and the **service-role** machine identity, which is god-mode and bypasses RLS entirely (`src/lib/supabase/admin.ts`). There is no third thing, and nothing that could host an "agent."
- **Before any of the four capabilities can be built credibly, there is a security prerequisite:** the multi-tenant boundary the whole delegation story would rest on is currently **bypassable** (Section 1, Finding 1). A delegation-and-attenuation product whose tenant isolation fails a first-week penetration test is worse than not shipping it — and the decision-audit artifact is explicitly a distribution asset that will be read by hostile reviewers.

---

## 1. Security findings (found incidentally; report-first per instructions)

### Finding 1 — CRITICAL: cross-tenant privilege escalation via leftover `org_map` INSERT policy

**Where:** `supabase/migrations/20260124000000_initial_schema.sql:893` (original policy) vs. `supabase/migrations/20260125000002_rls_policy_hardening.sql:117` and `supabase/migrations/20260125000003_invite_flow_rls_policies.sql:113` (the intended restrictions).

The initial schema created:

```sql
CREATE POLICY "Users can create organization mappings"
  ON "public"."org_map" FOR INSERT TO "authenticated"
  WITH CHECK ("user_id" = "auth"."uid"());          -- initial_schema.sql:893
```

Two later migrations add *stricter*, invite-gated INSERT policies ("Users can join organization via valid invite", "Invited users can add themselves to organization"). **But the original permissive policy is never dropped** (`grep "DROP POLICY" supabase/migrations/*` confirms it is not among the drops). PostgreSQL combines multiple permissive policies with **OR**. The weakest one therefore wins, and the weakest one checks only `user_id = auth.uid()` — it constrains neither `org_id` nor `role`.

**Exploit:** any authenticated user, using the public anon key against Supabase PostgREST, can execute the equivalent of:

```
insert into org_map (org_id, user_id, role) values ('<any-victim-org-uuid>', auth.uid(), 'owner')
```

This makes the attacker an **owner of an arbitrary organization**. Owner role is exactly what the org-scoped RLS policies key on (`org_map.role = 'owner'` gates model create/update/delete, model-key management, group management, invites — e.g. `initial_schema.sql:1013,1091,1114`). Downstream, `getTenantContext()` will resolve the victim org for the attacker via `org_map` lookup (`src/actions/organization/getUserOrg.ts:9`), so the entire `TenantDb` surface opens up. The `models.headers` JSONB and `model_keys.key` (plaintext provider credentials — see Finding 3) become readable.

This defeats the multi-tenant isolation that the product's positioning ("Complete data isolation", README) and this entire gap analysis are premised on. **Fix before anything else:** `DROP POLICY "Users can create organization mappings" ON org_map;` and verify the invite-gated policies are the only INSERT path. Add a regression test that a non-invited user cannot insert into `org_map`.

*(Confidence: high — verified by reading all four migrations and confirming no DROP. The one thing I did not do is execute the insert against a live DB; the analysis is static.)*

### Finding 1b — HIGH: user-writable `profiles.email` is an authorization key → self-join escalation

**Where:** `src/actions/auth/profile.ts:29` (`updateProfile` lets a user set `profiles.email` with format validation only, no ownership check) vs. the email-based join policies `supabase/migrations/20260125000002_rls_policy_hardening.sql:124` (join org) and `:146` (join group), which grant `org_map`/`group_map` INSERT when `invites.invitee = (SELECT email FROM profiles WHERE id = auth.uid())`.

A user can set their own profile email to match **any pending invite** and then self-join that org/group. This is a second, independent cross-tenant escalation path (distinct from Finding 1). Note migration `…000003` re-expressed the same policies against the safe `auth.jwt() ->> 'email'` claim but created them under *different names* rather than replacing the profile-email ones, so both remain live and are OR'd — the unsafe `profiles.email` variant still applies. **Fix:** drop the `profiles.email`-based join policies (keep only the `auth.jwt()->>'email'` variants), and never let `profiles.email` be self-updated without re-verification.

### Finding 1c — HIGH: `createProfile` uses the service-role client with client-supplied identity and no auth check

**Where:** `src/actions/auth/profile.ts:82` — `createProfile(userId, {...})` uses `getSupabaseAdminClient()` (RLS-bypassing) with a fully client-supplied `userId`/`email` and performs **no** `auth()` check that the caller is that user. Contrast `createOrg` (`src/actions/organization/organizations.ts:103`) which *does* assert `authUserId === userId` — the inconsistency marks this as an oversight. Best case it collides on the primary key; worse, it seeds or clobbers identity rows for arbitrary ids. This is the concrete instance of a systemic anti-pattern (ambient `userId` passed as a parameter instead of derived from the session) across `updateProfile`, `getProfile`, `requestOrgAdmin`, `removeUserFromOrg` — each one IDOR-prone the moment it touches the admin client, as this one already does.

### Finding 2 — HIGH: group→model access control is not enforced at inference

**Where:** `src/app/api/chat/route.ts:187` → `src/actions/chat/models.ts:251` → `src/lib/db/tenant-db.ts:350`.

The only authorization on `model_id` in the chat path is **org (tenant) scoping**:

```ts
// tenant-db.ts:350  models.findById
.from('models').select('*').eq('id', model_id).eq('org_id', org_id).single()
```

The group→model grant primitives (`getUserGroups`, `getGroupModels` reading `group_map` / `model_map`, `src/actions/chat/models.ts:21-65`) are used **only to build the UI model picker**, never to authorize the actual call. Consequence: **any authenticated member of an org can invoke any `model_id` in that org** — including models their group was never granted — by POSTing the UUID to `/api/chat`. The advertised "Group-based access control" (README) is presentation-layer only for inference. This matters directly to Capability 1/2: the resource the future "agent capability grant" would attenuate (model access) is itself currently unguarded.

### Finding 3 — HIGH: provider API keys stored in plaintext; "encryption at rest" claim is false

**Where:** `models.headers` / `models.body_config` JSONB (`initial_schema.sql:526+`) and `model_keys.key TEXT` (`initial_schema.sql:561`). Read path `src/actions/chat/models.ts:278` returns `data?.key` verbatim.

`pgcrypto` and `supabase_vault` are enabled (`initial_schema.sql:32-33`) but never used. `grep` for `encrypt|decrypt|bcrypt|scrypt|hash` across `src/**` returns **zero** results. Outbound endpoint credentials sit in cleartext in the DB. `CLAUDE.md`/`README` claim "encrypted API keys / API key encryption at rest"; a security reviewer relying on that control will find it absent. (A code comment even concedes it: `src/actions/chat/model-configs.ts:189,191`.)

**Worse, the secrets are readable org-wide, not owner-only.** The `model_keys` SELECT policy added in the hardening migration (`…000002.sql:1082`) is scoped to any org *member*, not to owners — so every member of an org (including a `guest`) can read the plaintext provider keys, and the `models.headers`/`body_config` JSONB (which also holds literal credentials, Section 2.4) is likewise org-wide readable (`initial_schema.sql:1005`). Combined with Finding 1 (become owner of any org) or Finding 1b (self-join any org), an attacker reads every tenant's provider API keys in cleartext. A stale code comment at `src/actions/chat/models.ts:263` ("no RLS on this table") is also simply wrong — RLS *is* enabled on `model_keys` — and any decision made trusting that comment would be mistaken.

### Finding 4 — MEDIUM: `/api/chat` trusts a client-supplied `org_id`; conversation rows can be mis-tagged to any org

**Where:** request schema `src/app/api/chat/route.ts:50`, used at `route.ts:212`; conversation INSERT policy `initial_schema.sql:1153`:

```sql
CREATE POLICY "Users can create own conversations"
  ON conversations FOR INSERT WITH CHECK ("auth"."uid"() = "user");   -- org_id is NOT constrained
```

The handler writes `org_id || modelData.org_id` where `org_id` comes from the JSON body and is not checked against the caller's `org_map` membership. RLS on the INSERT only constrains `user`, not `org_id`. A user can therefore create conversations stamped with an arbitrary `org_id`. Today this is mostly a data-integrity issue, but it is **directly corrosive to Capabilities 3 and 4**: if provenance/audit records inherit a client-controlled org tag, the delegation chain and the decision-audit artifact are forgeable at the root. Provenance must be derived server-side from verified membership, never from the request body.

### Finding 5 — MEDIUM: admin analytics endpoints lack an explicit role gate

**Where:** `src/app/api/admin/analytics/conversations/daily/route.ts:14`, `daily-v2/route.ts:15`, `debug/route.ts:6`. These check `userId` but **not** `requireAdmin`, and accept `org_id` from the query string. Mitigated today only because they use the RLS-bound client and the conversations SELECT policy is self-scoped (`auth.uid() = user`), so a caller sees only their own rows. This is fragile: it relies on RLS never loosening to org-scoped analytics reads. Compare the correctly-gated `src/app/api/admin/users/add/route.ts:7` which does call `requireAdmin`.

### Finding 6 — LOW: unauthenticated info-disclosure endpoint

`src/app/api/health/profile-sync/route.ts` has no `auth()` call and is not in the middleware protected list (`src/middleware.ts:18-33`); it returns the total platform profile count. Low-severity enumeration.

### Finding 7 — LOW: `CRON_SECRET` compared with non-constant-time `!==`

`src/app/api/cron/sync-profiles/route.ts:9` (`authHeader !== \`Bearer ${CRON_SECRET}\``). Theoretical timing side-channel. Use a constant-time compare.

### Documentation-vs-reality drift (not a vuln, but material to a review)

`CLAUDE.md` and several `docs/*` describe subsystems that **do not exist in code**: the `src/middleware/rls/` engine, `withRLS`/`getRLSQuery`/`useRLS`/`RLSGuard`, `@/lib/audit`, `@/hooks/admin/useAuditLog`, Clerk/Better-Auth, and "complete audit trail." A reviewer who reads the docs and trusts them will materially over-rate the platform. This report grades the **code**, not the docs.

---

## 2. Current-state map (as it actually exists)

### 2.1 Auth flow, end to end

1. **Entry / session:** `src/middleware.ts` runs on protected routes, creates an SSR Supabase client with the anon key, and calls `supabase.auth.getUser()` (`middleware.ts:97`) — a network-validated check against Supabase Auth (GoTrue). Unauthenticated → redirect to `/sign-in`. Protected route list is an explicit enumeration (`middleware.ts:18-33`); routes not listed (e.g. `/api/cron/*`, `/api/health/*`, `/api/test-model-endpoint`) are not gated by middleware.
2. **Identity resolution:** `auth()` (`src/lib/auth/server.ts:64`) returns `AuthResult { userId, user, org_id, role }`. It reads `org_id`/`role` from `user.user_metadata` — but **nothing populates that metadata** (signup only writes `full_name`; no `updateUserById` call exists in `src/**`). So `org_id` from `auth()` is effectively always `null`, and the real source of truth is a DB lookup: `getTenantContext()` (`src/lib/db/tenant-context.ts:24`) falls back to `getUserOrganization()` → `SELECT org_id FROM org_map WHERE user_id = ? LIMIT 1` (`src/actions/organization/getUserOrg.ts:9`). **Org identity = first `org_map` row.**
3. **Authorization decision:** there is no single decision function. It is enforced in three disjoint layers:
   - **Postgres RLS** (`supabase/migrations/*`): `auth.uid()`-based row filters. This is the *only* enforcement that runs for direct PostgREST/`supabase.from(...)` access. Built entirely on the user's `auth.uid()` — it has no concept of any principal other than a Supabase user (and `service_role`, which bypasses it).
   - **App-layer tenant wrapper** (`src/lib/db/tenant-db.ts`): `TenantDb` re-applies `.eq('org_id', org_id)` on every query and throws `TenantAccessViolation` / `TenantResourceNotFound`. Belt-and-suspenders over RLS.
   - **Ad-hoc role checks:** `isUserAdmin(userId, org_id)` → `SELECT role FROM group_map ...` (`src/lib/auth/permissions.ts:4`), plus scattered `if (currentUser !== userId)` in actions.
4. **Decision logging:** effectively none (see 2.3). The RLS layer cannot report *which* policy allowed a row; the app layer throws typed errors but does not persist them.

**Token format:** opaque Supabase-issued JWT in HTTP-only cookies, verified server-side via `getUser()` (network call), not locally decoded. No custom-claims hook (`access_token_hook` absent from migrations). No token minting/derivation anywhere. The only bearer path is `verifyJWT()` (`src/lib/auth/jwt-verify.ts:4`), used solely by `/api/chat`, which just maps a Supabase JWT → `user.id` with no scope/audience narrowing.

**Two conflicting role sources (drift/escalation surface).** `auth()` reads `role`/`org_id` from `user.user_metadata` (`server.ts:83-84`), while `isUserAdmin` reads `group_map.role` (`permissions.ts:4`) and RLS policies read `org_map.role`. These are three unreconciled notions of "role." `user_metadata` is client-influenceable via Supabase user-update APIs in many configurations, so any code that trusts `auth().role` (rather than the DB join) is a latent privilege-escalation site. Nothing in the codebase forces callers to prefer the DB source. **(This matters for the capabilities: a `Principal` abstraction must pick one authoritative role source — the DB — and the metadata path should be treated as untrusted.)**

**Service-role bypasses in ordinary server actions.** `getSupabaseAdminClient()` (RLS-bypassing) is used not only in cron/E2E paths but in everyday actions — `createOrg` (`organizations.ts:111`), `createProfile` (`profile.ts:96`, no auth check — Finding 1c), and `src/actions/auth/users.ts`. The hardening migration also ships blanket `service_role … USING(true) WITH CHECK(true)` policies on ~13 tables "for E2E tests" (`…000002.sql:537-643`) in the production migration set. Any code holding the service key has unconditional cross-tenant access, entirely outside RLS.

### 2.2 Principal model (the data model of identity)

| Principal / identity | How represented | Lifecycle columns | Source |
|---|---|---|---|
| **User** | `profiles` row (`id` = `auth.users.id`) | `signup_complete` only | `initial_schema.sql:352` |
| **Org membership + role** | `org_map (user_id, org_id, role)`; roles seen: `owner`, `member` | none | `initial_schema.sql:414` |
| **Group membership** | `group_map`; group "name" is the `groups.role` column (default `guest`) | none | `initial_schema.sql:455,470` |
| **Platform API key** | `key_map.api_key` — a raw UUID, **not** hashed | `requests`, `last_used` (usage only) | `initial_schema.sql:369` |
| **Machine identity** | Supabase **service-role** key; bypasses RLS | n/a | `src/lib/supabase/admin.ts:27` |
| **"Agent"** | *There is no agent principal.* An "agent" in AgentFlow is a `models` row = an HTTP endpoint config | n/a | `initial_schema.sql:526` |

**No** `agents`, `service_accounts`, or `sessions` tables. **No** `expires_at` / `ttl` / `revoked` / `suspended` / `disabled` columns anywhere in the schema — revocation is universally implemented as row DELETE (e.g. invites, keys). This is a hard blocker for Capabilities 1 and 2, both of which require lifecycle and expiry state that does not exist.

The authorization code is tightly coupled to "principal = user": `AuthResult.userId: string`, `TenantContext { userId, org_id }` (`tenant-context.ts:12`), `isUserAdmin(userId, org_id)` (`permissions.ts:4`). There is no `Principal` abstraction; a principal is a `userId` string everywhere.

### 2.3 Audit / logging surface

- **Structured logger:** `src/lib/infrastructure/logger.ts` — a `console.*` wrapper that is **silent in production by default** (`info/warn/debug` require `NODE_ENV==='development'`; `error` requires an opt-in env var). Emits a formatted string, not JSON; carries no `requestId`/`userId`/`orgId` unless a caller passes them by hand. Much of the codebase bypasses even this and calls raw `console.error` (e.g. all 17 CRUD error paths in `tenant-db.ts`).
- **Sentry:** near-default install (`sentry.server.config.ts`, `tracesSampleRate: 1`). **No** manual `captureException`/`withScope`/user-context calls in app code (only the scaffold demo pages). Caught errors in actions/routes go to `console`, not Sentry. No breadcrumbs/tags → events carry no principal or request id.
- **OpenTelemetry:** absent (only a transitive dep of Sentry in `package-lock.json`). No `traceparent` propagation.
- **Request correlation:** **none.** No request-id/correlation-id is generated or propagated in `src/middleware.ts` or any route. `crypto.randomUUID()` is used only to mint DB row IDs. Logs cannot be correlated across a single request.
- **The audit table exists but is dead.** `rls_audit_log` (`supabase/migrations/20260125000002_rls_policy_hardening.sql:420`) has columns `user_id, table_name, operation, policy_name, success, error_message, metadata, created_at` — a genuinely reasonable decision-audit schema — but **zero writers**: `grep rls_audit_log src/**` returns nothing, no trigger populates it, and it has no TypeScript type. The section that creates it is literally titled "AUDIT LOGGING SETUP (OPTIONAL)."
- **Tenant-violation logging** (`logTenantViolation`, `tenant-errors.ts:70`) is a `console.error` **and is never called** on the throw paths — dead code.
- **Denials:** nothing durable. 401/403 responses and thrown errors are not persisted or sent to Sentry.
- **Per-request usage/cost/latency:** captured in-flight in the AI router `onFinish` (`src/lib/ai/router/index.ts:322`) but **not persisted** — `usage`, `finishReason`, latency appear only inside a `console.log`. The `messages` insert writes `id/conversation_id/role/parts/ai_sdk_id` only.

**The "complete audit trail for all data access" claim is unsupported by any implemented mechanism.**

### 2.4 The AI-proxy path (relevant to 2 & 3)

Single runtime path: `src/app/api/chat/route.ts` (POST) → `src/lib/ai/router/index.ts` `routeToEndpoint` → `fetch()` to the external endpoint (three branches: `ai-sdk-stream` passthrough, `sse`, `webhook`). Key facts:
- **Strictly one request → one outbound call.** No local agent loop, no `tools`, no `maxSteps`; multi-step control events are explicitly filtered out (`index.ts:409`). Any "agent" behavior lives entirely in the customer's external endpoint. **There is therefore no internal delegation hop to record today — and no structure that could record one if agents existed.**
- **Outbound requests carry no end-user identity.** Headers = static `Content-Type` + whatever literal strings are in `models.headers`. No `userId`, no auth forwarding. Only the SSE branch forwards `conversation_id` into the body (if the template references it). So there is no notion of "this downstream call was caused by that user's request" propagated anywhere.
- **No runtime `{{api_key}}` injection** despite the README example; keys are literal in `models.headers`, and `model_keys` is only read by the YAML-export path.
- **Rate limiting** is in-memory (`Map`, 30/min), IP-keyed in practice (`src/lib/security/rate-limiter.ts:72-86`), despite Upstash being a dependency.

---

## 3. Capability scorecard

Grading rubric applied harshly, per instructions: "an API key with a role" is not an agent principal; "we log the request" is not a decision audit.

### Capability 1 — Agent as a first-class principal
**Status: ABSENT. Remaining work: GREENFIELD (with refactor of the authz spine).**

- No agent concept in schema, types, or middleware. An agent today would authenticate as **either** a user (a Supabase JWT via `verifyJWT` on `/api/chat`, `jwt-verify.ts:4`) **or** as the service-role machine identity (`admin.ts:27`) — the latter is god-mode and bypasses all RLS. Neither is a scoped agent principal.
- Authorization is coupled to `userId: string` throughout (`AuthResult`, `TenantContext`, `isUserAdmin`). There is no abstract `Principal`.
- **Deeper blocker than the type:** the *enforcement* layer that actually runs for data access is **Postgres RLS keyed on `auth.uid()`**. RLS cannot represent a principal that is not a Supabase user. So an agent principal cannot simply be "threaded through" — agent-initiated data access would either have to (a) run as the spawning user's `auth.uid()` (in which case the agent is not a distinct principal, failing the capability), or (b) run as service-role (god-mode, unacceptable), or (c) be enforced by a **new application-layer PDP** that sits in front of the DB. Option (c) is the real work.
- **Interfaces that must change:** `AuthResult` (`server.ts:13`), `TenantContext` (`tenant-context.ts:12`), `isUserAdmin` signature (`permissions.ts:4`), and every `.eq('org_id', ...)` site in `tenant-db.ts`. A `Principal` union (`UserPrincipal | AgentPrincipal | ServicePrincipal`) can be introduced without breaking existing user paths *if* it is introduced at `getTenantContext()` and defaults to `UserPrincipal` — that seam is the least invasive insertion point **(inferred).**

### Capability 2 — Derived, attenuated credentials
**Status: ABSENT. Remaining work: GREENFIELD.**

- Token today = opaque Supabase session JWT; permissions are **not** carried as claims — they are resolved server-side per request from `org_map`/`group_map`. There is no permission set embedded anywhere to attenuate.
- The only scoping mechanism that exists is the **org tenant boundary** (`.eq('org_id')`), plus the binary `owner` role. There is no per-tool, per-data-class, or per-model scope, no TTL, no revocation state (no `expires_at`/`revoked` columns — Section 2.2).
- **The invariant `effective = intersection(parent, requested)` cannot be implemented today because there is no evaluation chokepoint to implement it in.** Authorization is scattered across Postgres RLS + `TenantDb` + `isUserAdmin`. You cannot intersect what you cannot centrally evaluate. The permission model is also a role-membership lookup (`role = 'owner'`), not an enumerable permission set, so there is nothing shaped like a set to intersect yet.
- **Prior-art fit (recommendation):** because the system uses server-side-resolved permissions and an opaque (not self-describing) token, macaroon/biscuit caveats and SPIFFE/SVID are poor fits (they presume self-contained tokens / workload identity that AgentFlow doesn't have). The natural fit is a **server-side derived-grant record**: a `capability_grant` row `{ id, parent_grant_id, principal_id, org_id, allowed_models[], allowed_tools[], data_classes[], expires_at, revoked }`, referenced by an opaque handle, whose effective permissions are computed as the intersection down the `parent_grant_id` chain by the new PDP. If AgentFlow later adopts genuine OIDC, **OAuth 2.0 Token Exchange (RFC 8693)** becomes the standards-based way to mint these — but that presupposes the PDP and the grant model exist first. Recommend server-side grants now, keep the door open to RFC 8693 later.

### Capability 3 — Delegation chain as a persisted, verifiable object
**Status: ABSENT. Remaining work: GREENFIELD.**

- No request-correlation infra at all (no request-id, no trace-id, no OTel — Section 2.3). The chain cannot piggyback on tracing that isn't there.
- AgentFlow is a one-shot proxy (Section 2.4): today there is literally no second hop to record, and no downstream identity is propagated. So there is neither the *need* satisfied nor the *structure* to satisfy it.
- The closest existing field is `messages.ai_sdk_id` (client message id → DB uuid, `initial_schema.sql:625`) — a correlation of one message, not a causal chain.
- **Storage recommendation:** given serverless deployment + Supabase round-trip latency + opaque tokens, a **hybrid** is right: a small opaque `chain_id` carried in a request header, backing a server-side `delegation_hop` table `{ chain_id, parent_hop_id, principal_id, attenuation_grant_id, org_id, created_at }`. Keeps tokens small, keeps the chain queryable and tamper-evident (append-only, hash-linked if needed). **Tenant caveat (critical):** hops must be org-scoped and the org must be derived server-side — and Finding 4 shows org is currently client-controllable, so **the chain would be forgeable at the root until Finding 4 is fixed.**

### Capability 4 — Authorization-decision audit ("why was this allowed")
**Status: ABSENT. Remaining work: GREENFIELD, but with a real head-start (the dead `rls_audit_log` schema).**

- The RLS engine exposes **only the boolean outcome**. Postgres RLS fundamentally cannot tell the application *which* policy matched — a row is simply returned or not. So "which policy allowed this" is unobtainable from the current enforcement layer; it requires an app-layer PDP that records its own reasoning.
- `rls_audit_log` already has a decent decision-audit shape (`policy_name`, `success`, `error_message`, `metadata`, `user_id`) — but **no writer** (Section 2.3). Turning it on is schema-cheap; *feeding it real decision context* is the greenfield part.
- **Denials are logged at parity with allows: both are logged nowhere.** 401/403s and thrown `TenantAccessViolation`s are not persisted; `logTenantViolation` is dead code.
- **Minimal viable v4** = introduce the app-layer PDP (see roadmap) and have it emit a structured allow/deny row (principal, action, resource, org, matched-grant, reason) to `rls_audit_log` on **every** decision, denials included, then expose a read/export endpoint. This is the cheapest capability to reach *once the PDP exists*, and the most valuable for the pitch — but it is **not** cheap without the PDP, because there is no chokepoint to emit from today.

| Capability | Status | Primary evidence | Remaining work |
|---|---|---|---|
| 1. Agent as first-class principal | **Absent** | `server.ts:13`, `tenant-context.ts:12`, `permissions.ts:4`; no agent/service_account table (`initial_schema.sql`) | **Greenfield** + authz-spine refactor |
| 2. Derived, attenuated credentials | **Absent** | opaque Supabase JWT, no claims; no scope/ttl/revoke columns; no eval chokepoint | **Greenfield** |
| 3. Delegation chain | **Absent** | no correlation id (`middleware.ts`), one-shot proxy (`router/index.ts:409`), no downstream identity | **Greenfield** |
| 4. Decision audit | **Absent** (dead table exists) | `rls_audit_log` unwritten (`...000002.sql:420`); `logTenantViolation` uncalled (`tenant-errors.ts:70`) | **Greenfield** (config-cheap schema, greenfield capture) |

---

## 4. Dependency-ordered roadmap

The central architectural fact that reorders the naive plan: **there is no authorization chokepoint today.** Every capability presupposes one. So the roadmap is gated on building it.

```
[Phase 0: Security prerequisites]  ← must precede everything; the tenant boundary is the foundation
   0a. DROP the leftover org_map INSERT policy (Finding 1)
   0b. Derive org_id server-side from membership; stop trusting client org_id (Finding 4)
   0c. Enforce group→model ACL at inference, not just in the UI (Finding 2)
        └─ side effect: model-access is now decided in ONE server-side place → seed of the PDP

[Phase 1: The keystone — application-layer PDP]
   Introduce Principal (UserPrincipal | AgentPrincipal | ServicePrincipal) at getTenantContext().
   Introduce authorize(principal, action, resource) -> Decision { allow, matchedGrant, reason }.
   Route TenantDb + model-access + admin checks through it. Default principal = UserPrincipal
   (existing user paths unchanged).

[Phase 2: Capability 1]         [Phase 3: Capability 4 (minimal)]
   agents table + lifecycle          PDP emits allow/deny rows (incl. denials)
   (created/suspended/revoked)       into rls_audit_log; add read/export endpoint
   AgentPrincipal enforced by PDP    ── these two ship together as "v-next" ──

[Phase 4: Capability 2]         [Phase 5: Capability 3]
   capability_grant records,         delegation_hop chain, org-scoped,
   intersection-down-the-chain       referenced by PDP, hash-linked
   evaluated by the PDP              (depends on 2 for the per-hop attenuation grant)
```

Ordering rationale: **1 must precede 2, 3, and 4** (nothing to attach a principal or a decision to without the PDP). **2 precedes 3** (a hop's recorded attenuation *is* a derived grant). **4 rides on 1** and is cheap once the PDP emits decisions. **0 precedes all** because 3 and 4 are provenance/evidence systems and are worthless — actively misleading — if the tenant root they hang from is forgeable.

### Recommended minimal shippable "v-next" slice — and a correction to the hypothesis

The brief hypothesizes: **Cap 1 + minimal Cap 4 is shippable first and changes the pitch, while 2 and 3 are the deeper work.**

**Verdict: directionally correct on the destination, wrong on the starting point — and the correction is load-bearing.**

- **Confirmed:** Cap 1 + minimal Cap 4 is indeed the right first *product* increment. Together they let the pitch change from "proxy for models" to "every action is taken by a named principal and every allow/deny is recorded with a reason you can export" — which is exactly the security-review question, and Cap 2/3 are genuinely the deeper attenuation/provenance work that can follow.
- **Refuted (the important part):** Cap 1 + Cap 4 are **not** shippable "first" against this code, because both silently assume an authorization chokepoint that does not exist. Drop an `agents` row in without a PDP and you have "an API key with a label" — the exact thing the brief says doesn't count. Turn on `rls_audit_log` without a PDP and you can only log at the scattered call sites, and you *cannot* record "which policy matched" because Postgres RLS never tells you. So the true first brick is **Phase 1, the application-layer PDP**, plus the **Phase 0** security fixes that make the tenant boundary real. Concretely, the minimal credible v-next is:

  > **Phase 0 (security fixes) + Phase 1 (PDP with a `Principal`) + Phase 2 (`agents` table & `AgentPrincipal`) + Phase 3 (PDP emits decisions, denials included, to `rls_audit_log`, with an export endpoint).**

  That is the smallest slice that (a) survives a hostile security reviewer reading the exported artifact and (b) legitimately re-pitches the product. It is bigger than "Cap 1 + a bit of Cap 4" as stated, because the chokepoint has to be built, but it is still far short of the full attenuation (2) and delegation-chain (3) work.

---

## 5. Effort estimates (T-shirt) and top risks

| Item | Size | Top risks |
|---|---|---|
| **Phase 0 security fixes** | **S–M** | (1) Dropping the `org_map` policy may break the invite-accept flow if app code implicitly relied on the permissive path — test the invite E2E. (2) Server-deriving `org_id` touches `/api/chat` and conversation creation. (3) Enforcing group→model ACL may surface that some existing users lose access they were incorrectly getting. |
| **Phase 1 — PDP + `Principal`** *(keystone)* | **L** | (1) No existing chokepoint → must interpose without regressing the working user/RLS paths. (2) Postgres RLS is keyed on `auth.uid()` and cannot enforce agent principals — you must decide whether the PDP fronts the DB or you add a service-role-with-app-enforcement path (dangerous if the PDP is ever bypassed). (3) Threading a `Principal` through `AuthResult`/`TenantContext`/`isUserAdmin`/`TenantDb` is broad. |
| **Cap 1 — agent principal** | **L** | (1) Agent lifecycle (`created/suspended/revoked` + `expires_at`) is net-new schema — no lifecycle columns exist to copy. (2) Dual identity (user-vs-agent) must be correct at *every* authz site or you get confused-deputy bugs. (3) Agent auth token issuance/verification is new surface (no token-minting exists). |
| **Cap 2 — attenuated credentials** | **XL** | (1) Permissions are role-membership lookups, not an enumerable set — you must first *define* the capability lattice (tools/data-classes/models) before you can intersect it. (2) Proving and testing the attenuation-only invariant (no derivation ever widens). (3) Revocation/TTL semantics with no existing expiry infrastructure. |
| **Cap 3 — delegation chain** | **L–XL** | (1) Zero correlation infra to build on. (2) Preventing cross-tenant hops while org is (currently) client-controllable — blocked on Finding 4. (3) Storage/latency choice on serverless (hybrid token+table) and making the chain tamper-evident. |
| **Cap 4 — decision audit (minimal)** | **M** *(given the PDP; **L** without it)* | (1) Postgres RLS can't emit matched-policy → "why" only exists if the PDP is the decider. (2) Denial paths currently `throw`/`return` with no hook. (3) Volume & retention — `rls_audit_log` has no TTL/partitioning; a per-decision write on every request needs a retention story. |

---

## 6. Spec-extraction candidates (the "open agent-policy schema" positioning artifact)

What in the current model is clean enough to publish as a public spec **as-is**, vs. what needs cleanup first.

**Spec-worthy as-is (or nearly):**
- **The model-connection YAML schema** — `src/types/model-config.ts` (`modelConfigYAMLSchema`, Zod) + `src/utils/model-config/yaml-parser.ts`. It is already a documented, validated, user-facing config format (`endpoint`, `headers`, `request_schema`, `response_path`, `endpoint_type`). This is the strongest candidate. Caveat: it is a *connection* schema, not an *agent-policy* schema — publish it as "the AgentFlow connection spec," and let the agent-policy schema reference it.
- **The tenant-scoping contract** — `TenantContext` / `TenantDb` (`src/lib/db/tenant-*.ts`). A clean, coherent "every query is org-scoped; cross-org access throws a typed error" abstraction worth documenting as the isolation model.

**Spec-worthy only after cleanup:**
- **The role/grant model** — `org_map.role` (owner/member) + the `group → model_map → model` access-grant join. This *is* the embryonic "agent policy" primitive: a grant that says "this group may use these models." Document the **intended** semantics as the seed of the agent-policy schema — but it is **not** publishable as a *control* today because (Finding 2) it is unenforced at runtime. Fix enforcement first, or you would be publishing a spec the product doesn't honor.
- **The RLS policy set** (`supabase/migrations/*`) — coherent and largely well-structured, and a natural "tenant isolation spec." Blocked by Finding 1: publishing an isolation spec while a policy leftover lets any user become owner of any org would be actively harmful. Fix, then document.

**Not spec-worthy (do not publish — they don't exist in code):**
- Anything labeled "audit" (`rls_audit_log` is unwritten; `@/lib/audit`/`useAuditLog` don't exist).
- The `src/middleware/rls/` "RLS engine" / `withRLS` / `RLSGuard` API (docs-only, no implementation).
- "Encrypted API keys at rest" (no encryption exists).

---

## Appendix — key file references

- Auth: `src/middleware.ts`, `src/lib/auth/{server,supabase-server,jwt-verify,permissions}.ts`, `src/lib/supabase/{server,admin}.ts`
- Tenancy: `src/lib/db/{tenant-context,tenant-db,tenant-errors}.ts`, `src/actions/organization/getUserOrg.ts`
- AI proxy: `src/app/api/chat/route.ts`, `src/lib/ai/router/{index,persistence}.ts`, `src/lib/ai/providers/*`, `src/actions/chat/{models,model-configs}.ts`
- Schema & policies: `supabase/migrations/20260124000000_initial_schema.sql`, `…20260125000002_rls_policy_hardening.sql` (incl. `rls_audit_log`), `…20260125000003_invite_flow_rls_policies.sql`
- Logging: `src/lib/infrastructure/logger.ts`, `sentry.server.config.ts`, `src/instrumentation.ts`
- Config schema (spec candidate): `src/types/model-config.ts`, `src/utils/model-config/{yaml-parser,model-mapper}.ts`

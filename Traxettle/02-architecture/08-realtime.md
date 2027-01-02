# Real-time (Socket.IO)

Attached to the same HTTP server as the API. **Path `/ws`**, CORS `origin: '*'`,
methods `GET, POST`.

`apps/api/src/config/websocket-server.ts` (who may listen) · `config/websocket.ts` (sending) · clients: `apps/web/src/hooks/useSocket.ts`,
`apps/mobile/src/hooks/useSocket.ts`.

```
local   ws://localhost:3001/ws
staging wss://<staging-api-host>/ws
prod    wss://<prod-api-host>/ws
```

---

## 1. Rooms

| Room | Joined by | Purpose |
|---|---|---|
| `event:{eventId}` | `socket.emit('join-event', eventId)` | Everything about one event |
| `user:{userId}` | `socket.emit('join-user', userId)` | User-level notifications |

Leave with `socket.emit('leave-event', eventId)`.

The **dashboard subscribes to many event rooms at once**, which is how event tiles update
their status (and pool status) live without polling.

### Who may listen (TA-77, since 1.3.0)

`apps/api/src/config/websocket-server.ts`, with `verifyToken` and `isTokenRevoked` from `middleware/auth.ts`, which `requireAuth` uses too.

- **Connecting** needs a current sign-in token in Socket.IO's `auth: { token }`, under the same rules as a REST request, including that the
  session wasn't signed out. A refusal is a `connect_error` whose `data.code` is `AUTH_MISSING`, `AUTH_INVALID` or `AUTH_SESSION_REVOKED` (get
  another token), or `UNAVAILABLE` (the check itself failed: try later).
- **`join-event`** needs `canAccessEvent`, the rule for reading the event. **`join-user`** works only for one's own id. Both answer a callback:
  `{ ok: true }` or `{ ok: false, reason }`, with `forbidden`, `busy` (over 600 joins a minute), `unavailable` or `cancelled` (left meanwhile).
- **While it is open**, the token and every joined event are checked again every 5 minutes, and when the token expires. If the token no longer
  counts, the server disconnects and the app connects again with a new one.
- **Removed from an event or household, or left it:** `stopListening` takes the person's connections out of the room and sends them `access:lost`. The
  others get `participant:removed`. Signing out, a deleted account and removed old sign-ins end the connections (`disconnectUser`).
- These reach the connections of the **same API instance** only. Rooms aren't shared between instances (no Socket.IO adapter), and
  the 5-minute check covers the others. Planned after 1.3.0: [TA-88](https://vkarkhanis.atlassian.net/browse/TA-88).
- Refusals are logged with the reason only: never a token, a person or an event.
- **Apps up to 1.2.6 send no token, so they get no live updates.** They load again when a screen comes into focus and on pull to refresh.

## 2. Emitters

```ts
emitToEvent(eventId, type, payload)  // → io.to(`event:${eventId}`)
emitToUser(userId,  type, payload)   // → io.to(`user:${userId}`)
```

Both are **no-ops when the server is not initialised**, so services can emit freely in tests.
Both decorate the payload:

```ts
emitToEvent → { eventId, ...payload, timestamp: ISO }
emitToUser  → { userId,  ...payload, timestamp: ISO }
```

## 3. Event catalogue

`WsEventType` is a closed union — adding an event means adding it there first.

### Expenses — room `event:{id}`

| Event | Payload | Emitted from |
|---|---|---|
| `expense:created` | `{ expenseId }` (TA-77: some expenses are private, so load it) | `POST /api/expenses` |
| `expense:updated` | `{ expenseId }` | `PUT /api/expenses/:id`, pool draw approve/reject |
| `expense:deleted` | `{ expenseId }` | `DELETE /api/expenses/:id` |

### Events — room `event:{id}`

| Event | Payload | Emitted from |
|---|---|---|
| `event:updated` | `{ event }` / `{ event: { status } }` / `{ status: 'settled' }` / `{ fundingModel: 'hybrid' }` / `{}` | event update, review/payment/settled transitions, auto-settle, pool convert, dissolve |
| `event:deleted` | `{ eventId }` | `DELETE /api/events/:id` (a household: as soon as it is marked, before its ledger is cleared) — the web dashboard removes the tile immediately |

Status transitions you will observe: `→ review` (plan generated), `→ payment` (all approvals
in), `→ settled` (all legs complete, emitted as `{ status: 'settled' }`), and the admin
close.

### Groups — room `event:{id}`

`group:created` `{ group }` · `group:updated` `{ group }` · `group:deleted` `{ groupId }`

### Participants — room `event:{id}`

`participant:added` `{ userId }` · `participant:removed` `{ userId }` (events too since TA-77; not to the person removed) · `participants:updated` `{ participants }`

### Invitations — room `event:{id}`

`invitation:created` `{ invitation }` · `invitation:accepted` `{ invitation }` ·
`invitation:declined` `{ invitation }` · `invitation:revoked` `{ invitationId }`. The invitation comes without its `token`, and without the invited email or phone (TA-69):
the web page and the app load the invitations again, which gives admins the address.
`invitation:revoked` is also sent, once per invitation, when an admin removes someone who had pending ones (TA-68; from `event.service`, not a route).
On `invitation:revoked` the web event page removes the invitation with that `invitationId` from its list, without loading anything (TA-71; withdrawn invitations are deleted, so there is no status to show). The mobile one refetches on every event.

### Settlements — room `event:{id}`

| Event | Payload | When |
|---|---|---|
| `settlement:generated` | `{ plan }` | a plan was generated or regenerated, including via pool dissolve |
| `settlement:updated` | `{ settlement }` / `{ settlement, allComplete }` / `{ settlementId }` / `{ settlementIds }` / `{ approvals, allApproved }` | pay, confirm, reject, retry, review approval, reimbursement leg creation, cycle-close payouts |

`allComplete` / `allApproved` let a client skip a refetch to decide whether the event just
advanced.

### Pool — room `event:{id}`

| Event | Payload | When |
|---|---|---|
| `pool:updated` | `{ reason, ...extra }` | **every** pool mutation |

Observed `reason` values:

| `reason` | Trigger |
|---|---|
| `config` | `PUT /api/pools/event/:id/config` |
| `converted` | `POST /api/pools/event/:id/convert` |
| `contributions` | `PUT /api/pools/event/:id/contributions` |
| `top_up` | `POST /api/pools/event/:id/top-ups` |
| `contribution_mark-paid` / `contribution_confirm` / `contribution_reject` / `contribution_waive` | the contribution actions (with `{ contributionId }`) |
| `draw_recorded` | a pool expense was created (with `{ expenseId }`) |
| `draw_updated` | a pool expense amount changed |
| `draw_deleted` | a pool expense was deleted |
| `draw_approved` / `draw_rejected` | the approval endpoints |
| `cycle_closed` | `POST /api/pools/event/:id/close` (with `{ cycleId }`) |
| `dissolving` | `POST /api/pools/event/:id/dissolve` |
| *membership-change action* | a participant join/leave that touched the pool, with `settlementIds` |

The contribution-action reasons are generated as `` `contribution_${path}` `` in
`routes/pools.ts`, so they follow the URL segment exactly.

### Household — room `event:{id}`

| Event | Payload | When |
|---|---|---|
| `household:updated` | `{ reason: 'settings' }` | `PUT /api/households/:id/settings` (TA-46) |
| `household:updated` | `{ reason: 'costs' }` | The calculator's costs changed, and any schedule of theirs (TA-97): `PUT` or `DELETE` under `/api/households/:id/costs` (TA-95) |
| `household:updated` | `{ reason: 'archived' }`, `{ reason: 'reopened' }` | `POST /api/households/:id/archive`, `/reopen` (TA-49) |

It carries **a reason only, never amounts**: the pages load what they show. The other reasons are listed in the
[API reference](02-api-reference.md). The web household page and dashboard load again on it (TA-50), and the page also on `participants:updated`.
The mobile household screens and dashboard do too (TA-52). Removing someone from a household, or leaving it, sends
`participant:removed` `{ userId }` to the others (TA-52) and `access:lost` to that person, so their open screens close (TA-77).

### Access — to one person's connections (TA-77)

`access:lost` `{ eventId }`: they no longer get this event's updates. The open screen loads again and, if that is refused, says so and goes to the
dashboard. The clients raise the same message themselves when a join is refused as `forbidden` or no token works any more.

### Pool alerts — room `user:{custodianId}`

| Event | Payload | When |
|---|---|---|
| `pool:alert` | `{ eventId, expenseId, flags, title }` | a draw was recorded **flagged** — i.e. `alreadyIncurred` past a limit. `flags` is `PoolExpenseFlag[]`: `exceeds_tolerance`, `exceeds_spender_cap`, `underfunded` |

This is the "record it anyway" notification path: the custodian learns that real money moved
outside the limit, even though the draw was accepted.

### Entitlements — room `user:{userId}`

| Event | Payload | When |
|---|---|---|
| `user:tier-updated` | `{ tier, entitlementStatus, capabilities }` | RevenueCat webhook applied an entitlement, or the internal switch was used. The web app refreshes profile + capabilities **without a reload** |

---

## 4. Client usage pattern

Both `useSocket.ts` files are thin: the behaviour is `LiveUpdates` in `libraries/shared/src/live-updates.ts` (TA-77).

```ts
useEventSocket(eventId, (type, payload) => reload());      // one event or household
useMultiEventSocket(eventIds, (type, payload) => { … });   // a dashboard
```

- One connection for the whole app, opened when someone is signed in and a screen listens. Web follows `traxettle:authChange` and `storage`;
  on mobile, `AuthContext` calls `setLiveUpdatesUser`. Signing out, or in as someone else, closes it.
- Each connection asks for the current token, and for a new one after a refusal (`getLiveUpdatesToken` in each app's `api.ts`). On the web an expired one is renewed before connecting (TA-89).
- After a drop it joins every room again. Before TA-77 it didn't, so live updates stopped at the first dropped connection.
- Messages missed during a drop aren't fetched: the screen is current again at the next message or load ([TA-88](https://vkarkhanis.atlassian.net/browse/TA-88)).

Both clients treat most events as **invalidation signals** rather than authoritative state:
they refetch the affected resource. That is deliberate — it keeps the server the single source
of truth and avoids divergence when a payload is partial (several `event:updated` emissions
carry only a status).

Tests: `apps/api/src/__tests__/config/websocket.test.ts` (a real server and client), `libraries/shared/src/__tests__/live-updates.test.ts`,
`hooks/useSocket.test.ts` in both apps, and Playwright `e2e/tests/live-updates.spec.ts`.

---

## 5. Adding a new real-time event

1. Add the name to `WsEventType` in `apps/api/src/config/websocket.ts`.
2. Emit it from the service or route with `emitToEvent` / `emitToUser`.
3. Handle it where the screens call `useEventSocket`. For a dashboard, add it to `LIST_TYPES` in both `useSocket.ts` files.
4. Send *"something changed, refetch"* and ids, not full state. Everyone in the event receives it, so never something only some may see.
5. Add it to the catalogue above.

---

**Sources:** `apps/api/src/config/{websocket,websocket-server}.ts` · `libraries/shared/src/live-updates.ts` · `apps/api/src/routes/*.ts` ·
`apps/api/src/services/{settlement,pool}.service.ts` ·
`apps/web/src/hooks/useSocket.ts` · `apps/mobile/src/hooks/useSocket.ts`

Verified at `fix/TA-77-live-update-access`, 2026-12-24.

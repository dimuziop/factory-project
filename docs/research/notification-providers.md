# Research: notification providers vs. an in-house design

Ticket: [#5](https://github.com/dimuziop/factory-project/issues/5), part of map [#4](https://github.com/dimuziop/factory-project/issues/4).
Researched 2026-12-03. Pricing pages change often, so each figure is dated to when it was read.

This file compares the options. It does not choose one. The choice is made in the "Choose the notification provider" ticket.

## Cadence context (from the repo)

- Routing: `react-router` **8.3.0** in `package.json`. The ticket says "v7", so check which major is meant before relying on framework-specific snippets in provider docs.
- Data: one SQLite file (`data.db`) opened through `better-sqlite3` + Drizzle (`app/db/index.ts`, `app/db/schema.ts`). The ticket's reference to `docs/adr/0006-one-sqlite-file-through-drizzle.md` points to a file that does not exist on `main`. There is no `docs/adr/` directory.
- Identity: a cookie session (`cadence_session`, `app/lib/session.ts`) holds a numeric `userId`. `users.id` is an autoincrement integer, and `users.email` is unique.
- DevUI user switching posts to `app/routes/api.switch-user.ts`. That route calls `setCurrentUserId` and redirects. Each switch is a full navigation, so every root loader runs again with the new `userId`.
- Cadence has no real-time transport yet: no WebSocket, SSE or `EventSource` code in `app/`.

## Comparison

"SuggestSend" could not be found. `suggestsend.com` does not resolve, and a web search found no product by that name. The closest match is **SuprSend**, a notification-infrastructure SaaS with an in-app inbox, so it is assessed in that column. Confirm that SuprSend was the intended provider.

| Criterion | Knock | Novu | MagicBell | SuprSend (assumed "SuggestSend") | In-house (SQLite + Drizzle) |
|---|---|---|---|---|---|
| **Free / dev tier** (read 2026-12-03) | Free: $0, **10,000 messages/mo**, unlimited workflows, channels and stored profiles. No hard cap: Knock contacts you about billing if you exceed it. Page `dateModified` 2026-11-10. | Free: $0, **10,000 workflow runs/mo**, 5 workflows, 2 environments, **24 h activity-feed retention**, unlimited subscribers, 3 team members. | Builder: $0, **1,000 deliveries/mo**, 1 project, unlimited users. | Free: $0, **10,000 notifications/mo**, no card needed. Failed notifications (for example opt-outs) are not billed. | $0. Runs on the existing SQLite file. |
| **Pricing as usage grows** (read 2026-12-03) | Starter **$250/mo** for 50k messages, then $0.005/message. Enterprise is custom, with per-notified-user pricing available. | Pro from **$30/mo** for 30k runs; Team from **$250/mo** for 250k runs. Overage **$1.20 per 1k runs** on both. Enterprise is custom. | Startup **$249/mo** for 50k deliveries, then $0.0025/delivery, plus $99 per extra project. Enterprise is custom. | Essentials **$100/mo** for 50k, then $2 per 1k. Business **$250/mo** for 50k, then $5 per 1k. Enterprise is custom, and MTU-based pricing is available on request. | Engineering time and the SQLite row and storage growth. No per-message cost. |
| **Ready-made React inbox** | Yes. `@knocklabs/react`: `KnockProvider`, `KnockFeedProvider`, `NotificationIconButton`, `NotificationFeedPopover`, `NotificationFeed`. `@knocklabs/client` for headless use. | Yes. `@novu/react` `<Inbox />` needs React ≥18 (19 supported). It also ships as building blocks: bell, list, preferences. | Yes. `@magicbell/react` with `ContextProvider` and `Inbox` / `FloatingInbox`. The older `@magicbell/magicbell-react` package has a different API, so don't mix their docs. | Yes. `@suprsend/react`, as drop-in components or headless. `@suprsend/react-inbox` has reached **end of support**. | No. Build a bell, a popover and a list. A root loader can supply the unread count. |
| **Self-hosting** | Not offered. The pricing page does not mention it, and Knock is SaaS-only. | Yes. The community edition is MIT core, and `/enterprise` code is under a commercial license. It needs API, Worker, WS and Dashboard services, plus **MongoDB, Redis (AOF) and S3-compatible storage**. The single-VM minimum is 4 vCPU and 8 GB RAM. Some cloud-only features are missing, including snooze and social login. On-prem is listed under Enterprise pricing. | Not mentioned on the pricing page. Treat it as SaaS-only. | Enterprise plan only: self-hosted in a public cloud or data center. "Bring Your Own Cloud" (VPC) is in Beta. | Inherently self-hosted. |
| **Real-time delivery** | A WebSocket from the feed client. Optional `auto_manage_socket_connection` and experimental cross-tab sync through BroadcastChannel. The CSP must allow Knock's socket hosts. | A WebSocket (`socketUrl` is a `wss://` endpoint, for example for the EU region). The docs say "real time" without naming the transport on the overview page. | A "persistent connection". The docs don't name the transport. | socket.io (`initializeSocketConnection`), with a separate "multi tabs" doc. | None built in. Options: (a) refresh on navigation, since root-loader revalidation is free in React Router; (b) poll with `useRevalidator` or a fetcher on an interval; (c) add SSE through a resource route. Live updates are new infrastructure for Cadence. |
| **Recipient identity and sync with Cadence users** | A Knock user `id` (string) is identified beforehand or **inline in the trigger's `recipients`**, which guarantees identification before the run. Without "enhanced security mode", anyone with the feed ID can read the feed. In production, sign a `userToken` on the server and pass it to `KnockFeedProvider`. | A `subscriberId`, typically the app's user ID. Subscribers are **created on the first Inbox session**. Updating an existing profile, or loading the Inbox at all once HMAC is on, needs `subscriberHash = HMAC-SHA256(subscriberId, secret)` computed on the server. | User JWTs are generated on the backend from the project's API key and secret, and passed as the `token` to `ContextProvider`. The docs page did not state the exact claims (email vs. external ID). | `distinct_id`. The Inbox uses an **ES256 JWT** signed on the server with `entity_type: "subscriber"` and `entity_id = distinct_id`, refreshed through a `refreshUserToken` callback. A mismatched `entity_id` doesn't error: it **silently shows an empty inbox**. A tenant mismatch returns 403. | Uses `users.id` directly, so there is nothing to sync. The loader reads `getCurrentUserId(request)`. |
| **DevUI user switcher implications** | Each switch must remount `KnockProvider` with the new user ID and a new `userToken` minted in a loader. The socket must reconnect as the new user. Seed users must exist in Knock, or be identified inline when first triggered. | The same applies: remount `<Inbox>` with a new `subscriberId` and `subscriberHash` from the loader. Seeded users who have never opened the Inbox get created on the fly. | Mint a new user JWT per switch. Remount the provider. | Mint a new JWT per switch. A stale token for the previous user silently shows the wrong (or empty) inbox. | Works unchanged. Switching users redirects, the root loader re-runs, and the new user's rows are shown. |
| **Read / unread, archive, click-through** | Statuses: `seen_at`, `read_at`, `interacted_at`, `link_clicked_at`, `archived_at`. The badge counts unseen by default, or unread with `badgeCountType="unread"`. The Action URL click is handled by the provider, and `onNotificationClick` overrides it. | Read/unread, archive/unarchive, and snooze (cloud only, SDK ≥3.3.0). Snoozed items can't be read or archived. `redirect.url` per notification or action goes through **`routerPush`**, and the docs give a React Router example. | Read/unread, archive and delete are supported. The in-app channel page does not document a "seen" state or `action_url`. | `seen_on`, `read_on` (marking read also sets seen), archived (hidden by default), unread. Each message has a top-level `url` plus `action_url` on the subtext and avatar. | Whatever columns you add. For example `read_at`, `archived_at` and `link` (a path inside Cadence), with `<Link>` for client-side navigation. |
| **Lock-in and migration cost** | Workflows, templates and message history live in Knock. The React components and statuses are Knock-specific. Leaving means rebuilding templates and the UI, and history can only be exported through the API. | Open-source core lowers lock-in, since you could self-host later. Workflows are code-first (`@novu/framework`) or built in the dashboard. Both the UI component and the API are Novu-specific. | Proprietary SaaS. The UI, JWT auth and notification history are tied to MagicBell. | Proprietary SaaS, with self-hosting only on Enterprise. The SDK is already on its second generation (old package EOL), so expect forced migrations. | No vendor lock-in. Cost moves to owning the code: schema, migration, UI, and any real-time layer. |

## Gotchas

1. **"SuggestSend" doesn't exist** as far as the web shows (the domain does not resolve). The SuprSend column is a best guess.
2. **MagicBell's free tier is 10x smaller** (1,000 deliveries/mo) than Knock, Novu or SuprSend (10,000 each). That still covers a dev or demo setup, but a busy seed or test run could exhaust it.
3. **Novu Free keeps the activity feed for only 24 hours.** This is debugging and observability retention, and the docs don't say it limits Inbox history, but confirm before relying on it. Free also caps you at **5 workflows**, which a catalogue of Notifications per role (map #4) could exceed.
4. **Self-hosting Novu is not "drop it next to SQLite".** It needs MongoDB, Redis with AOF, object storage and four services, which is a big jump from Cadence's single SQLite file.
5. **Insecure defaults.** Knock feeds are readable by feed ID unless enhanced security is on. Novu's HMAC is opt-in. Every provider needs a server-side secret to mint per-user tokens, so a loader has to do it, and the secret must never reach the client bundle. `app/db/index.ts` already shows how much care that boundary needs.
6. **Silent failures on user switch.** SuprSend shows an empty inbox, not an error, when the JWT `entity_id` doesn't match. With the DevUI switcher, a cached token or a provider that isn't keyed on the user ID would show the wrong person's inbox or an empty one. Each provider integration needs a `key={userId}` remount, or similar.
7. **Seeded and reseeded users.** Cadence's `users.id` is an autoincrement integer, so reseeding can reuse IDs for different people. Provider-side profiles and notification history keyed on those IDs would then belong to the wrong person. Consider a namespaced or stable external ID per environment, and separate provider environments for dev and prod.
8. **Real-time adds new infrastructure in both directions.** Providers bring their own sockets, so the CSP must allow their hosts. In-house real-time means SSE or polling, and there's none today. The map lists "Real-time delivery" as not yet specified, and refresh-on-navigation is the zero-cost baseline.
9. **Framework version mismatch.** Novu's `routerPush` docs show React Router examples, but Cadence is on `react-router` 8.3.0. Check that the provider packages' React and router peer ranges accept it.
10. **The ADR the ticket cites is missing.** `docs/adr/0006-one-sqlite-file-through-drizzle.md` is not in the repo, so the "one SQLite file" constraint is visible only in the code (`app/db/index.ts`).
11. **Pricing units differ** (messages, workflow runs, deliveries, notifications), so the per-unit prices are not directly comparable. One trigger to one recipient on one in-app channel is roughly one unit on each, but multi-step workflows count differently.

## In-house sketch (for comparison only)

- A Drizzle table `notifications`: `id`, `recipientUserId` (FK to `users.id`, `ON DELETE CASCADE`), `kind` (enum), `title`, `body`, `link` (an in-app path), `createdAt`, `readAt` (nullable), `archivedAt` (nullable). Index on `(recipientUserId, archivedAt, createdAt)`.
- A service in `app/lib/notifications.server.ts` with `notify(userId, kind, payload)`, called from the existing server-side event points (for example the refund and purchase flows). It runs inside the same transaction where it can.
- The root loader returns `unreadCount` for `getCurrentUserId(request)`. A bell in the layout links to `/notifications` or opens a popover backed by a fetcher. Marking items read or archived uses `<fetcher.Form>` actions.
- Freshness comes from navigation revalidation by default. Polling via `useRevalidator()` on an interval, or SSE, can be added later without changing the schema.
- It follows the `database-migrations` skill: a schema change, a generated migration, and a seed update.

## Sources (all read 2026-12-03)

- Knock pricing: https://knock.app/pricing (`dateModified` 2026-11-10)
- Knock React feed: https://docs.knock.app/in-app-ui/react/feed
- Knock message statuses: https://docs.knock.app/send-notifications/message-statuses
- Knock trigger API (inline identification): https://docs.knock.app/send-notifications/triggering-workflows/api
- Novu pricing: https://novu.co/pricing (no effective date, footer © 2026)
- Novu Inbox overview: https://docs.novu.co/platform/inbox/overview
- Novu production / HMAC: https://docs.novu.co/platform/inbox/prepare-for-production
- Novu click behavior / `routerPush`: https://docs.novu.co/platform/inbox/advanced-customization/notification-click-behavior
- Novu snooze: https://docs.novu.co/platform/inbox/features/snooze
- Novu self-hosting: https://docs.novu.co/community/self-hosting-novu/overview
- Novu license: https://github.com/novuhq/novu, https://github.com/novuhq/novu/blob/next/LICENSE-ENTERPRISE
- MagicBell pricing: https://www.magicbell.com/pricing (no date shown)
- MagicBell React: https://www.magicbell.com/docs/libraries/magicbell-react
- MagicBell in-app channel: https://www.magicbell.com/docs/channels/in_app
- MagicBell auth: https://www.magicbell.com/docs/api/authentication
- SuprSend pricing: https://www.suprsend.com/pricing (no date, "Summer 2026" badges)
- SuprSend React inbox: https://docs.suprsend.com/docs/inbox-react
- SuprSend feed / JWT / socket: https://docs.suprsend.com/docs/js-inapp-feed, https://docs.suprsend.com/docs/react-headless, https://docs.suprsend.com/docs/multi-tabs
- Cadence code: `package.json`, `app/lib/session.ts`, `app/routes/api.switch-user.ts`, `app/db/index.ts`, `app/db/schema.ts`

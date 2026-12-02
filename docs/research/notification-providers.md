# Research: hosted notification providers vs. building our own

Resolves issue #2 (map: #1). Researched 2026-12-02 against vendor docs and pricing pages. Prices and plan limits change often, so re-check the cited page before relying on a number.

## Question

Which options for delivering **Notifications** fit Cadence, and what does each one cost us? This compares Knock, Novu, MagicBell, Courier and SuprSend (the strongest alternative found) against building on our own SQLite/Drizzle database and Postmark email.

Cadence today:

- React Router 8.3 on `@react-router/serve`, which runs one long-lived Node process ([package.json](../../package.json)).
- One SQLite file through Drizzle.
- Email goes through Postmark's `/email` API on the `outbound` (transactional) Message Stream. In dev it writes to `.outbox/` (`app/lib/mailer.server.ts`).
- No scheduler and no background jobs.

## Comparison table

"Our build" means what we would have to write. It is not something that already exists.

| Dimension | Knock | Novu (Cloud) | MagicBell | Courier | SuprSend | Our build (SQLite + Postmark) |
|---|---|---|---|---|---|---|
| **React Notification Feed UI** | `@knocklabs/react`: `NotificationIconButton` (bell + badge), `NotificationFeedPopover`, `NotificationFeed`. Render overrides, `useNotifications` hook [1] | `@novu/react`: `<Inbox />` (Bell, Notifications, Preferences parts). Headless hooks are available. Supports React 19 [2] | `@magicbell/react`: `FloatingInbox`, `Inbox`, `UserPreferences`, toasts. No documented hooks [3] | `@trycourier/courier-react` v9: `<CourierInbox />`, toasts, preference center [4] | In-app feed. Branded on Free, unbranded from Essentials [5] | Build it ourselves: a bell in the sidebar, a list, unread count, mark-read and mark-all-read |
| **Real-time delivery** | WebSocket. CSP must allow Knock's hosts [1] | Yes. A separate WS service exists [2][6] | Not documented on the React page [3] | "Real-time" sync across devices. Transport not named [4] | Yes (vendor claim) | Either load on page navigation (loader) or add SSE from a resource route. `@react-router/serve` is one long-lived process, so in-memory fan-out works on a single instance |
| **Per-user preferences** | Per workflow, category, channel type and channel. Environment and tenant defaults. Hosted preference center. **No React preferences component**: build it on the API [7] | Global and per-workflow, per channel. "Critical" workflows can't be opted out. Preferences UI is built into `<Inbox />` [8] | `UserPreferences` component (per category, per channel) [3] | Topics with OPTED_IN, OPTED_OUT or REQUIRED. Hosted page and in-app preference center [9] | **Business plan ($250/mo) only** [5] | Own table, for example `notification_preferences(user_id, notification_type, channel, enabled)`, plus a settings page |
| **Email unsubscribe** | 1-click unsubscribe for "commercial" messages (`commercial_subscribed`) [7] | Not covered on the preferences page [8] | Not documented [10] | Unsubscribe links in templates. Ignored for REQUIRED topics [9] | Hosted preference page (Business) [5] | Postmark **Broadcast** streams need an unsubscribe link and add RFC 8058 one-click headers. Unsubscribes apply per stream [11][12]. Nudge emails would go on a new broadcast stream |
| **Email Channel / Postmark** | Yes, native Postmark channel with delivery and bounce webhooks. Stream can be overridden to `broadcasts` [13] | Yes, native Postmark provider. Can use Postmark templates [14] | **No native Postmark** (SES, Mailgun, SendGrid, Ping, SMTP). Postmark's SMTP would be the workaround [10] | Yes, Postmark listed [15] | Not verified | Already in place (`sendEmail`) |
| **SMS** | Yes (Twilio, Telnyx, ...) [16] | Yes (all plans) [17] | Twilio [15b] | Yes [15] | Yes, "unlimited channels" [5] | New integration, for example Twilio. Postmark doesn't send SMS |
| **Mobile / web push** | APNs, FCM [16] | Push on all plans [17] | APNs, FCM, Expo, Web Push [15b] | APNs, FCM, Expo. Device Tokens API [18] | Yes [5] | Web Push with VAPID (`web-push` npm + service worker). Native push only matters if we ship apps |
| **Batching / digests** | Batch step: fixed, dynamic or sliding window, per-key, up to 90 days. Renders 10 activities (100 on Enterprise) [19] | Digest step: regular or scheduled (cron, subscriber TZ). **Window capped by plan: Free 24h, Pro 7d, Team 90d** [20] | Not offered. Workflows have only `broadcast`, `wait`, `pause`, `abort` [21] | Batch and digest nodes in Journeys [22] | **Business plan only** [5] | Our own grouping query, plus a job that runs on a schedule |
| **Scheduled / delayed sends** | Delay step: fixed, dynamic, relative or time window. Max 365 days. Fires within about 1–5s [23] | Delay step. Scheduled digests [20] | `wait` command [21] | Delay node, ≤ 90 days per delay [22] | Yes (workflows) | **Needs new infrastructure**: a jobs table plus a polling loop or cron. We have none today |
| **Free tier** | 10k messages/mo [24] | 10k workflow runs/mo, 24h log retention [17] | 1k deliveries/mo [25] | 10k sends/mo [26] | 10k notifications/mo. No digests or preferences [5] | $0 beyond Postmark |
| **First paid tier** | Starter $250/mo: 50k messages, then $0.005 each [24] | Pro from $30/mo: 30k runs, then $1.20/1k [17] | Startup $249/mo: 50k deliveries, then $0.0025 [25] | Business $0.005/send from the first send (50k = $250) [26] | Essentials $100/mo, Business $250/mo [5] | Postmark email volume only |
| **Billing unit** | Message = 1 user × 1 channel. In-app counts. Triggers and preference-blocked sends are free [24] | Workflow run [17] | Delivery = 1 user × 1 channel [25] | Send. Preference-blocked sends still count [9] | Notification [5] | n/a |
| **Self-hosting** | No (not offered) [24] | Core is MIT, enterprise code is commercial [27]. Self-host needs MongoDB + 2× Redis + S3 + API/Worker/WS services [6]. Pricing page lists "Self-hosted (Enterprise)" [17] | No | No (not mentioned) [26] | Enterprise or BYOC (beta) [5] | It is self-hosted: all data stays in our SQLite |
| **User sync** | `PUT /v1/users/{id}` upsert, bulk identify, or inline at trigger. Only `id` required [28] | Inline in the trigger `to` (just-in-time upsert), Create/Update API, bulk 500/call. `@novu/api` [29] | User JWT generated server-side [3] | `POST /profiles/{id}` upsert or inline `to`. `@trycourier/courier` [18] | API / SDK | None: users are already in our DB |
| **Client auth** | Signed `userToken` ("enhanced security") from our server [1] | HMAC `subscriberHash` [2] | User JWT from our server [3] | JWT from our server, `signIn({userId, jwt})` [4] | — | Our existing session (`app/lib/session.ts`) |

## Notes per option

### Knock

- Covers every dimension except a prebuilt React preferences UI. Batching and delays are the most configurable of the group.
- Native Postmark channel, so our sender reputation and the `outbound` stream are kept [13].
- Free covers 10k messages/mo, then there is a jump to $250/mo [24].
- One trigger that sends in-app plus email bills 2 messages [24].
- Not self-hostable.

### Novu

- The cheapest paid step ($30/mo) [17].
- Open-source MIT core [27].
- `<Inbox />` ships preferences built in [2][8].
- Native Postmark [14].
- Digest windows are capped by plan, and Free is 24h. A daily digest fits Free, but a weekly digest needs Pro [20].
- Self-hosting is a heavy stack for a one-SQLite-file app: MongoDB Atlas M20+, two 8 GB Redis clusters, object storage and three services [6]. The pricing page also says self-hosted is an Enterprise option [17].

### MagicBell

- Inbox-first product.
- No native Postmark: SMTP is the only path [10].
- No batching or digest commands, only `broadcast`, `wait`, `pause` and `abort` ("more coming soon") [21].
- Smallest free tier (1k deliveries) [25].
- The weakest fit for the batching ("12 Students are back") need.

### Courier

- Pure pay-as-you-go at $0.005/send, with no monthly floor once past the free tier [26].
- Postmark is supported [15].
- Preferences have REQUIRED topics [9].
- Journeys have delay, batch and digest nodes [22].
- Preference-blocked sends still count toward usage [9].
- Not self-hostable.

### SuprSend (alternative)

- Price competitive at Essentials ($100/mo).
- Batching, digests and user preferences are **Business-only ($250/mo)** [5]. That makes it a poor fit at our scale.

### Building our own on SQLite + Postmark

What we already have:

- The user table and session.
- Postmark email with a dev outbox (`app/lib/mailer.server.ts`).
- A sidebar to hang a bell on (`app/components/sidebar.tsx`).

What we'd need to add:

1. **`notifications` table** (recipient, type, payload, `read_at`, `created_at`) and a Drizzle migration. This drives the Notification Feed, the unread count and mark-all-read. Retention is a `DELETE` on age.
2. **Feed UI**: a sidebar bell with a badge, plus a popover or page. Loaders already give us "fresh on navigation". Real-time is optional: an SSE resource route fed by an in-process emitter works because `@react-router/serve` is a single long-lived process. It would break if we ever ran more than one instance.
3. **Preferences table and settings page**, keyed by Notification type × Channel.
4. **Email unsubscribe**: send non-transactional mail (for example nudges) on a new Postmark Broadcast stream. Postmark then adds the unsubscribe link and the one-click headers, and keeps per-stream suppressions [11][12]. Our `postmarkTransport` currently hard-codes `MessageStream: "outbound"`, so it would need a stream parameter.
5. **Background work**: delays, digests, and "Student stalled" nudges all need something that runs without a request. Today nothing does. Options:
   - A `jobs` table polled by a `setInterval` in the server process.
   - An external cron hitting a protected route.

   This is the biggest new piece. Every hosted provider gives it to us. Note, though, that detecting "a Student is back" or "stalled" happens in our app in either case: providers only deliver what we trigger.
6. **SMS and push**: each is a separate provider integration (for example Twilio, or Web Push with VAPID keys and a service worker). Only worth it if the map decides to add those Channels.

## What this means for the build-vs-buy decision

- **The deciding factor is background jobs, not the feed.** A feed, unread count and preferences on SQLite are small, ordinary CRUD in this codebase. Delays, digests and nudges need a scheduler we don't have. Buying a provider mostly means buying that scheduler plus delivery tracking.
- **Postmark survives in every viable hosted option except MagicBell.** Knock, Novu and Courier all plug in our existing Postmark server token [13][14][15]. Choosing a provider does not force an email migration.
- **Pricing at our scale splits into three shapes:**
  - Free tiers of about 10k/mo (Knock, Novu, Courier).
  - A cheap step-up (Novu $30/mo).
  - A steep step-up (Knock and MagicBell at about $250/mo).

  Usage-based Courier sits between these. Knock and MagicBell bill per user × channel, so a Notification sent both in-app and by email costs double.
- **Feature fit for the candidate Notifications:**
  - Batching ("12 Students are back") rules out MagicBell, and SuprSend below $250/mo.
  - Weekly digests rule out Novu Free.
  - Only Novu and MagicBell ship a prebuilt React preferences UI that works with no extra build. Courier's in-app preference center also qualifies. Knock needs a custom one.
- **Self-hosting is effectively "build our own".** Self-hosting Novu would put MongoDB and Redis next to a single SQLite file. That is far more infrastructure than the rest of the app.
- **Lock-in and data residency:** with any hosted provider, Notification history lives outside our DB. User data must be synced, either upserted inline at trigger time (Knock, Novu, Courier) or ahead of time. The client also needs a server-signed token (HMAC or JWT) per user.
- **SMS and push are not differentiators.** Every provider except MagicBell's email gap covers them. In our build, each is one more vendor integration. Defer it until the "More Channels" question is answered.

Open questions this research did not settle:

- Whether a Knock batch counts as 1 message or N.
- Courier's per-plan gating of digest and batch.
- SuprSend's Postmark support.

Check these with the vendor if one becomes the front-runner.

## Sources

1. Knock React feed: https://docs.knock.app/in-app-ui/react/feed
2. Novu Inbox overview: https://docs.novu.co/platform/inbox/overview
3. MagicBell React library: https://www.magicbell.com/docs/libraries/magicbell-react
4. Courier in-app Inbox: https://www.courier.com/docs/in-app/overview.md
5. SuprSend pricing: https://www.suprsend.com/pricing
6. Novu self-hosting overview: https://docs.novu.co/community/self-hosting-novu/overview
7. Knock preferences: https://docs.knock.app/preferences/overview
8. Novu preferences: https://docs.novu.co/platform/concepts/preferences
9. Courier preferences: https://www.courier.com/docs/recipients/preferences/overview.md
10. MagicBell email channel: https://www.magicbell.com/docs/channels/email
11. Postmark, unsubscribe links: https://postmarkapp.com/support/article/1208-how-to-add-an-unsubscribe-link
12. Postmark, List-Unsubscribe header: https://postmarkapp.com/support/article/1299-how-to-include-a-list-unsubscribe-header
13. Knock + Postmark: https://docs.knock.app/integrations/email/postmark
14. Novu + Postmark: https://docs.novu.co/platform/integrations/email/postmark
15. Courier docs home (provider FAQ lists Postmark): https://www.courier.com/docs
    - 15b. MagicBell docs home (channel and provider list): https://www.magicbell.com/docs
16. Knock integrations overview: https://docs.knock.app/integrations/overview
17. Novu pricing: https://novu.co/pricing
18. Courier recipients and profiles: https://www.courier.com/docs/recipients/overview.md
19. Knock batch function: https://docs.knock.app/designing-workflows/batch-function
20. Novu digest step: https://docs.novu.co/platform/workflow/add-and-configure-steps/configure-action-steps/digest
21. MagicBell workflows: https://www.magicbell.com/workflows
22. Courier Journeys: https://www.courier.com/docs/journeys/overview.md
23. Knock delay function: https://docs.knock.app/designing-workflows/delay-function
24. Knock pricing and FAQ: https://knock.app/pricing
25. MagicBell pricing: https://www.magicbell.com/pricing
26. Courier pricing: https://www.courier.com/pricing
27. Novu repository (MIT core, enterprise license): https://github.com/novuhq/novu
28. Knock identifying recipients: https://docs.knock.app/managing-recipients/identifying-recipients
29. Novu subscribers: https://docs.novu.co/platform/concepts/subscribers

# Hosted provider for Cadence's in-app Notification feed

Research for issue #2 (map #1). Compares hosted notification providers for a live
in-app **Notification** feed in Cadence: bell + dropdown, read/unread, mark all read,
no preferences in v1, email (Postmark) later.

Sources are the vendors' own pricing pages and docs, read on 2026-12-15. Where a
claim comes from a vendor's `llms-full.txt` docs dump, the cited URL is the docs
page that the dump marks as its source.

## Recommendation: Knock

Knock covers every standing criterion with the fewest caveats for Cadence:

1. **Styling we control.** `@knocklabs/react` ships a drop-in `NotificationIconButton`
   + `NotificationFeedPopover` and also documented headless hooks (`useKnockFeed`,
   `useNotifications`, `useNotificationStore`). We can build the bell and dropdown
   from shadcn `Popover`/`Button` + Tailwind and use Knock only for state, real time
   and read actions.
2. **Free tier fits dev and an early launch.** 10,000 messages/month, unlimited
   feeds, channels, team members and stored profiles, with no branding caveat on the
   pricing page.
3. **Postmark is a native Knock email channel.** When email moves later, we paste
   the Postmark server API key into a Knock channel, so we keep our Postmark account.
4. **Auth model maps cleanly onto Cadence's server.** The server signs an RS256 JWT per
   user with `signUserToken` from `@knocklabs/node`. That fits a React Router loader.
5. **Fan-out has two levels.** Up to 1,000 recipients per trigger call, and object
   **subscriptions** when Knock should own the group (e.g. "all Platform Admins").

**Runner-up: Novu.** Its free tier is similar (10k workflow runs/month), its
Inbox `appearance` prop accepts Tailwind class strings per element, and it is
open source, so we could self-host it. It loses on two points. The free tier has
Novu branding in the Inbox, and its client auth changed recently: HMAC
`subscriberHash` is deprecated in favour of subscriber tokens. Some of Novu's own
docs still show the old flow.

Courier is close: Postmark backend, JWT auth, a good headless SDK. But its free plan
doesn't say whether Inbox is included. SuprSend's free feed carries SuprSend branding,
and it caps triggers at 100 recipients. MagicBell's free tier is only 1,000
deliveries/month and it has no native Postmark integration.

## Comparison

| | Knock | Novu | Courier | SuprSend | MagicBell |
|---|---|---|---|---|---|
| Free tier | 10k messages/mo; unlimited feeds, channels, seats, profiles | 10k workflow runs/mo; 5 workflows; 3 seats; Inbox retention 30 days; Novu branding | 10k sends/mo (Developer); Inbox not listed on the plan | 10k notifications/mo; feed shows SuprSend branding | 1,000 deliveries/mo (counted per channel); 1 project |
| First paid tier | Starter $250/mo (50k) | Pro $30/mo (30k runs) | Business $0.005/send, from send 1 | Essentials $100/mo (50k) | Startup $249/mo (50k) |
| React drop-in | `@knocklabs/react`: `NotificationIconButton`, `NotificationFeedPopover`, `NotificationFeed` | `@novu/react`: `<Inbox>` | `@trycourier/courier-react`: `CourierInbox`, `CourierInboxPopupMenu` | `@suprsend/react`: `Inbox`, `NotificationFeed` | `@magicbell/react`: `FloatingInbox`, `Inbox` |
| Theming the drop-in | `--rnf-*` CSS variables, replace CSS (`rnf-` classes), `renderItem` | `appearance` prop: variables, per-element class strings (Tailwind OK), icons | Light/dark themes, render slots (`header`, `listItem`, ...) | `theme` object per part, custom renderers | `--magicbell-*` CSS variables, `.magicbell--*` classes, `ItemComponent` |
| Headless | Yes, hooks plus `@knocklabs/client` | Yes, `useNotifications`, `useCounts` | Yes, store with `readAllMessages()` | Yes, `@suprsend/react-core`, `@suprsend/web-sdk` | API plus `magicbell-js` |
| Node server SDK | `@knocklabs/node` | `@novu/api` | `@trycourier/courier` | `@suprsend/node-sdk` | `magicbell-js` |
| Client auth | RS256 JWT signed with the signing key (`signUserToken`), when enhanced security is on | Subscriber token from `novu.subscribers.tokens.create` (HMAC deprecated) | JWT from `auth.issueToken` with scopes | ES256 JWT signed with the signing key, when enhanced security is on | HS256 User JWT signed with the project secret |
| Real time | WebSocket | WebSocket | Built in (hosted) | Socket | Ably-based realtime |
| Mark all read | `feedClient.markAllAsRead()` | `novu.notifications.readAll()` | `readAllMessages()` | `markAllAsRead()` | "Mark all notifications read" endpoint |
| Many recipients | ≤1,000 per trigger; object subscriptions | Topics (≤100k subscribers each); bulk trigger ≤100 events | Lists, Audiences, bulk jobs | ≤100 per trigger; lists, object subscriptions | Broadcast ≤1,000 recipients |
| Postmark as email backend | Yes, native channel | Yes, integration | Yes, "keep your provider" | Yes, email vendor | Not native (SMTP only, inferred) |

## Provider findings

### Knock

- **Free tier.** $0: up to 10,000 messages, unlimited delivery channels, team members
  and stored profiles, "unlimited feeds per recipient" with the Feed API and prebuilt
  components. Starter costs $250/mo and includes 50,000 messages, then $0.005 each.
  [knock.app/pricing](https://knock.app/pricing)
- **React.** `@knocklabs/react` has the `NotificationFeedPopover`, `NotificationFeed`
  and `NotificationIconButton` components. The older package was `@knocklabs/react-notification-feed`.
  [docs](https://docs.knock.app/in-app-ui/react/overview)
- **Styling.** Override the `--rnf-*` CSS variables, or drop Knock's stylesheet,
  because "all feed classes are unique and start with `rnf-`". Replace cells with
  `renderItem`. Set `colorMode="dark"` on the provider for dark mode.
  [docs](https://docs.knock.app/in-app-ui/react/feed)
- **Headless.** `useNotifications(knock, feedChannelId, options)` and
  `useNotificationStore(feedClient)` return `items` and `metadata.unread_count`.
  `feedClient.markAsRead(item)` and `feedClient.markAllAsRead()` handle read state.
  A headless UI must call `feedClient.markAllAsSeen()` itself, because only the
  prebuilt popover does that automatically.
  [docs](https://docs.knock.app/in-app-ui/react/headless/feed)
- **Real time.** The feed uses WebSockets. `auto_manage_socket_connection` closes
  them in inactive tabs. CSP must allow Knock's socket hosts.
  [docs](https://docs.knock.app/in-app-ui/react/feed)
- **Client auth.** The public API key alone can act as any user until **enhanced
  security mode** is on. With it on, the server signs an RS256 JWT with the private
  signing key. The token needs a `sub` claim, and `iat` and `exp` are recommended.
  Use `signUserToken` from `@knocklabs/node`. It reads the key from `KNOCK_SIGNING_KEY`,
  and `expiresInSeconds` defaults to 3600. Pass the token as `userToken` to
  `KnockProvider`, and refresh it with `onUserTokenExpiring`.
  [docs](https://docs.knock.app/in-app-ui/security-and-authentication)
- **Node trigger.** `new Knock({ apiKey })`, then
  `knock.workflows.trigger(key, { recipients, data })`.
  [docs](https://docs.knock.app/getting-started/quick-start/general)
- **Many recipients.** "You can trigger a workflow for up to 1000 recipients at a
  time". For more, use subscriptions.
  [docs](https://docs.knock.app/send-notifications/triggering-workflows/api)
  With subscriptions, one trigger on an object fans out to every subscriber, and
  Knock dedupes them. There is no upper bound on subscribers. The API manages 100
  recipients per call, and nesting goes 2 levels deep.
  [docs](https://docs.knock.app/concepts/subscriptions)
- **Email via Postmark.** "Knock integrates with Postmark to send email notifications."
  Settings: the Postmark server API key and a From address. Optional: a delivery-status
  webhook, sandbox mode, and tracking.
  [docs](https://docs.knock.app/integrations/email/postmark)

### Novu

- **Free tier.** $0: 10,000 workflow runs/mo, all channels including the in-app
  Inbox, Inbox retention of 30 days, activity feed retention of 24 hours, unlimited
  subscribers, 5 workflows, 2 environments, 3 team members. Pro costs $30/mo (30k runs),
  Team $250/mo. [novu.co/pricing](https://novu.co/pricing)
  Only paid plans can remove the Novu branding from the Inbox and emails.
  [docs](https://docs.novu.co/platform/inbox/prepare-for-production)
- **React and styling.** `@novu/react` `<Inbox>` takes an `appearance` prop with
  `baseTheme`, `variables` (design tokens), `elements` (per-element class strings or
  style objects, and "you can pass Tailwind CSS classes"), and `icons`.
  [docs](https://docs.novu.co/platform/inbox/configuration/styling)
- **Headless.** The `@novu/react` hooks `useNotifications` and `useCounts` handle
  state and real-time updates while "you handle the layout, styling, and interactions".
  [docs](https://docs.novu.co/platform/inbox/headless-mode)
  `novu.notifications.readAll()` marks all as read, and `@novu/js` keeps a WebSocket
  open for live updates.
  [docs](https://docs.novu.co/.mintlify/skills/inbox-integration/references/headless-inbox-examples)
- **Client auth.** Use **subscriber tokens**. A backend route calls
  `novu.subscribers.tokens.create({}, user.id)` with `@novu/api`, and `<NovuProvider tokenEndpoint=...>`
  fetches the token. New Production environments require signed tokens.
  "HMAC encryption (`subscriberHash` and `contextHash`) is deprecated."
  [docs](https://docs.novu.co/platform/inbox/prepare-for-production)
- **Node trigger.** `novu.trigger({ workflowId, to, payload })` via `@novu/api`.
- **Many recipients.** Topics hold up to 100,000 subscribers each, and one event is
  created per subscriber. [docs](https://docs.novu.co/platform/concepts/topics)
  Bulk trigger sends up to 100 events per request.
  [docs](https://docs.novu.co/.mintlify/skills/trigger-notification/references/best-practices)
- **Email via Postmark.** Postmark is in the integrations list.
  [docs](https://docs.novu.co/platform/integrations)

### Courier

- **Free tier.** The Developer plan is free for 10,000 sends/mo, and a multi-channel
  send counts as one send. Business costs $0.005 per send, "including the first 10,000".
  [courier.com/pricing](https://www.courier.com/pricing)
  The pricing page does not say whether Inbox is on the Developer plan. The docs say
  every API key "ships with the Courier Inbox provider already configured".
  [docs](https://www.courier.com/docs/guides/add-an-inbox-to-react)
- **React.** `@trycourier/courier-react` provides `CourierInbox` and
  `CourierInboxPopupMenu`, which has a bell with an unread badge. Live updates and
  cross-device read sync are built in. Theming gives light and dark themes plus
  custom renderers. [docs](https://www.courier.com/docs/guides/add-an-inbox-to-react)
- **Headless.** Render slots (`header`, `listItem`, `emptyState`, ...) replace parts
  of the inbox. You can also build your own UI from the SDK store, which has
  `readAllMessages()` for mark all read.
  [docs](https://www.courier.com/docs/in-app/build-a-custom-inbox)
- **Client auth.** The server calls `client.auth.issueToken({ scope: "user_id:<id> inbox:read:messages inbox:write:events", expires_in })`
  with `@trycourier/courier`. [docs](https://www.courier.com/docs/guides/add-an-inbox-to-react)
- **Many recipients.** Lists, Audiences, and bulk jobs ("sends one message to many
  users"). [docs](https://www.courier.com/docs/api-reference/bulk/add-users)
- **Email via Postmark.** "It sends through the Resend, SendGrid, Postmark, or SES
  account you already have."
  [docs](https://www.courier.com/docs/guides/keep-your-email-provider)

### SuprSend

- **Free tier.** 10,000 notifications/mo and unlimited channels. The in-app feed shows
  SuprSend branding. Essentials costs $100/mo (50k) and removes the branding.
  [suprsend.com/pricing](https://www.suprsend.com/pricing)
- **React.** `@suprsend/react` provides `Inbox` and `NotificationFeed`. Customisation
  covers `theme`, tabs (`stores`) and custom rendering.
  [docs](https://docs.suprsend.com/docs/react-customising-feed)
  Headless options are `@suprsend/react-core` and `@suprsend/web-sdk`. The feed client
  has `initializeSocketConnection()` for real time, and `markAllAsRead()`.
  [docs](https://docs.suprsend.com/docs/js-inapp-feed)
- **Client auth.** The public key alone is insecure. **Enhanced security mode**
  requires a signed user token: an ES256 JWT signed with the workspace signing key.
  [docs](https://docs.suprsend.com/docs/client-authentication)
- **Many recipients.** "You can pass up to 100 recipients in a single workflow
  trigger." Lists and broadcasts cover larger groups.
  [docs](https://docs.suprsend.com/docs/go-trigger-workflow-from-api)
- **Email via Postmark.** Postmark is a supported email vendor.
  [docs](https://docs.suprsend.com/docs/postmark)
- **Node SDK.** `@suprsend/node-sdk`.

### MagicBell

- **Free tier.** Builder is $0 for 1,000 deliveries/mo, "summed across channels",
  with unlimited users and 1 project. Startup costs $249/mo (50k).
  [magicbell.com/pricing](https://www.magicbell.com/pricing)
- **React.** `@magicbell/react` provides `ContextProvider`, `FloatingInbox` and
  `Inbox` (with `ItemComponent`). Styling uses `--magicbell-*` CSS variables and
  `.magicbell--*` classes. No hooks are documented on that page.
  [docs](https://www.magicbell.com/docs/libraries/magicbell-react)
- **Client auth.** A User JWT signed with HS256 using the project secret key, with
  claims `api_key` and `user_external_id` and/or `user_email`.
  [docs](https://www.magicbell.com/docs/api/authentication/user)
- **API.** Has a "Mark all notifications read" endpoint. Broadcast `recipients` are
  capped at 1,000. Realtime runs over Ably connections.
  [docs](https://www.magicbell.com/docs/api/reference)
  The Node package is `magicbell-js`, and `broadcasts.createBroadcast` sends a
  notification. [docs](https://www.magicbell.com/docs/libraries/magicbell-js)
- **Email.** The docs list SendGrid, Mailgun, Amazon SES, Ping Email and SMTP, with
  no Postmark. [docs](https://www.magicbell.com/docs/api/reference)
  Postmark could probably be reached through the SMTP provider, but that is
  inferred, not documented.

## Facts later tickets depend on (Knock)

- **Packages.** `@knocklabs/react` (client) and `@knocklabs/node` (server).
- **Env vars.** A secret API key (server), a public API key and the in-app feed
  channel id (client), and `KNOCK_SIGNING_KEY` (server, for user tokens).
- **Identity.** The JWT `sub` is the recipient id, which should be the Cadence user id.
  With the DevUI user switcher, the loader must re-sign a token for whichever user is
  in the session. Calling `authenticate` again with the new token restarts the socket.
  Knock's docs suggest matching the token's lifetime to the session's.
- **Turn on enhanced security mode** in every environment that holds real users.
  Without it, the public key can read any user's feed.
- **Recipients** can be passed inline (id, name, email) on trigger, so no separate
  identify call is required first ([inline identification](https://docs.knock.app/managing-recipients/identifying-recipients#inline-identification)).
  Up to 1,000 per trigger. For role-wide groups,
  either fan out in Cadence or use object subscriptions.
- **Unseen and unread are different.** The bell badge can show `unseen_count` or
  `unread_count`. "Mark all read" is `feedClient.markAllAsRead()`.
- **Free tier.** 10k messages/mo. One in-app Notification to one person is one message.

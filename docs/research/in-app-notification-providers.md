# In-app notification providers: free-tier comparison

Issue: petmetic/ai-software-factories#2. Date checked: 2026-11-17.
Sources are each provider's own pricing page, docs and (for Novu's license) GitHub repo. No recommendation is made here; the choice is a separate ticket.
"Not stated" means the primary page fetched did not say; it does not mean the feature is absent. Page text was read through a summarising fetch tool, so verify any figure you will rely on against the linked page.

## Comparison

| | Novu | Knock | Courier | MagicBell |
|---|---|---|---|---|
| Free plan limit | 10,000 workflow runs/mo, 5 workflows, 2 environments, 3 team members, unlimited subscribers | 10,000 messages/mo, 500 guide recipients, unlimited profiles/team/workflows | 10,000 sends/mo (one template to one recipient = one send) | 1,000 deliveries/mo (each channel counts), unlimited users, 1 project |
| Retention on free | Activity feed 24 hours | Logs 30 days; feed retention unlimited, configurable | Not stated | Not stated |
| Beyond the limit | Free-tier behavior not stated; Pro lists $1.20 per 1K extra runs | No hard cap; Knock contacts you about adding billing. Starter ($250/mo) is $0.005/extra message | Not stated for free; Business is $0.005/send including the first 10,000 | Free rate not stated; extra deliveries charged per use. Startup ($249/mo, 50k) is $0.0025/extra |
| React inbox | `Inbox` in `@novu/react` | `NotificationIconButton` + `NotificationFeedPopover` in `@knocklabs/react` | `CourierInbox` in `@trycourier/courier-react` | `Inbox` in `@magicbell/react` |
| Headless / custom UI | Not covered on the pages read | Not covered on the page read; `@knocklabs/client` linked; `renderItem` and CSS customisation | Custom views and low-level APIs mentioned, no named headless mode | `ItemComponent` prop; headless hooks not covered on the page read |
| Node SDK | `@novu/api` | `@knocklabs/node` | `@trycourier/courier` (Node 20+) | `magicbell-js` |
| Self-host / OSS | Yes. Core MIT, `/enterprise` dir commercial. Pricing page ties "Self-hosted" to Enterprise | Not stated | Not stated | Not stated |
| User identity | `subscriberId` (our user id); auto-created if new | `user={{ id }}` on `KnockProvider`; optional signed `userToken` | `userId` plus server-minted JWT scoped `user_id:<id>` | Server-minted User JWT; external ID (our user_id) or email |

## Novu

Novu Cloud's free plan allows 10,000 workflow runs a month with unlimited subscribers, but only 24 hours of activity-feed retention and 3 team members. The pricing page does not say what happens to Free once runs are exceeded. Novu is open core: the repo core is MIT, the `/enterprise` folder is under a commercial license, and docs describe self-hosting with Redis, MongoDB and S3-compatible storage (some Cloud-managed Inbox features are not available when self-hosted). The React `Inbox` takes our user id directly as `subscriberId`, so no server token step is documented on the quickstart page.

```tsx
// client
import { Inbox } from '@novu/react';
<Inbox applicationIdentifier={APP_ID} subscriberId={user.id} routerPush={(p) => navigate(p)} />

// server
import { Novu } from '@novu/api';
const novu = new Novu({ secretKey: process.env.NOVU_SECRET_KEY });
await novu.trigger({ workflowId: 'lesson-published', to: { subscriberId: user.id }, payload: { title } });
```

Sources: https://novu.co/pricing, https://docs.novu.co/platform/quickstart/react, https://docs.novu.co/platform/sdks/server/typescript, https://docs.novu.co/community/self-hosting-novu/overview, https://github.com/novuhq/novu

## Knock

Knock's free plan includes 10,000 messages a month with unlimited stored profiles, team members and workflows; logs are kept 30 days and feed retention is unlimited by default. It does not hard-cap: going over triggers a conversation about billing. Starter is $250/month. Knock ships prebuilt React feed components; by default anyone with the feed channel ID can read the feed, so production use should enable enhanced security and pass a signed `userToken`. The pages read do not mention self-hosting or open source.

```tsx
// client
<KnockProvider apiKey={PUBLIC_KEY} user={{ id: user.id }}>
  <KnockFeedProvider feedId={FEED_CHANNEL_ID}>
    <NotificationIconButton ref={ref} onClick={toggle} />
    <NotificationFeedPopover buttonRef={ref} isVisible={open} onClose={close} />
  </KnockFeedProvider>
</KnockProvider>

// server (v1 SDK; shape per migration guide, not verbatim)
import Knock from '@knocklabs/node';
const knock = new Knock(); // reads KNOCK_API_KEY
await knock.workflows.trigger('lesson-published', { recipients: [user.id], data: { title } });
```

Sources: https://knock.app/pricing, https://docs.knock.app/in-app-ui/react/feed, https://docs.knock.app/developer-tools/migration-guides/node, https://docs.knock.app/api-reference/workflows/trigger

## Courier

Courier's free (Developer) plan gives 10,000 sends a month, where one template to one recipient is one send regardless of channels. The pricing page does not state free-tier users, retention, whether Inbox is on the free plan, or the behavior at the limit; Business is $0.005 per send including the first 10,000. Courier Inbox needs a short-lived JWT minted by our server via `POST /auth/issue-token` with scope `user_id:<id> inbox:read:messages inbox:write:events`; setting `expires_in` is advised, and SDKs do not refresh tokens. The pages read do not mention self-hosting.

```tsx
// client
const courier = useCourier();
useEffect(() => { courier.shared.signIn({ userId: user.id, jwt }); }, []);
return <CourierInbox />;

// server
import Courier from '@trycourier/courier';
const client = new Courier(); // COURIER_API_KEY
await client.send.message({ message: { to: { user_id: user.id }, template: 'nt_...', data: { title } } });
```

Sources: https://www.courier.com/pricing, https://www.courier.com/docs/platform/inbox/inbox-overview, https://www.courier.com/docs/platform/inbox/authentication, https://www.courier.com/docs/sdk-libraries/node

## MagicBell

MagicBell's free Builder plan is the smallest: 1,000 deliveries a month, where each channel a notification reaches counts as a delivery, with unlimited users and 1 project. Retention and free overage rate are not stated; Startup is $249/month for 50,000 deliveries. The React `Inbox` is configured with a User JWT generated on our server (`token` prop on the context provider). Users are keyed by external ID (our user_id, immutable once set) or email; the docs recommend external IDs. The Node SDK example for creating a notification was not retrieved (the docs page was truncated in the fetch), so verify it in the `magicbell-js` docs. Self-hosting is not mentioned in the pages read.

```tsx
// client
import Provider from '@magicbell/react/context-provider';
import Inbox from '@magicbell/react/inbox';
<Provider token={userJwt}><Inbox /></Provider>

// server: client setup only, per magicbell-js docs
import { Client } from 'magicbell-js/project-client';
const client = new Client({ token: process.env.MAGICBELL_TOKEN });
```

Sources: https://www.magicbell.com/pricing, https://www.magicbell.com/docs/libraries/magicbell-react, https://www.magicbell.com/docs/quick-start/choosing-an-identifier, https://www.magicbell.com/docs/libraries/magicbell-js

## Gaps to verify before deciding

- Novu free-tier overage behavior; Courier free-tier users, retention, Inbox inclusion and limit behavior; MagicBell free retention.
- Whether Knock, Courier or MagicBell offer any self-host option (not stated in pages read).
- Headless/hook APIs for each provider.
- MagicBell Node call for creating a notification.
- This file lives in `docs/research/`: the repo had no existing convention for research notes.

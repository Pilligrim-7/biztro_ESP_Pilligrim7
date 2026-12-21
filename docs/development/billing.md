# Billing and Subscription Workflow

Biztro uses the Better Auth Stripe plugin for organization-scoped subscriptions.
The billing flow is centered on the active organization: checkout, Stripe portal
access, Pro entitlement checks, and plan/status synchronization all use the
organization id as the subscription `referenceId`.

## Codepaths

- `src/lib/auth.ts`
  - Initializes `Stripe` with `apiVersion: Stripe.API_VERSION`.
  - Registers the Better Auth Stripe plugin.
  - Creates Stripe customers on signup.
  - Defines the `BASIC` and `PRO` subscription plans.
  - Authorizes subscription management for organization `owner` and `admin`
    members through `authorizeReference`.
- `src/lib/auth-client.ts`
  - Adds the Better Auth Stripe client plugin with subscriptions enabled.
- `src/app/api/auth/[...all]/route.ts`
  - Exposes Better Auth's Next.js handler, including Stripe webhook routes.
- `src/app/dashboard/settings/billing/*`
  - Renders the billing page, checkout CTA, Pro plan status, and Stripe portal
    button.
- `src/server/actions/subscriptions/*`
  - Reads active subscriptions and creates Stripe billing portal sessions.
- `src/server/actions/user/queries.ts`
  - `isProMember()` is the server-side source of truth for Pro entitlement.

## Required configuration

Set the environment variables validated in `src/env.mjs`:

- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `NEXT_PUBLIC_STRIPE_PRICE_PRO_MONTHLY`
- `NEXT_PUBLIC_STRIPE_PRICE_PRO_YEARLY`

The current Better Auth Stripe plan configuration in `src/lib/auth.ts` also
reads `NEXT_PUBLIC_STRIPE_PRICE_BASIC` for the `BASIC` plan price id. Keep that
value populated when subscriptions are enabled, or update the plan config and
env schema together if the free plan should not have a Stripe price.

Billing UI access is feature-flagged:

- `FLAGS_ENABLE_SUBSCRIPTIONS=1` enables the billing page flow.

Without the flag, `/dashboard/settings/billing` renders the same warning state
used for unauthorized users.

## Local Stripe webhook setup

Use the repo script to forward Stripe webhooks to Better Auth:

```sh
bun run stripe:listen
```

That script runs:

```sh
stripe listen --forward-to localhost:3000/api/auth/stripe/webhook
```

Copy the webhook signing secret from the Stripe CLI output into
`STRIPE_WEBHOOK_SECRET`.

## Checkout flow

1. The owner opens `/dashboard/settings/billing`.
2. `BillingPage` loads:
   - `subscriptionsEnabled()`
   - `getCurrentMembershipRole()`
   - `isProMember()`
   - `getItemCount()`
   - `getCurrentOrganization()`
3. Owners on the Basic plan see `BasicPlanView`.
4. `BasicPlanView` calls `authClient.subscription.upgrade()` with:
   - `plan: "PRO"`
   - `annual: true` for yearly billing, otherwise monthly
   - `referenceId: activeOrganization.id`
   - success and cancel URLs set to `/dashboard/settings/billing`
5. Better Auth creates the Stripe checkout session using the plan price ids from
   `src/lib/auth.ts`.

The UI currently restricts the billing page to organization owners. The server
plugin authorization accepts owners and admins if the subscription API is called
directly.

## Stripe customer portal flow

Pro organizations see `ProPlanView`, which reads the active subscription with
`getCurrentSubscription(organizationId)`.

The "Ir a Portal Clientes" button calls `createStripePortal(referenceId)`, which:

- calls `auth.api.createBillingPortal()`
- returns the Stripe portal URL
- updates the `organization-${referenceId}-subscription` and
  `subscription-current` cache tags
- logs failures to Sentry with the `billing-portal` tag

## Entitlements and limits

Use `isProMember()` for server-side Pro checks. Client plan state is only UX.

`isProMember()` returns `true` when:

- Better Auth reports an active or trialing `PRO` subscription for the active
  organization, or
- the organization status is `SPONSORED`.

When an active Stripe subscription exists and the organization is not sponsored,
`isProMember()` also syncs the organization `plan` and `status` fields from the
subscription.

Basic plan limits are defined in `src/app/config.ts`:

- `menuLimit: 1`
- `itemLimit: 10`
- `mediaLimit: 20`

Important gated codepaths:

- `src/server/actions/menu/mutations.ts`
  - `createMenu()` and `duplicateMenu()` enforce the Basic menu limit.
- `src/server/actions/item/mutations.ts`
  - item creation and bulk item creation enforce the Basic item limit.
- `src/server/actions/item/translations.ts`
  - menu and product translation actions require Pro.
- `src/server/actions/menu-import/mutations.ts`
  - creating a full menu from an imported file requires Pro.

## Operational notes

- The `PRO` plan has a 30-day trial in the Better Auth Stripe configuration.
- `SPONSORED` organizations bypass Stripe subscription checks and render a
  sponsored Pro state in the billing page.
- Public menus render only for organizations with `ACTIVE`, `TRIALING`, or
  `SPONSORED` statuses; see `src/app/[subdomain]/page.tsx` and
  `src/server/actions/menu/queries.ts`.
- Because the Stripe client uses `Stripe.API_VERSION`, upgrading the `stripe`
  package can change the pinned API version. After upgrading Stripe or
  `@better-auth/stripe`, verify checkout, portal creation, and webhook delivery
  together.

## Troubleshooting

### Billing page shows the owner warning for an owner

Check `FLAGS_ENABLE_SUBSCRIPTIONS=1`. The page uses the same warning branch when
the feature flag is disabled and when the user is not an owner.

### Checkout fails immediately

Verify:

- the user has an active organization selected
- `NEXT_PUBLIC_STRIPE_PRICE_PRO_MONTHLY` and
  `NEXT_PUBLIC_STRIPE_PRICE_PRO_YEARLY` match real Stripe prices
- `NEXT_PUBLIC_STRIPE_PRICE_BASIC` is set or the Basic plan config has been
  changed intentionally
- the active organization id is passed as `referenceId`

### Webhooks do not update subscription state locally

Verify:

- `bun run stripe:listen` is running
- the Stripe CLI forwards to `/api/auth/stripe/webhook`
- `STRIPE_WEBHOOK_SECRET` matches the current Stripe CLI forwarding session
- the checkout was created for the same Stripe account as the webhook listener

### Pro features remain locked after checkout

Check whether `auth.api.listActiveSubscriptions()` returns an `active` or
`trialing` subscription for the organization id. Then re-open the billing page or
trigger a server refresh so the `organization-${id}-subscription` and
`subscription-current` cache tags are refreshed.

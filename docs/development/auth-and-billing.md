# Auth and Billing Workflow

Biztro uses Better Auth for user sessions, organizations, invitations, and
Stripe-backed organization subscriptions. The runtime entrypoint is
`src/app/api/auth/[...all]/route.ts`, which delegates all `GET` and `POST`
requests to the Better Auth handler configured in `src/lib/auth.ts`.

## Architecture

- `src/lib/auth.ts` defines the server-side Better Auth instance.
- `src/lib/auth-client.ts` exposes the matching browser client plugins for
  organization state and Stripe subscription actions.
- `prisma/models/auth.prisma` stores Better Auth models, including
  `User.stripeCustomerId`, `Session.activeOrganizationId`, and
  `Subscription.referenceId`.
- `src/server/actions/user/*` wraps organization, member, permission, and
  entitlement reads around `auth.api`.
- `src/server/actions/subscriptions/*` reads active subscriptions and opens the
  Stripe customer portal.
- `src/app/dashboard/settings/billing/*` renders the owner-only subscription UI.

The billing reference is the organization id. Any checkout, portal, or
subscription lookup should pass the active organization id as `referenceId`.

## Sign-in and waitlist enforcement

Email/password auth is disabled. Google OAuth credentials come from
`AUTH_GOOGLE_ID` and `AUTH_GOOGLE_SECRET`.

New user creation is invite/waitlist gated in `databaseHooks.user.create.before`:

1. The hook extracts and normalizes an email from the Better Auth payload or
   context.
2. `isWaitlistEnabled(email)` checks `prisma.waitlist` for an enabled row.
3. Missing or disabled waitlist access throws `AccessDenied`, which Better Auth
   surfaces as `unable_to_create_user`.
4. The configured `before` middleware maps that error path to
   `/auth-error?type=access_denied`.

To allow a new account, create or update a `Waitlist` row with the normalized
email and `enabled: true`.

## Organization session behavior

When Better Auth creates a session, `databaseHooks.session.create.before` stores
the first organization found for the user in `Session.activeOrganizationId`.
Organization switching should go through `auth.api.setActiveOrganization`, as in
`src/server/actions/user/mutations.ts`, so membership, permission, subscription,
and page cache tags are refreshed together.

The organization plugin exposes selected Prisma `Organization` fields through
Better Auth: `description`, `banner`, `status`, `plan`, and `updatedAt`. Keep
that mapping in sync if those fields are renamed or if new fields are needed in
Better Auth responses.

## Stripe subscription flow

The Stripe plugin is configured in `src/lib/auth.ts` with:

- `new Stripe(process.env.STRIPE_SECRET_KEY!, { apiVersion: Stripe.API_VERSION })`
- `STRIPE_WEBHOOK_SECRET`
- `createCustomerOnSignUp: true`
- organization-scoped subscription plans
- `authorizeReference`, which allows only organization owners or admins to
  manage the organization's billing reference

The dashboard billing page is shown only when all of these are true:

- `FLAGS_ENABLE_SUBSCRIPTIONS=1`
- the current member role is `OWNER`
- the user has a current organization

Checkout starts in `BasicPlanView` with
`authClient.subscription.upgrade({ plan: Plan.PRO, referenceId })`. The customer
portal starts in `createStripePortal(referenceId)`, which calls
`auth.api.createBillingPortal` and returns to `/dashboard/settings/billing`.

`isProMember()` is the server-side entitlement source of truth. It treats active
or trialing PRO subscriptions as Pro and also treats organizations with
`status === SPONSORED` as Pro. When Better Auth reports an active subscription
whose plan/status differs from the organization row, `isProMember()` updates the
organization unless it is sponsored.

## Local webhook testing

Run the app and Stripe listener together:

```sh
bun run dev
bun run stripe:listen
```

The listener forwards to `localhost:3000/api/auth/stripe/webhook`. Do not add a
separate webhook route unless the Better Auth Stripe integration is replaced;
the catch-all auth route handles the Stripe webhook path.

## Required configuration

The auth and billing paths read these environment variables:

- `BETTER_AUTH_URL`
- `BETTER_AUTH_SECRET`
- `AUTH_GOOGLE_ID`
- `AUTH_GOOGLE_SECRET`
- `STRIPE_SECRET_KEY`
- `STRIPE_WEBHOOK_SECRET`
- `NEXT_PUBLIC_STRIPE_PRICE_PRO_MONTHLY`
- `NEXT_PUBLIC_STRIPE_PRICE_PRO_YEARLY`
- `FLAGS_ENABLE_SUBSCRIPTIONS=1` to show the billing UI

`src/lib/auth.ts` also currently reads `NEXT_PUBLIC_STRIPE_PRICE_BASIC` for the
Better Auth Basic plan definition. If subscription setup fails before checkout,
confirm that value is present or remove the Basic plan from the Stripe plugin
configuration.

## Common pitfalls

- **Billing page shows only an owner warning:** confirm the user is an
  organization owner and `FLAGS_ENABLE_SUBSCRIPTIONS=1` is set.
- **Checkout or portal fails:** check the Stripe secrets, price ids, and that
  the active organization id is passed as `referenceId`.
- **Webhook events do not update state locally:** keep `bun run stripe:listen`
  running and verify it forwards to `/api/auth/stripe/webhook`.
- **A sponsored organization appears Pro without a Stripe subscription:** this
  is intentional; `SPONSORED` bypasses Stripe entitlement checks.
- **An organization cannot be deleted:** active or trialing subscriptions block
  deletion in `deleteOrg`.

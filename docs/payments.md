# Payments Runbook

BodyBuddies payments are fulfilled by Firebase Functions, not by the mobile apps.

## Architecture

```
Flutter app
  -> createPaymentIntent Firebase Function
  -> Stripe Payment Sheet
  -> Stripe webhook
  -> Firestore credits + subscription history
```

The mobile apps never store or use `STRIPE_SECRET_KEY`. They only use:

- `STRIPE_PUBLISHABLE_KEY`
- `STRIPE_TEST_PUBLISHABLE_KEY` for TestFlight/sandbox builds
- `PAYMENT_INTENT_ENDPOINT`
- `PAYMENT_INTENT_TEST_ENDPOINT` for TestFlight/sandbox builds
- `PAYMENT_REPORT_ENDPOINT` for authenticated admin revenue screens

## Firebase Functions

Functions live in `functions/`.

### `createPaymentIntent`

- Requires `Authorization: Bearer <Firebase ID token>`.
- Validates the selected package against the server-side price catalog.
- Creates a Stripe PaymentIntent with metadata:
  - `userId`
  - `credits`
  - `creditType`
  - `amount`
- Returns `client_secret` to the app.

### `stripeWebhook`

- Verifies the Stripe signature with `STRIPE_WEBHOOK_SECRET`.
- Handles `payment_intent.succeeded`.
- Uses `stripe_payment_events/{paymentIntentId}` for idempotency.
- Adds credits and subscription history to `users/{uid}`.

### `createPaymentIntentSandbox` and `stripeWebhookSandbox`

- Used by TestFlight/sandbox builds.
- Use Stripe test-mode secrets and test-mode webhooks.
- Still write to the configured Firebase project Firestore, so TestFlight E2E
  verifies the same credit persistence path without charging a real card.
- App Store/live builds must not call these endpoints.

### `stripeAdminReport`

- Requires `Authorization: Bearer <Firebase ID token>`.
- Allows only server-side admin emails.
- Reads Stripe report data with the server-side secret key.
- Returns monthly revenue and top-customer summary to the admin dashboard.

## Secrets

Set these in Firebase Functions:

```bash
firebase functions:secrets:set STRIPE_SECRET_KEY
firebase functions:secrets:set STRIPE_WEBHOOK_SECRET
firebase functions:secrets:set STRIPE_TEST_SECRET_KEY
firebase functions:secrets:set STRIPE_TEST_WEBHOOK_SECRET
```

Do not put live Stripe secrets in `.env`, `env.example`, source files, app assets,
or mobile build settings.

## TestFlight sandbox payments

TestFlight should use Stripe test mode, not live payments. App Store candidate
IPAs must use `PAYMENT_MODE=auto` so the same reviewed binary selects test mode
from the TestFlight sandbox receipt and live mode from the App Store receipt.

The iOS app detects TestFlight from the iOS sandbox receipt and switches to:

- `STRIPE_TEST_PUBLISHABLE_KEY`
- `PAYMENT_INTENT_TEST_ENDPOINT`

You can force sandbox mode only for an archive that will never be promoted to
the App Store:

```bash
flutter build ipa --dart-define=PAYMENT_MODE=sandbox
```

The deployed sandbox endpoints are:

- `https://europe-west1-bodybuddies-cf068.cloudfunctions.net/createPaymentIntentSandbox`
- `https://europe-west1-bodybuddies-cf068.cloudfunctions.net/stripeWebhookSandbox`

In the Stripe Dashboard, switch to test mode and create a webhook endpoint for
`stripeWebhookSandbox`. Subscribe only to:

- `payment_intent.succeeded`

Copy that test-mode webhook signing secret into `STRIPE_TEST_WEBHOOK_SECRET`,
then deploy Functions.

## Local test payments

Local development should use Stripe test mode. Do not point local builds at live
Stripe keys unless you are intentionally doing a live payment test.

1. In Stripe test mode, create or copy:
   - `pk_test_...`
   - `sk_test_...` or `rk_test_...`
2. Copy local templates:

```bash
cp functions/.secret.local.example functions/.secret.local
cp bodybuddiesapp/env.local.example bodybuddiesapp/.env
cp BodyBuddiesAndroid/env.local.example BodyBuddiesAndroid/.env
```

3. Fill in:
   - `functions/.secret.local` with the test secret key
   - each app `.env` with the test publishable key
   - `USE_FIRESTORE_EMULATOR=true` for full local credit persistence
4. Start local emulators:

```bash
firebase emulators:start --only functions,firestore
```

5. Use endpoint URLs:
   - iOS Simulator: `http://127.0.0.1:5001/bodybuddies-cf068/europe-west1/createPaymentIntent`
   - Android Emulator: `http://10.0.2.2:5001/bodybuddies-cf068/europe-west1/createPaymentIntent`
   - iOS Firestore emulator host: `127.0.0.1`
   - Android Firestore emulator host: `10.0.2.2`

For full webhook testing, use the Stripe CLI in test mode to forward
`payment_intent.succeeded` events to the local `stripeWebhook` endpoint and put
the generated `whsec_...` into `functions/.secret.local`.

Do not forward local test webhooks into production Firestore. The emulator
configuration includes local Firestore so test credit grants stay local.

## Deploy

```bash
cd /Volumes/mahmoudssd/BodyBuddies
cd functions
npm install
cd ..
firebase deploy --only functions
```

After deploy, set `PAYMENT_INTENT_ENDPOINT` and `PAYMENT_REPORT_ENDPOINT` in
app `.env` files to the deployed Function URLs.

## Stripe Dashboard

Create a webhook endpoint pointing to the deployed `stripeWebhook` URL.

Subscribe only to:

- `payment_intent.succeeded`

Copy the webhook signing secret into `STRIPE_WEBHOOK_SECRET`.

For TestFlight, create a separate Stripe test-mode webhook endpoint pointing to
`stripeWebhookSandbox` and copy that signing secret into
`STRIPE_TEST_WEBHOOK_SECRET`.

## Key Rotation

When Stripe secret keys rotate:

1. Create the new secret key in Stripe.
2. Run `firebase functions:secrets:set STRIPE_SECRET_KEY`.
3. Redeploy functions.
4. Revoke the old Stripe key.

No App Store or Play Store release is needed.

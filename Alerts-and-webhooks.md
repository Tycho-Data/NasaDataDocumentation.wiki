[Home](Home) / Alerts and webhooks

# Alerts and webhooks

> Get told when something happens, instead of polling.

Get told when something happens, instead of polling.

## What you can do

- Subscribe to close-approach events that match your criteria.
- Receive them as webhooks.
- List and delete your subscriptions at any time.

The number of active subscriptions depends on your plan.

## Delivery rules

- **HTTPS only.** Plain HTTP endpoints are rejected.
- **Signed.** Every delivery carries an `X-Tycho-Signature` header, an HMAC-SHA256 signature you can verify with the secret shown when you create the alert. The secret is shown once, so store it.
- **No redirects.** We do not follow them.
- **Short timeout.** Respond quickly, within a few seconds.
- **Public addresses only.** Private, loopback and link-local targets are refused.
- **Retries.** Failed deliveries are retried.

## Verifying a delivery

1. Read the raw request body.
2. Compute HMAC-SHA256 of the body with your alert secret.
3. Compare it to `X-Tycho-Signature` using a constant-time comparison.
4. Reject the request if they differ.

## Coming next

More alert types and delivery options. See the [Roadmap](Roadmap).

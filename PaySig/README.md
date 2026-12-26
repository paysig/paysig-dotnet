# PaySig .NET SDK

**Beta distribution:** Check the [official releases](https://github.com/paysig/paysig-dotnet/releases) for the verified distribution channels and current registry status. Registry install commands below apply only after that version is confirmed published there. Source and attached local packages can be used while registry setup is pending.

.NET 8+ server library, suitable for ASP.NET Core. No external package dependencies.

Install the explicit beta:

```sh

dotnet add package PaySig.Server --version 0.2.0-beta.1

```

```csharp

using PaySig.Server;

using var api = new Client(Environment.GetEnvironmentVariable("PAYSIG_API_KEY")!, Environment.GetEnvironmentVariable("PAYSIG_API_SECRET")!);

var checkout = await api.CreateCheckoutAsync("25.00", "ORDER-1001", "checkout-order-1001");

// Persist checkout.GetProperty("id").GetString() before redirecting to checkout_url.

```

Read bounded raw HttpRequest.Body bytes before model binding/JSON deserialization. Call Protocol.VerifyWebhook(raw,headers,webhookSecret,projectId). Fetch api.GetCheckoutAsync(savedId), then Protocol.AssertPaidCheckout(checkout,savedId,savedReference,savedUsd). Keep the client alive as a server service; dispose it at application shutdown. The optional message handler is for trusted transport/test injection, not for disabling TLS verification. API and read operations have a 25-second deadline.

## Payment rules

This is a server-side beta SDK. API secrets and webhook secrets stay on your server. Do not embed them in browser JavaScript, Android/iOS applications, public repositories or checkout URLs. No recovery phrase or private key is used.

- Use the USD total calculated from your trusted order database, as a string with at most two decimal places. Supported range: $0.01–$10,000,000. No FX conversion or floating-point crypto amounts.

- Create a stable Idempotency-Key per order; persist it BEFORE sending. Retry the exact same order/body with that key. A new request gets a fresh nonce automatically. The SDK does not automatically retry or maintain your order database.

- Persist the returned checkout ID with the order before redirecting the customer to checkout_url. Do not send a token, chain or receiving address when creating a USD checkout; the customer chooses an enabled combined method on PaySig checkout.

- Verify webhooks using the exact raw request bytes, before JSON parsing. Supply the separate webhook signing secret, expected project ID, and the PaySig-Timestamp, PaySig-Signature and PaySig-Event-Id headers. The default timestamp window is five minutes.

- Fulfil only invoice.paid, not payment.confirmed (which may be partial). Match data.checkoutId to your saved order, fetch it with getCheckout, and use assertPaidCheckout with the saved ID, reference and USD amount. A paid_late checkout returns review and must not automatically fulfil.

- Durable event deduplication and atomic order updates are YOUR application's responsibility. Use a database unique constraint on the event ID plus an order lock/transaction. Acknowledge 2xx only after the event is durably accepted. Never mark an order paid from a browser return or client-submitted status.

- A customer fee configured in PaySig is separate from the base order value. Verification compares order_amount_usd where available, not the fee-inclusive total.

- HTTPS certificate validation and redirect refusal are enabled by default. API errors do not echo secrets or response bodies. API responses are bounded to 256 KiB; webhook payloads to 128 KiB.

- No automated blockchain refunds, subscription charges, wallet signing or mainnet/testnet switch. The CMS checkout currently returns to the verified merchant homepage; a custom thank-you/cancel URL is not part of this API.

## Release and verification

This is a beta release. Protocol tests cover checkout/status matching, request and webhook authentication, partial/late-payment handling and stable idempotency keys. Durable order locking and event deduplication remain the merchant backend's responsibility. Confirm the publisher and exact beta version when installing. See the repository release for validation scope.

Public documentation: https://docs.paysig.io/sdks

Publisher: PaySig Technologies Ltd. Support: support@paysig.io.

MIT license. Requires an active verified PaySig project, connected wallet, accepted currencies and separate API/webhook credentials.

## Local test limitation

The SDK compiles and an initial synthetic runtime test passed. Windows Application Control subsequently blocked a repeat execution of the test DLL (0x800711C7); that protection was not bypassed. Repeat runtime acceptance in a permitted CI/test environment before production use.

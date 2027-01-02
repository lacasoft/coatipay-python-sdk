# Changelog

## Unreleased

### Changed

- The refund errors of the API (`refund_*`, `payment_intent_not_settled`,
  `payer_blacklisted`, `usdc_paused`) are in the catalog: the validation ones
  raise `ValidationError` instead of the generic `CoatiPaySDKError`.
- The catalog includes two new codes of the API, `installation_paused` and
  `quote_unavailable`. Both raise the generic `CoatiPaySDKError`, the same as in
  the versions that do not know them.

## 0.2.2 — 2026-11-30

### Added

- `payment_intents.summary(from_, to, *, interval="day", timezone="UTC")`: totals,
  outcomes, series by hour or day, and activity of a period.
- `payment_intents.list` accepts `ending_before`, `offset`, `status`,
  `created_gte` and `created_lt`.
- `webhooks.list_dead_letters` accepts `starting_after` and `ending_before`.

### Security

- `webhooks.replay_dead_letter` URL-encodes the id before it goes into the
  request path, like every other method since 0.2.1. Only matters if the id does
  not come from the API.

### Changed

- **The API no longer lists charges with a publishable key (`pk_…`)**, nor
  returns `client_secret` to one: `list` and `summary` need the secret key.
  This is the API's behavior with any SDK version.
- **An unknown cursor is now a 400 `invalid_request`**; the API used to return
  an empty list. Also with any SDK version.

## 0.2.1 — 2026-11-19

Security fix. **Upgrade if you pass a payment id that you did not get from the
API to `retrieve`, `cancel` or `submit_authorization`.**

### Security

- **Payment ids are validated and encoded before going into a request
  path.** `payment_intents.retrieve`, `cancel` and `submit_authorization` put
  the id into `/payment_intents/<id>…` as given: an id such as `../webhooks`
  sent the request, with the merchant's secret key, to another API route. Now
  an id that is not `pi_` followed by letters, digits, `_` or `-` raises
  `ValueError` without making the request, and the id is URL-encoded. The
  check uses `re.fullmatch`: with `re.match`, `$` accepts a trailing newline.
  The rule is the shared vector `ids.json` of `@lacasoft/coatipay-protocol`
  0.2.1, the same in the three SDKs.

### Added

- `is_payment_intent_id(value)` and `PAYMENT_INTENT_ID_PATTERN`.

## 0.2.0 — 2026-10-25

For the SettlementHub of ADR-009. **Breaking**: an authorization signed with
0.1.x does not settle on the new hub, nor one signed with 0.2.0 on the old one.

### Changed

- **The nonce carries the merchant's wallet.** The on-chain id of a payment —
  and so the nonce the payer signs — is now
  `keccak256(abi.encode(merchant, keccak256(utf8(id))))`, the same as
  `SettlementHub.intentIdOf`: the payer's signature fixes who gets paid.
  `build_authorization_typed_data` / `sign_authorization` (and the
  `payment_intents` methods that wrap them) take a new required keyword
  **`merchant`**: the `merchant_wallet` of the PaymentIntent. A missing,
  malformed or zero wallet raises `ValueError`.
- Shared vectors from `@lacasoft/coatipay-protocol` 0.2.0 (format 2).

### Removed

- **`intent_id_to_bytes32`**: with the new hub it would produce a nonce that does
  not settle. Use **`intent_id_of(merchant, id)`**, or **`intent_ref(id)`** for
  the old half (`keccak256(utf8(id))`).

## Withdrawn versions — 2026-10-06

**0.1.2, 0.1.3 and 0.1.4 cannot cancel a payment or replay a webhook delivery**: they
declare `Content-Type: application/json` on every request, and the API rejects a POST that
declares JSON and arrives empty (see 0.1.5 below). They are **yanked on PyPI**:
`pip install coatipay-sdk` no longer picks them. Use **0.1.5 or later**.

## 0.1.5 — 2026-10-06

### Added

- **`webhooks.rotate_secret(endpoint_id, keep_previous_for=...)`**: rotates an
  endpoint's signing secret (`POST /v1/webhooks/:id/rotate_secret`) and returns
  the new one, once. The previous secret keeps signing next to it for
  `keep_previous_for` seconds — 24 h by default, up to 7 days — and `verify`
  accepts either, so the secret can be changed without dropping a delivery.
  `keep_previous_for=0` retires the previous secret at once, for one that
  leaked.

### Fixed

- **`payment_intents.cancel` and `webhooks.replay_dead_letter` never reached
  the API.** The client declared `Content-Type: application/json` on every
  request, and the API rejects a POST that declares JSON and arrives empty
  (400 `invalid_request`, "Body cannot be empty when content-type is set to
  'application/json'"). The header is now only sent with a body. Found by
  running the SDK against a real API; the tests mocked the request before its
  headers were built.

### Docs

- README: rotating a webhook secret. The workaround of registering a second
  endpoint is no longer needed.

## 0.1.4 — 2026-09-29

### Changed

- **One rule for the API's response, shared by every CoatiPay SDK** (vectors in
  `@lacasoft/coatipay-protocol/vectors/errores.json`, `respuestas`). Every call
  now raises a `CoatiPaySDKError` or a subclass, never something else:
  - No response (network, DNS, timeout) raises **`NetworkError`**
    (`status=None`). It used to let the `httpx` exception through.
  - A body that is not JSON — a proxy's HTML 502, an empty 503, even a 2xx —
    raises `NetworkError` with its `status`. It used to raise
    `json.JSONDecodeError`.
  - An error response that is not a CoatiPay error (no `error.code`, such as
    Fastify's default error with `error` as a string) raises `NetworkError`.
    It used to raise `AttributeError`, or a `CoatiPaySDKError` with code
    `unknown_error` when `error` was an object without `code`.
- `NetworkError` is a `CoatiPaySDKError` with code `network_error`; the
  original exception is its `__cause__`.

### Added

- **`payment_intents.create(..., idempotency_key=...)`**, sent as the
  `Idempotency-Key` header: the same key with the same parameters returns the
  same intent, so a create can be retried after a `NetworkError`. Only the JS
  SDK had it; passing it before put it in the body.
- `NetworkError` and `coatipay.errors.doc_url(code)`.

### Fixed

- The package docstring said "No fees": the protocol fee is 1.5%.
- `uv.lock` recorded version 0.1.1.

### Docs

- README: error handling, `idempotency_key`, webhook failure reasons, the dead-
  letter queue, and how to change a webhook secret today (the API does not
  rotate secrets yet).

## 0.1.3 — 2026-09-28

### Fixed

- **`webhooks.verify` no longer crashes on a malformed `X-Signature` header.**
  A part without `=` raised `IndexError`; now it is rejected like any other bad
  header. A tampered `v1` with non-ASCII characters no longer raises
  `TypeError` either.
- **`webhooks.verify` accepts a secret rotation**: the request is valid if
  **any** `v1` matches. It used to check only the last one.
- **`doc_url` fallback.** When the API sends none, it now points to the code's
  real page (`https://coatipay.com/docs/errors/<code>`); it used to be
  `https://docs.coatipay.com`, which does not exist.
- `__version__` said `0.1.1`.

### Changed

- **`webhooks.verify` follows the rules shared by every CoatiPay SDK**
  (vectors in `@lacasoft/coatipay-protocol`): `t` must be all digits and appear
  once, spaces around parts are ignored, `tolerance` and `now` keyword
  arguments. It raises `WebhookSignatureError` — still a `ValueError`, with the
  same messages — carrying a `reason`: `malformed_header`,
  `timestamp_out_of_tolerance` or `no_matching_signature`.
- **API errors are raised with their class**: `AuthError`, `ValidationError`,
  `RoutingError`, `PaymentError` or `RateLimitError` by the code's catalog
  category, as in the JS SDK. All of them are `CoatiPaySDKError`, so existing
  `except CoatiPaySDKError` still catches them.

### Added

- `webhooks.list_dead_letters(limit=None)` and
  `webhooks.replay_dead_letter(id)`: deliveries that exhausted their retries,
  and sending one again.
- `classify_error`, the error classes, `WebhookSignatureError` and the
  `WebhookEventType` type.
- **Tests against the shared vectors** (`tests/vectors`, a copy of the latest
  published protocol's, checked in CI): the authorization nonce, the full
  ERC-3009 authorization per network (domain, message, digest, signature and
  API body — this SDK hashes EIP-712 by hand, and it matches), the 21 webhook
  cases and every error class. `coatipay/_catalogo.py` is generated from them.

## Withdrawn versions — 2026-09-27

**0.1.0 and 0.1.1 cannot complete a payment**: they sign with a random nonce, and the API
and the SettlementHub reject any authorization whose nonce is not the intent id (see 0.1.2
below). Both are **yanked on PyPI**: `pip install coatipay-sdk` no longer picks them. Use
**0.1.2 or later**.

The old `openrelay` package (the name before the rebrand) is yanked too.

## 0.1.2 — 2026-09-01

### ⚠️ Breaking: `intentId` is now required when signing

The SettlementHub now requires the ERC-3009 authorization nonce to equal the
intent id. **Signatures produced by 0.1.1 and earlier are rejected on-chain**,
so upgrading is not optional if you are signing payments.

```diff
- nonce = generate_nonce()
- typed = build_authorization_typed_data(payer, amount, hub, chain, nonce=nonce)
+ typed = build_authorization_typed_data(payer, amount, hub, chain, intent_id=intent_id)
```

Pass the **textual** intent id (`pi_…`) exactly as the API returns it. The SDK
derives the on-chain nonce itself; you do not need to hash anything. `intent_id_to_bytes32` is
exported if you want to verify the derivation.

The random-nonce generator has been **removed**. There is no migration path that
keeps it: a random nonce is precisely the defect this release fixes.

### Why

A signed authorization was not bound to any particular intent. Because USDC
enforces `msg.sender == to`, the signed `to` is always the hub and can never
name a merchant — so the payment destination was decided by calldata that the
routing node controls. A malicious node could redirect a payment and keep
**997 of every 1000 USDC**.

Reported externally and fixed in ADR-004. Full write-up:
https://github.com/lacasoft/coatipay-protocol/blob/master/audits/adr/004-auth-binding-y-retirada-de-disputas.md

### Also

- Protocol fee is now **1.5%** (ADR-005), split 70/30 as before: 1.05% to the
  routing node, 0.45% to the treasury.

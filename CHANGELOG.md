## 0.2.1

* The exception message now carries the API's own message and field (`Matheel 422 unknown_field: … (field: invoice.line_items[0].discont)`); new `MatheelError.field`.
* `classify` returns `"already_filed"` for 409 `already_filed` (it was `"attention"`): the document is filed, keep your saved copy and do not resend it.
* `unknown_field` and `misplaced_field` are `"permanent"`.
* `fileWithStore` throws before sending when the store holds no device token.

## 0.2.0

* Network failures (timeouts, DNS, resets, TLS) throw `MatheelError` with status 0 and code `network_error` instead of a raw fetch error.
* A 200 that is not the API's JSON (an HTML page), or a device filing answered without `device_token`, throws `MatheelError` 502 `invalid_response`: never treated as success.
* `fileWithStore` follows the new contract: on 409 `device_token_reused` it stores `error.latest_device_token` and resends; on 409 `filing_in_progress` it waits `Retry-After` (at most 10 s) and resends; both bounded by `retries` (default 3).
* `fileWithStore(store, invoice, { uuid })` puts a stable document uuid into an invoice that has none. No uuid is ever generated silently.
* New `classify(error)`: `"retry"`, `"permanent"` or `"attention"`. `MatheelError.retryAfter` carries the Retry-After seconds.
* Types: `InvoiceResult.replayed` and `issued_at`.

## 0.1.2

* Connects with a classic X25519 TLS key share: some networks between cloud hosts and Matheel's edge drop the large post-quantum ClientHello that OpenSSL 3.5 sends by default (Node 24, PHP and Python failed from GitHub's network; X25519 succeeded).

## 0.1.1

- Links to the public source repository (github.com/matheel-app).

## 0.1.0

* First release: `fileInvoice`, `fileWithStore`, `onboard`, `activationLink`, `decodeQr`, `verifyActivationCallback`, `verifyTelr`.

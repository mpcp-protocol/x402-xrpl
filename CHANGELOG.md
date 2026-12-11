# Changelog

## 0.5.2 (2026-12-11)

### Fixed

- Multisig signer checks in `verifyExactPayload` follow rippled
  `Transactor::checkMultiSign`. A signer account that does not exist is still
  accepted when its key derives to that address. A signer with
  `lsfDisableMaster` that signs with its master key is refused even when
  `RegularKey` equals its own address. The single-signer path is unchanged
  and still follows `checkSingleSign`, which accepts that `RegularKey` match.

### Added

- Deterministic conformance vectors for `exact` multisig verification
  (`conformance/exact_multisig_vectors.json`, 21 cases), following §10.1 of
  the x402 XRPL `exact` spec. Each failing case records the adapter's error
  code and its proposed §10.1 spec identifier, including
  `invalid_exact_xrpl_payload_multisig_signers_malformed` for the structural
  `Signers` failures the adapter reports as `invalid_transaction` (file format
  version 2). Regenerate with `pnpm vectors:exact-multisig`. See `CONFORMANCE.md`.
  New cases: `multisig_signer_master_disabled_regular_key_self` and
  `multisig_signer_key_matches_neither`.

## 0.5.1 (2026-11-08)

### Fixed

- Multisig verification in the `exact` scheme now requires `Signers` to be
  sorted by account ID ascending (the 160-bit account ID, not the `r…`
  address string), as the x402 XRPL `exact` spec (§10.1) and rippled do.
  Before, an unsorted array passed `verifyExactPayload` and then failed on the
  ledger. It is now rejected with `invalid_transaction`.

### Changed

- Two more §10.1 rules are now checked explicitly. Payloads breaking them were
  already rejected, through the SignerList membership check, but now fail
  earlier and with a structural error:
  - More than 32 `Signers` entries: `invalid_transaction` (previously
    `multisig_signer_not_authorized`).
  - The payer account among its own signers: `invalid_transaction`.
- All structural checks on `Signers` (entry shape, payer self-signing,
  order, duplicates, count) run before any signature verification or ledger
  lookup.
- New dependency: `ripple-address-codec` (already installed through
  `ripple-binary-codec` and `ripple-keypairs`), used to decode signer accounts
  to account IDs for the ordering check.

## 0.5.0 (2026-11-08)

### Changed

- Multisig verification in the `exact` scheme fetches signer account states
  concurrently instead of one at a time, so a payment with N signers waits on
  one round of ledger lookups instead of N. All local checks (entry shape,
  duplicates, SignerList membership, signatures) still run first, in signer
  order, before any lookup. If several signers fail key authorization, the
  error names the first one in signer order, and it is thrown without waiting
  for later signers' lookups.
- `fetchAccountState` may now be called concurrently, up to 32 times (the
  XRPL SignerList maximum) for one verification. Implementations must handle
  overlapping calls; add your own limiter if your RPC needs one. Errors it
  throws still propagate unchanged.
- The multisig quorum check now runs before any signer lookup, so an
  under-quorum payload is rejected without ledger requests.
- Error precedence for payloads that fail more than one check: an invalid
  signature on any signer is reported before an unauthorized key on an earlier
  one (previously `multisig_signer_not_authorized`, now
  `multisig_signature_invalid`), and an under-quorum payload with an
  unauthorized key reports `multisig_quorum_not_met`. The payment is rejected
  either way.

## 0.4.0 (2026-11-08)

### Changed

- **Breaking:** multisig verification in the `exact` scheme now fails with
  dedicated error codes — `multisig_signer_not_authorized`,
  `multisig_quorum_not_met`, `multisig_signature_invalid` and
  `multisig_account_not_found` — instead of reusing the single-sig codes.
  Callers that match `signer_not_authorized`, `quorum_not_met`,
  `signature_invalid` or `account_not_found` on multisig failures must switch
  to the new codes.
- **Breaking (types):** `quorum_not_met` and `account_not_found` are removed
  from `ExactErrorCode`. Only multisig verification returned them, so
  TypeScript now flags code that still checks for them.
- `package.json` declares `"engines": { "node": ">=22" }`. The test script
  relies on Node expanding the glob passed to `--test`, which Node 20 does
  not do.
- Relicensed from MIT to Apache-2.0.

### Added

- `XrplPaymentTransaction.InvoiceID` (optional). `confirmExactSettlement`
  already read it; the field was missing from the type.

## 0.3.0 (2026-10-12)

Adds the standard `exact` scheme and the x402 v2 HTTP envelope, so engagement
accounts (and any multisig payer) can be paid through an interoperable flow —
and so the pre-submission signature check that a facilitator must not skip is
built in. See [docs/SPEC-exact.md](docs/SPEC-exact.md).

### Added

- **`exact` scheme** (`x402-xrpl-settlement-adapter/exact`): `verifyExactPayload`
  verifies a presigned `Payment` offline — destination, amount/asset, forbidden
  fields, `InvoiceID` binding, `LastLedgerSequence`, fee policy, sequencing, and
  **signatures**: single-sig against the account's master/regular key, and
  multisig against the payer's on-ledger `SignerList` (each signer authorized,
  no duplicates, summed weights `>= quorum`). `confirmExactSettlement` checks the
  submitted transaction validated with `tesSUCCESS` and the delivered amount,
  replay-safe. Submission stays with the caller's XRPL client (no keys, no sockets).
- **v2 envelope** (`x402-xrpl-settlement-adapter/envelope`): encode/decode for
  `PAYMENT-REQUIRED`, `PAYMENT-SIGNATURE`, `PAYMENT-RESPONSE`, and the
  `PaymentRequired` / `PaymentRequirements` / `PaymentPayload` / `SettlementResponse`
  types. Re-exported from the root entry.
- `toPaymentRequirements(challenge, { scheme, maxTimeoutSeconds, extra })` bridge,
  and `xrpToDrops` / `dropsToXrp`.
- New dependencies: `ripple-binary-codec`, `ripple-keypairs` (used only by the
  `exact` scheme; the settlement-verification and envelope paths stay dependency-free).

### Changed

- The client-prepaid, receipt-based flow in `./index` is now named the `prepaid`
  scheme. `X-PAYMENT-RECEIPT` still works and is marked deprecated in favour of
  the v2 envelope headers.

## 0.2.0 (not published; shipped in 0.3.0)

### Security

- **Require a successful transaction, not just a validated one.** `verifySettlement` now requires `meta.TransactionResult === "tesSUCCESS"` and checks `meta.delivered_amount` against the challenge. Before, a Payment that was validated with a `tec*` result (fee charged, nothing delivered) passed verification. New error code: `tx_failed`. `fetchTransaction` must now return `meta`; without it verification fails closed. Use `fromRippledTx` to map rippled/Clio `tx` results.

### Breaking

- **CAIP-2 network IDs.** `xrpl:0` = Mainnet, `xrpl:1` = Testnet, `xrpl:2` = Devnet, matching xrpl.org and the x402 Foundation XRPL scheme; `xrpl:mainnet` / `xrpl:testnet` / `xrpl:devnet` are accepted aliases. `xrpl:1` previously meant **Mainnet** in this package. Migrate Mainnet challenges to `xrpl:0` (or `xrpl:mainnet`) before upgrading. `fetchTransaction` now receives the canonical ID.

### Changed

- **Expiry is checked against when the payment was made.** When `fetchTransaction` returns `closeTime` (the validating ledger's close time), a payment validated before `expiresAt` is accepted even if its receipt arrives shortly after. Receipts presented more than `settlementGraceSeconds` (default 60) after `expiresAt` are rejected.
- **API v2:** `DeliverMax` is accepted in place of `Amount`.

### Added

- `fromRippledTx(result)`, `canonicalNetwork(network)`, `CANONICAL_NETWORKS`, `NETWORK_ALIASES`, `XrplTransactionMeta`.
- Conformance vectors v2: every transaction carries `meta`; 11 new cases (failed result, missing metadata, delivered-amount mismatch and unavailability, `DeliverMax`, CAIP-2 aliases and mismatch, ledger-time expiry and grace). Vector steps may set `now`.

### Migration

1. Return metadata from `fetchTransaction` (simplest: `return fromRippledTx((await client.request({ command: "tx", transaction: txHash })).result)`).
2. Replace Mainnet `xrpl:1` with `xrpl:0` in challenges, and key network maps by `xrpl:0` / `xrpl:1` / `xrpl:2`.
3. The README usage example's mocked `fetchTransaction` needs `meta: { TransactionResult: "tesSUCCESS", delivered_amount: "2500000" }`.

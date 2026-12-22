# Changelog

## 0.3.0

- Add the optional `exclusive` flag to `getdata`, `getdataWithProviders`, `getcount`, `getCountWithProviders` and `get_default_services`. Existing requests omit it by default.
- Use `GetDefaultServicesWithParams` for the new flag. Use keyed literals for the extended request structs.

## 0.2.0

- Add optional Rental `voice` and `voicecount` filters. Existing calls omit both by default.
- Preserve voice availability by country or operator and the nullable `orders` voice flag.
- Use keyed struct literals for the five extended rental request types.

## 0.1.0

- Prepare the first release without a prerelease suffix.
- Add Rental extension-price quotes with `id` and `days`, plus optional operator tariff requests.
- Preserve operator pricing, mixed multi-service results and string/integer rental expiry values.
- Cover all 62 operations with wire-contract and local response tests; no paid API requests.

## 0.1.0-alpha.3

- Add number reuse, phone readiness, and SMS reception start for Activation V2.
- Preserve method-specific HTTP 202 responses, retryAfter and nullable order expiry.
- Cover all 61 operations while preserving the existing 58 contracts.

## 0.1.0-alpha.2

- Add all-country and country-specific compact Activation counts with optional provider ratings.
- Preserve raw counts, rating fields, country casing, documented authentication and all existing method names.
- Cover all 58 operations with local mock and wire-contract tests.

## 0.1.0-alpha.1

- First public alpha covering all 56 Activation V2, Rental and Private Email operations.
- Live reference methods, original response values and explicit transport errors.
- No automatic retries for paid or state-changing operations.

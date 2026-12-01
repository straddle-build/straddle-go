# Changelog

## [1.1.1](https://github.com/straddle-build/straddle-go/compare/v1.1.0...v1.1.1) (2026-12-01)


### Chores

* **api:** update generated SDK content ([97bd0d9](https://github.com/straddle-build/straddle-go/commit/97bd0d90f9eee2ebbb25a0d17c10588ce78a1730))
* **api:** update generated SDK content ([d95772f](https://github.com/straddle-build/straddle-go/commit/d95772f7e8daee822fd71b25d89858a5f9d7c35f))
* **api:** update generated SDK content ([ecf6fb7](https://github.com/straddle-build/straddle-go/commit/ecf6fb70d5e7c502966226e4131fb2606b4b8cc0))
* **api:** update generated SDK content ([9154b89](https://github.com/straddle-build/straddle-go/commit/9154b897c638521a5f9ea3264126580c0f96ae67))


### Documentation

* discard the unused response in the Go error example ([1cbd657](https://github.com/straddle-build/straddle-go/commit/1cbd657e31c6f8abb8885af2221c38aeca1da51f))
* hand README.md ownership to Scalar readme.sections config ([b3be6fe](https://github.com/straddle-build/straddle-go/commit/b3be6fe5ff7b5f3552533c43ce90bf1c0fa6bc8a))

## [1.1.0](https://github.com/straddle-build/straddle-go/compare/v1.0.4...v1.1.0) (2026-12-01)


### ⚠ BREAKING CHANGES

* **api:** 14 breaking changes to the SDK surface.
    - response-shape `DELETE v1/customers/{p}→.data.address` — holds another named type — after: CustomerAddress, before: CustomerAddress2 (breaking: retyped to another named struct; Go types are nominal, so values of the old type no longer assign)
    - response-shape `GET v1/accounts→.data[].business_profile.address` — holds another named type — after: AccountAddress, before: AccountBusinessProfileAddress (breaking: retyped to another named struct; Go types are nominal, so values of the old type no longer assign)
    - request-shape `AccountNewParams.business_profile.address` — holds another named type — after: AccountAddressParam, before: AccountBusinessProfileAddressParam (breaking: retyped to another named struct; Go types are nominal, so values of the old type no longer assign)
    - request-shape `CapabilityRequestNewParams.charges.daily_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CapabilityRequestNewParams.charges.max_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CapabilityRequestNewParams.charges.monthly_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CapabilityRequestNewParams.payouts.daily_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CapabilityRequestNewParams.payouts.max_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CapabilityRequestNewParams.payouts.monthly_amount` — shape kinds differ (primitive vs primitive) (breaking: changed in a way existing callers can observe)
    - request-shape `CustomerNewParams.address` — holds another named type — after: CustomerAddressParam, before: CustomerUpdateParamsAddress (breaking: retyped to another named struct; Go types are nominal, so values of the old type no longer assign)
    - types-classes `account.go:AccountBusinessProfileAddress` — struct only in before (breaking: removed; AccountAddress, AccountAddressParam appeared in its place, likely a rename)
    - types-classes `account.go:AccountBusinessProfileAddressParam` — struct only in before (breaking: removed; AccountAddressParam, AccountAddress appeared in its place, likely a rename)
    - types-classes `customer.go:CustomerAddress2` — struct only in before (breaking: removed; CustomerAddress, CustomerAddressParam appeared in its place, likely a rename)
    - types-classes `customer.go:CustomerUpdateParamsAddress` — struct only in before (breaking: removed; CustomerAddress, CustomerAddressParam appeared in its place, likely a rename)

### Features

* **api:** update SDK surface (21 changes) ([db84cb8](https://github.com/straddle-build/straddle-go/commit/db84cb838ac21aa2ab9c033e5269b809b406cc4b))


### Chores

* release 1.1.0 ([fc3a130](https://github.com/straddle-build/straddle-go/commit/fc3a130b196bb76369adf83645f658a58772d522))
* temporarily align README.md with 4f36bb4 for Scalar 1.0.6 regeneration ([1638e80](https://github.com/straddle-build/straddle-go/commit/1638e8006dacc260c55655c3af22b2fe4826cf98))


### Documentation

* document migration from github.com/straddleio/straddle-go ([4f36bb4](https://github.com/straddle-build/straddle-go/commit/4f36bb4b3feecccb093eb085374a8114fdde5695))
* document migration from github.com/straddleio/straddle-go (ME-807) ([#2](https://github.com/straddle-build/straddle-go/issues/2)) ([4dd5aa3](https://github.com/straddle-build/straddle-go/commit/4dd5aa396ebc22a1845e5c32551557ec273c4f70))
* refresh Go SDK quickstart and examples ([#5](https://github.com/straddle-build/straddle-go/issues/5)) ([912be51](https://github.com/straddle-build/straddle-go/commit/912be518355f09f1e7107f14a9b6498843bfbd25))
* restore Go README quickstart after 1.0.6 sync ([4e9ca42](https://github.com/straddle-build/straddle-go/commit/4e9ca4207ca91ba644933c069d487d3c4d5c8d62))

## [1.0.4](https://github.com/straddle-build/straddle-go/compare/v0.1.0...v1.0.4) (2026-09-13)


### ⚠ BREAKING CHANGES

* **api:** 16 breaking changes to the SDK surface.
    - Response content type of `bridge.createBankAccountPaykey` changed from `text/plain` to `application/json`.
    - `400` error response of `bridge.createBankAccountPaykey` changed from `error_response` to `error_response`.
    - Response content type of `customers.create` changed from `text/plain` to `application/json`.
    - `400` error response of `customers.create` changed from `error_response` to `error_response`.
    - Response content type of `charges.create` changed from `text/plain` to `application/json`.
    - `400` error response of `charges.create` changed from `error_response` to `error_response`.
    - Response content type of `payouts.create` changed from `text/plain` to `application/json`.
    - `400` error response of `payouts.create` changed from `error_response` to `error_response`.
    - Property `payout.created_at` is now required.
    - Property `payout.created_at` type changed from `string<date-time> | null` to `string<date-time>`.
    - Property `payout.updated_at` is now required.
    - Property `payout.updated_at` type changed from `string<date-time> | null` to `string<date-time>`.
    - Property `unmasked_payout.created_at` is now required.
    - Property `unmasked_payout.created_at` type changed from `string<date-time> | null` to `string<date-time>`.
    - Property `unmasked_payout.updated_at` is now required.
    - Property `unmasked_payout.updated_at` type changed from `string<date-time> | null` to `string<date-time>`.
* **api:** 4 breaking changes to the SDK surface.
    - Property `embed_error_response.data` type changed from `unknown | null` to `unknown`.
    - Schema `customer_address` shape changed.
    - Schema `unmasked_compliance_profile` shape changed.
    - Schema `compliance_profile` shape changed.

### Features

* **api:** initial SDK generation ([4494e2b](https://github.com/straddle-build/straddle-go/commit/4494e2b7e44285ddb492fc4e2870f9042be2248d))
* **api:** update property embed_error_response.data (+3 more changes) ([295355c](https://github.com/straddle-build/straddle-go/commit/295355ca85ce02dc5e83cb3dc778e2fd5f995769))
* **api:** update SDK surface (17 changes) ([5000d6b](https://github.com/straddle-build/straddle-go/commit/5000d6b0bb023be074521ae5beb20e035c24a898))


### Chores

* release 1.0.4 ([f4655d8](https://github.com/straddle-build/straddle-go/commit/f4655d85f97b5a0628c0c3111afca242c3d247fe))
* release 1.0.4 ([ed58846](https://github.com/straddle-build/straddle-go/commit/ed588468bb65bea2588f2970c49f9f930140332e))

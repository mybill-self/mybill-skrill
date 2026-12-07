# Skrill integration reference

Package version 1.0.0. Part of [MyBill](https://mybill.com.bd).

## Module contract

- Kind: payment gateway
- Slug: `skrill`
- Class: `Modules\PaymentGateways\Skrill\SkrillGateway`
- Installed path: `modules/payment-gateways/skrill/SkrillGateway.php`

## Features

- `webhooks` — signed webhook notifications

## Settings

- `pay_to_email` (text), required — Merchant Email. The email address of your Skrill merchant account. Payments are sent to this account.
- `merchant_id` (text), required — Merchant ID. Your numeric Skrill customer ID, shown in your Skrill account under Settings.
- `secret_word` (password), required — Secret Word. Set in Skrill under Settings > Developer Settings. Used to verify the status report signature (md5sig).
- `language` (select) — Checkout language. Skrill has no separate sandbox address. To test, ask Skrill for a test merchant account and enter its email, ID and secret word here; checkout always runs on pay.skrill.com.

## Installing

Install this integration from **Admin → App Store** in MyBill. The App Store verifies the package signature and checksum, extracts it, runs a smoke test and rolls back automatically if anything fails.

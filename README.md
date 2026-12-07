# Skrill for MyBill

Skrill wallet, cards and local payment methods through Skrill Quick Checkout, confirmed by the signed status report.

This is the official Skrill payment gateway for [MyBill](https://mybill.com.bd), the self-hosted billing and hosting-automation platform. Install it from **Admin → App Store** inside MyBill; you do not need to download anything by hand.

- Skrill website: https://www.skrill.com/en/business/
- Skrill API documentation: https://docs.paysafe.com/docs/digital-wallets/quick-checkout

## What it does

- Signed webhook notifications

## Supported currencies

EUR, USD, GBP, AUD, CAD, CHF, CZK, DKK, HKD, HUF, ILS, INR, JPY, MYR, NOK, NZD, PLN, RON, SEK, SGD, THB, TRY, TWD, ZAR, AED, SAR, QAR, BGN, ISK, KRW, MAD, JOD, OMR and TND

## Installing

1. In MyBill, open **Admin → App Store**.
2. Find **Skrill** and press **Install**.
3. Enter your admin password to confirm.
4. Configure it under the matching Setup page and enter the Skrill credentials below.

## Configuration

### Settings this integration needs

| Setting | Type | Required |
| --- | --- | --- |
| Merchant Email | text | Yes |
| Merchant ID | text | Yes |
| Secret Word | password | Yes |
| Checkout language | select | No |

- **Merchant Email** — The email address of your Skrill merchant account. Payments are sent to this account.
- **Merchant ID** — Your numeric Skrill customer ID, shown in your Skrill account under Settings.
- **Secret Word** — Set in Skrill under Settings > Developer Settings. Used to verify the status report signature (md5sig).
- **Checkout language** — Skrill has no separate sandbox address. To test, ask Skrill for a test merchant account and enter its email, ID and secret word here; checkout always runs on pay.skrill.com.

## Requirements

- MyBill 1.0.50 or newer
- A licensed MyBill installation

## Version

Current release: **1.0.0**. See [CHANGELOG.md](CHANGELOG.md) and the [Releases](https://github.com/mybill-self/mybill-skrill/releases) page.

## Support

This package is maintained by the MyBill team. For help, see https://mybill.com.bd or contact MyBill support.

## Licence

Proprietary. The published package is distributed in encoded form and requires a valid MyBill licence to run. All rights reserved.

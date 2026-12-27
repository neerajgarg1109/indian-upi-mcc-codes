# Indian UPI & Credit Card MCC Codes (Open Dataset)

Open, machine-readable JSON reference of **119 ISO 18245 / Visa Merchant Data Standards Manual merchant category codes (MCCs)** commonly seen on Indian credit card, UPI, and BharatQR transactions—plus **30 indicative Indian brand/app mappings** and **8 everyday shop-type guides** (kirana, medical, fuel, bills, rent, school fees, dining, wallet/insurance/tax).

## Try it live (free, 100% on-device)
Scan a UPI/BharatQR image or camera feed directly in your browser (nothing is uploaded):
**[https://findmybest.cards/mcc-checker/](https://findmybest.cards/mcc-checker/)**

## Files
- `indian-mcc-codes.json` — 119 MCC codes with bucket, search keywords, and common Indian reward/fee status (`standard`, `excluded`, `surcharge`, `watchout`).
- `indian-brand-mccs.json` — 30 commonly reported Indian apps/merchants and 8 everyday shop types (indicative only).

## Disclaimer
Reward exclusions, caps, and surcharges vary by issuer, card variant, and settlement routing. Dynamic gateway QRs may not encode the final checkout MCC. Always confirm your card's current MITC and live QR before a large payment.

## License
Released under **CC BY 4.0** — free to reuse with attribution and a link to [FindMyBest.cards MCC Checker](https://findmybest.cards/mcc-checker/).
Corrections / additions: `hi@findmybest.cards`.

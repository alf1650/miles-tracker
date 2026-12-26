# SG Miles Credit Card Tracker

A single-page web app that helps you find the best miles-earning credit cards in Singapore. Compare cards across banks and spending categories to maximise your miles per dollar (mpd).

## Features

- **Search by Category** – Filter cards by name, bank, or spending category with sortable MPD columns
- **My Cards** – Save the cards you own and filter results to show only your cards across all categories
- **🤖 Card Advisor (AI)** – Describe a spending scenario and get personalised AI recommendations ranked by miles earned, powered by Cloudflare Workers AI
- **Remember Me** – Card selections persist across sessions via localStorage
- **Bank Badges** – Visual indicators for each issuing bank
- **Responsive Design** – Works on desktop and mobile

## Supported Banks

AMEX, BOC, Chocolate, Citi, DBS, HSBC, Maybank, OCBC, StanChart, Trust, UOB

## Project Structure

```
index.html          # Main application (HTML/CSS/JS, self-contained)
```

The Card Advisor backend is a separate Cloudflare Worker — see the `miles-tracker-worker/` directory in the parent repo.

## December 2026 Card Refresh

Checked MileLion on **27 December 2026**. Instarem says Amaze consumer services cease on 31 January 2027, and MileLion reports Amaze transactions will not resume. Removed the Amaze category and recommendations, including the 4 mpd Kris+ pairing; Citi Rewards still earns 4 mpd on eligible online spend, but only 0.4 mpd for in-app mobile wallet payments such as Kris+. Previously saved Amaze + Citi Rewards selections migrate to Citi Rewards.

Added Trust Freedom's 1.3 mpd Miles mode and no-FCY-fee option. Corrected Chocolate's local cap and balance requirement, OCBC's Watsons promotion cap, and UOB Preferred Visa shopping details. UOB PRVI's 5 mpd overseas dining/shopping promotion is noted with its registration, qualifying-spend and bonus-cap conditions; the displayed base rate remains conservative and the promotion ends on 31 December 2026.

MileLion's master category guide still displays its **8 October 2026** date and stale Amaze entries, so the checker snapshot remains an unmodified record of that guide rather than reflecting the newer articles.

Sources: [Instarem closure](https://www.instarem.com/en-sg/), [MileLion Amaze alternatives](https://milelion.com/2026/12/19/amaze-is-dead-what-now/), [shopping cards](https://milelion.com/2026/12/26/best-credit-cards-for-shopping/), [Chocolate Visa](https://milelion.com/2026/09/23/review-chocolate-visa-card/), [OCBC Rewards promotion](https://milelion.com/2026/07/01/ocbc-rewards-card-offering-6-mpd-for-watsons-and-selected-e-commerce-platforms/) and [UOB PRVI promotion](https://milelion.com/2026/11/18/uob-prvi-miles-cards-offering-5-mpd-on-overseas-shopping-and-dining/).

## Lounge Benefits Refresh — 7 December 2026

Updated the lounge table for 2026 changes and MileLion's latest lounge guide:

- UOB Visa Infinite Metal Card: 12 DragonPass visits per membership year from 1 June 2026. Guests use the cardholder's visits; there is no separate free guest allowance.
- StanChart Priority Banking VI: 2 visits below S$200K AUM and 6 at or above S$200K; Priority Private customers (AUM ≥S$1.5M) retain 24 visits, but guests use visits from 1 July 2026.
- AMEX Platinum Charge: updated to one guest in MileLion's 2026 guide.
- OCBC Premier Visa Infinite and supplementary OCBC VOYAGE: MileLion reports guest sharing in practice despite the terms and conditions; the app marks this as reported rather than issuer-confirmed.

The lounge tab also flags that Priority Pass chargeable visits and guest fees rise from US$35 to US$38 from 6 January 2027. Citi and UOB publish 1 January 2027 as the effective date, while Priority Pass itself says 6 January.

Sources:

- [Priority Pass fee increase and Singapore card implications](https://milelion.com/2026/12/02/priority-pass-raising-visit-fees-to-us38-from-january-2027-removing-unlimited-visits-for-paid-memberships/)
- [2026 credit card lounge benefits guide](https://milelion.com/2026/08/31/best-credit-cards-for-airport-lounge-access/)
- [UOB Visa Infinite Metal lounge change](https://milelion.com/2026/05/03/psa-uob-visa-infinite-metal-card-losing-unlimited-lounge-access-from-1-june/)
- [Standard Chartered Priority Banking lounge changes](https://milelion.com/2026/05/29/standard-chartered-cuts-priority-banking-lounge-visits-removes-priority-private-guest-benefit/)

## November 2026 Data Refresh

Checked MileLion on **7 November 2026**. Its category guide and the stored guide snapshot still show **8 October 2026**; newer articles and AMEX's issuer pages provide the following updates:

| Card | Updated rule |
| --- | --- |
| AMEX KrisFlyer Credit Card | Local and FCY earn rates increased from 1.1 to **1.3 mpd**, effective 1 November. |
| AMEX KrisFlyer Ascend | Local and FCY earn rates increased from 1.2 to **1.5 mpd**, effective 1 November. |
| AMEX PPS / Solitaire PPS | Local earn rates increased to **1.5 mpd**. FCY earns 1.5 mpd on the first S$3,800 per calendar month, then 2 / 2.4 mpd respectively on the excess only. PPS membership is required. |
| DBS Vantage | Local earn rate reduced from 1.5 to **1.4 mpd**, effective 2 November. FCY remains 2.2 mpd. |
| Maybank Horizon Visa Signature | **3.2 mpd** on CNY/HKD/IDR/JPY/MYR/TWD/KRW/THB spending from 1 November 2026 to 31 January 2027; other FCY remains 2.8 mpd. Requires S$800 eligible spending per calendar month; otherwise 1.2 mpd. |

Existing government-services, private-hospital and Chubb-only insurance entries use the revised AMEX base rates without changing their eligibility restrictions. AMEX's 2 mpd SIA/Scoot entries are unchanged. Local and FCY entries were added for the existing PPS cards, and FCY entries for KrisFlyer/Ascend.

The tables and both advisors share `DATA` in [index.html](./index.html), so no Worker data deployment is needed. Maybank's conditional 3.2 mpd promotion and PPS's higher FCY tiers are shown in the rate display and remarks; sorting and advisor estimates retain 2.8 and 1.5 mpd respectively rather than assuming currency eligibility or prior monthly spending. These are conservative estimates, not a full promotion/threshold calculator.

Sources:

- [AMEX KrisFlyer earn-rate increase](https://milelion.com/2026/11/03/amex-krisflyer-credit-card-increases-earn-rates-to-1-3-mpd/)
- [AMEX Ascend changes, including PPS earn-rate comparisons](https://milelion.com/2026/11/02/nerfed-amex-krisflyer-ascend-boosts-earn-rate-to-1-5-mpd-but-removes-hilton-free-night-voucher/)
- [AMEX PPS issuer page](https://www.americanexpress.com/sg/credit-cards/singapore-airlines-pps-club/) and [Solitaire PPS issuer page](https://www.americanexpress.com/sg/credit-cards/singapore-airlines-solitaire-pps-card/)
- [DBS Vantage changes effective in November](https://milelion.com/2026/09/29/dbs-vantage-card-cuts-local-earn-rates-to-1-4-mpd-adds-free-limo-rides-and-annual-fee-waiver/)
- [Maybank Horizon November–January promotion](https://milelion.com/2026/10/31/maybank-horizon-visa-signature-offering-3-2-mpd-on-selected-fcy-spend-2/)

Other November news does not change the unconditional card earn rates tracked here: DBS/HSBC welcome offers, AMEX Accor status, DBS Treasures limo/fee-waiver benefits, Ascend's removal of Hilton benefits, [targeted OCBC 8% FCY cashback](https://milelion.com/2026/11/01/ocbc-credit-cards-offering-8-cashback-on-fcy-spending-with-very-few-exclusions/), and [Pelago's additional Kris+ miles](https://milelion.com/2026/11/05/earn-up-to-12-mpd-on-pelago-bookings-for-november-2026/). Targeted cashback and merchant/platform miles are not added to general card rates.

The scheduled [MileLion checker](./scripts/check_milelion.py) compares only the category guide; it does not monitor individual articles or automatically apply effective-dated changes. The snapshot is deliberately unchanged because the live guide has not changed.

## Getting Started

Open `index.html` in any modern browser — no build step or server required. The Card Advisor feature requires the deployed Cloudflare Worker endpoint.

## License

MIT

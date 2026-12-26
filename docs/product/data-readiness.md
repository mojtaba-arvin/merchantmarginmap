# Data readiness and access requirements

## Current readiness

**Portfolio status: DEFER.** The data research supports a **conditional** path for a narrow, human-reviewed workflow only after merchant-authorized first-party data and source permissions are obtained. This is not approval to implement, launch, or process live data.

The proposed initial evaluation is one merchant, one product family, and two sales channels. No customer sample, provider agreement, seller credential, pilot, or integration has been supplied or tested.

## Primary data path

The highest-fit source is merchant-owned operational data:
- POS/ERP/accounting and marketplace order exports.
- Purchase invoices and supplier cost records.
- Inventory movements, stock availability, and replenishment data.
- Returns, refunds, discounts, fees, and shipping records.
- Marketplace payout statements and bank receipts.
- Tax invoices and accountant-approved tax treatment.

A merchant's account access does not automatically grant the product permission to scrape, store, process, redistribute, pool, or train on platform data. Obtain written authority and verify each platform's API/export, analytics, derivative-use, support-provider, retention, and hosting terms.

The conservative starting route described in the research is merchant-generated exports or read-only access. No bulk scraping or autonomous price publication.

## Public and reference data

| Source | Appropriate use | What it cannot prove |
|---|---|---|
| [UCI Online Retail II](https://archive.ics.uci.edu/dataset/502/online+retail+ii) | Import, line-item, SKU/invoice joins, time ordering, cancellations, returns, missing-value, and sales-summary tests | Current local merchant behavior, landed cost, platform fees, replacement cost, channel profitability, cash conversion, tax treatment, or competitor response |
| [Google Merchant Center Market Insights](https://support.google.com/merchants/answer/11311850) | Conditional price benchmark context for eligible merchant accounts and matching products | A universal competitor feed, all local products, realized merchant revenue, or unrestricted cross-tenant redistribution/model training |
| [ECB Data Portal](https://data.ecb.europa.eu/) and [FRED](https://fred.stlouisfed.org/) | Official macroeconomic and reference FX series where the exact series and terms fit | The merchant's actual executed FX rate or local payout conversion |
| Synthetic fixtures | Engineering and edge-case tests | Market representativeness, model performance, legal access, or real-world outcomes |
| Merchant-authorized first-party records | Actual target workflow and unit-economics validation | Cross-merchant generalization unless separately authorized and evaluated |

UCI Online Retail II is a historical UK retailer dataset from 2009–2011. The reviewed publisher metadata reported 1,067,371 rows and a CC BY 4.0 license. It is a useful transaction-data proxy, not a margin ground-truth corpus or representative local merchant cohort. Review the exact publisher terms and attribution before use.

## Channel access boundaries

- **Digikala:** the researched marketplace SDK exposes seller finance, payout, invoice, commission, and product-pricing surfaces, subject to the seller's exact scopes and permissions. An SDK endpoint does not prove that a seller token is authorized or that a published package contains the latest inspected source.
- **Basalam:** researched product, parcel, and discount operations do not establish a verified finance/payout ledger. Discount and product-update calls can mutate the live seller store.
- **Snapp Shop and Tapsi Shop:** researched product/order operations do not establish payout, settlement, or fee-statement parity with Digikala.
- **Torob:** documented product/shop APIs relate to the merchant's own catalog, status, and permitted shop signals. They are not a general API for retrieving arbitrary rival sellers' current prices. Do not scrape public consumer pages or infer competitor-data permission.
- **Google Merchant Center:** Market Insights is conditional account data with product identity matching such as GTIN; it is not a universal census of competitor prices.

These are research observations, not live integrations or granted permissions. Revalidate exact API versions, seller scopes, rate limits, terms, and response semantics before any use.

## Competitor-price evidence

Any competitor observation must record source, capture time, source URL/account where permitted, exact product/variant match, pack size, condition, delivery geography, tax inclusion, seller reliability, and match confidence. Otherwise label the comparison approximate or suppress it. Expire stale observations.

Do not coordinate prices, exchange non-public future pricing intentions, or optimize toward a competitor's confidential future price. Obtain competition-law review for any market-intelligence workflow.

## Legal, privacy, and operational gates

Before ingesting real merchant data:
1. Name the merchant and data controller; verify authority for each account and source.
2. Confirm purpose, notice, consent or other lawful basis, partner contract, and permitted derivative use.
3. Confirm whether each channel permits automated access, export, storage, analytics, support-provider processing, and cross-border hosting.
4. Classify commercially confidential prices, margins, supplier costs, and sales data; enforce tenant isolation, least privilege, encryption, and audit.
5. Define retention, correction, deletion, revocation, backup, and incident-response requirements.
6. Pin current tax-invoice guidance, circulars, rates, exemptions, and effective dates; obtain accountant review.
7. Define currency and FX policy explicitly, including source unit, Rial/Toman display, IRR/IRT, executed versus reference rate, timestamp, and rounding.
8. Obtain permission for competitor observations or a documented partner feed before collecting them.

## Evidence not obtained

The research did not download dataset bytes, test gated accounts or API credentials, obtain provider agreements, inspect a customer sample, run a live integration, or complete independent legal review. No merchant pilot or representative local outcome set is established.

## Conditional acceptance path

A narrow human-reviewed evaluation may proceed only after an authorized first-party sample covers routine and edge cases with stable product IDs, timestamps, source lineage, and correction paths. Reconcile at least one complete merchant period from order line through invoice, fulfillment, returns/refunds, channel fee, payout, and bank receipt. Use accountant-reviewed expected values for a stratified sample.

Do not claim production profitability, causal price elasticity, generalized recommendation accuracy, or market performance from public proxies or synthetic fixtures.

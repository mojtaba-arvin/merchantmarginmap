# Research and reusable references

## Research status

The existing research reviewed public datasets, official marketplace documentation, and a dozen named open-source or methodology candidates plus additional screening-only leads. The summary below preserves the most relevant findings and their limitations. It is a research map, not a procurement recommendation, architecture choice, or approval to adopt code.

Before reuse, recheck the exact source commit, release artifact, license, dependencies, security advisories, maintenance status, and commercial distribution obligations.

## Open-source and methodology candidates

| Candidate | Research relevance | License/status | Limitation and safe interpretation |
|---|---|---|---|
| [Lemon Ecom](https://github.com/MakeSomeFakeNews/lemon-ecom) | Closest integrated analogue: multi-marketplace ERP, competitor-price snapshots, repricing rules, SKU profitability, settlement-fee allocation, stock/forecasting, and financial reporting | GPL-3.0 | Strong functional overlap, but copyleft obligations require legal review before embedding or distributing derivative work |
| [Spree](https://github.com/spree/spree) | Headless commerce primitives: channels, catalogs, price lists, market/customer-group/volume rules, scheduled pricing | BSD-3-Clause | Does not provide merchant profitability, competitor intelligence, elasticity, or cash forecasting |
| [OpenLinker](https://github.com/openlinker-project/openlinker) | Multi-channel order/inventory orchestration, connection-level pricing formulas, per-source overrides, price-sync workflows | Apache-2.0; research described it as alpha/pre-1.0 | Useful operations analogue, not a complete merchant financial copilot |
| [ERPNext](https://github.com/frappe/erpnext) | Accounting, price lists, transaction pricing rules, stock ledger, and profitability reports | GPL-3.0 | Existing ERP/accounting foundation; not the integrated competitor/elasticity decision layer |
| [Iranian Marketplaces SDK](https://github.com/Goldis-Team/iranian-marketplaces-sdk) | Digikala finance, payout, invoice, commission, and pricing surfaces; product/order operations for other researched marketplaces | MIT; alpha | Seller scopes and live access are conditional; published package and current source were not identical in the reviewed snapshot; do not assume settlement parity across channels |
| [FreeAmir](https://github.com/Jooyeshgar/FreeAmir) | Iran-localized accounting, invoices/returns, weighted-average inventory cost, ancillary landed costs, and tax-invoice workflow | Root LICENSE/READMEs say GPL-3.0 while inspected package metadata says MIT | Treat as GPL-3.0 until the conflict is resolved; active-development and production-readiness caveats require independent review |
| [PricePilot](https://github.com/rooshyp/pricepilot) | Deterministic price scenarios, contribution-profit examples, sensitivity, experiment proposals, and evidence gates | No root LICENSE found in the reviewed tree | Methodology reference only; do not reuse code without explicit permission |
| [Retail Price Revenue Optimisation](https://github.com/ozzienobayrak/Retail_Price_Revenue_Optimisation) | Small pricing-simulation/UI reference | MIT | Inventory was approximated and prebuilt artifacts/tests were limited; not production evidence |
| [Multi-store elasticity reference](https://github.com/DiscM/reco_elasticity_project) | Weekly-panel and scenario pipeline for multi-store pricing/elasticity experiments | MIT | Synthetic 60-SKU/5-store data; simple OLS lacked panel controls and included heuristic assumptions |
| [Retail Brain](https://github.com/SwagataJ/retail-brain) | Integrated retail forecast/customer/pricing/copilot reference | Apache-2.0 | Generated data were synthetic with response patterns embedded by the generator; architecture reference only |
| [Retail price elasticity optimization](https://github.com/prim3-ui/retail-price-elasticity-optimization) | Price-elasticity methodology using a UK transaction sample, month effects, bounded price rules, and uncertainty scenarios | MIT | One retailer/year, no observed unit costs, assumed margin inputs, and no causal experiment |

Several additional pricing/elasticity repositories were screening-only or had no root license in the reviewed tree. Public visibility is not a reuse license. No code is adopted or selected by this document.

## Reusable capability areas to investigate

The research points to recurring capability needs around:
- Constraint-aware optimization and scenario simulation.
- Pricing, margin, and revenue calculations.
- Product/SKU identity matching and catalog enrichment.
- Evaluation datasets, regression checks, drift, and model/prompt quality.
- Financial normalization and reconciliation for orders, invoices, fees, payouts, and cash.

These are capability categories, not named dependencies or architecture decisions. Whether a shared component, existing ERP, or standalone capability is appropriate remains unresolved.

## Dataset and external evidence

- **Merchant-owned records:** highest semantic fit for real unit economics, but require a named merchant, lawful authority, representative exports, and reconciliation. No such sample was supplied or inspected.
- **UCI Online Retail II:** CC BY 4.0 historical UK transaction data; useful for import and transaction analytics tests, not actual margins, local tax/fees, replacement cost, cash conversion, or competitor response.
- **Google Merchant Center Market Insights:** conditional account data and product matching; not a universal competitor feed or unrestricted cross-tenant dataset.
- **ECB/FRED:** reference macro/FX context only; not the merchant's executed FX rate.
- **Synthetic data:** engineering-only; cannot establish real-world model performance or market fit.

No dataset bytes, gated account, API credential, provider agreement, or customer data were acquired or tested in the reviewed research.

## Financial and model-quality cautions

- Use the merchant's existing accounting system as the financial source of truth; do not silently create a parallel ledger.
- Distinguish order gross, discounts, tax, platform fee, payment fee, shipping, refunds, settlement, payout initiated, and bank cash received.
- Keep purchase invoice cost, weighted-average inventory cost, landed ancillary cost, and current replacement cost distinct and dated.
- Keep observed elasticity null when evidence is inadequate; any fallback is an explicit scenario assumption, not an observation.
- Observational price/sales correlation is not causal elasticity. Promotions, seasonality, competitor changes, stockouts, assortment changes, and supply shocks can confound results.
- Use merchant-approved controlled experiments with pre-registered metrics and guardrails before making causal or performance claims.
- Price writes remain disabled by default and require explicit approval, margin-floor checks, and post-write verification.

## Research revalidation

Before relying on any candidate, recheck current repository/release, license and package metadata, exact source/artifact correspondence, seller permissions, API terms, rate limits, tax guidance, dataset terms, and commercial use rights. A research result is not proof of access or production suitability.

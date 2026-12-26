# Product scope and boundaries

## Product boundary

MerchantMarginMap is a proposed merchant-facing decision-support workspace for product/channel economics, pricing scenarios, replacement-cost awareness, inventory context, and liquidity visibility. It is not an accounting system of record, ERP replacement, marketplace, payment processor, lender, or autonomous repricing engine.

## Candidate capabilities

The following are discovery-level capabilities, not approved implementation commitments:

- **Multi-channel sales visibility:** organize merchant-authorized sales and order records across selected channels.
- **Cost visibility:** account for channel commissions, payment fees, shipping, packaging, fulfillment, discounts, returns, and relevant acquisition costs.
- **Product-level economics:** identify products with high sales but weak or negative contribution when the required costs are known.
- **Channel comparison:** compare the same product across channels using consistent product identity, cost allocation, and time windows.
- **Pricing scenarios:** compare candidate prices against declared cost and contribution assumptions; show the basis and sensitivity.
- **Replacement-cost awareness:** show when current replenishment cost differs materially from historical purchase or weighted-average cost.
- **Competitor context:** compare only sufficiently matched products and variants using permitted, timestamped observations.
- **Inventory and liquidity context:** relate stock, replenishment timing, supplier obligations, returns, and expected payouts to cash availability.
- **Natural-language explanation:** explain calculations, missing data, assumptions, and possible trade-offs in accessible language.

## Conditional and deferred capabilities

These areas require further evidence and approval:
- Price elasticity and demand-response estimation.
- Automated or scheduled price changes.
- Discount, promotion, and stock updates.
- Cross-merchant benchmarks or pooled market intelligence.
- Predictive demand and inventory optimization.
- Cash-flow forecasts beyond transparent, bounded scenarios.
- Embedded finance, working capital, lending, credit, and payment initiation.

No conditional capability is authorized by this documentation.

## Explicit exclusions

- Replacing the merchant's accounting ledger, tax records, ERP, or inventory system of record.
- Treating GMV or gross order value as earned revenue, profit, or cash received.
- Treating gross margin as contribution margin or net profit.
- Inferring costs, taxes, fees, FX, or settlements when values are unknown.
- Scraping competitor websites, marketplaces, social accounts, or authenticated seller panels without explicit permission and a permitted access method.
- Publishing prices, changing discounts/promotions, changing stock, placing purchase orders, initiating payments, or moving funds autonomously.
- Giving tax, accounting, investment, credit, or lending advice.
- Claiming that an observational price correlation is causal elasticity or that a simulated response predicts actual market behavior.

## Human authority and approval

The merchant retains authority over commercial decisions. A future recommendation must be reviewable and tied to:
- The merchant, SKU/variant, channel, and relevant source snapshot.
- Cost basis, fee schedule, tax/FX assumptions, margin floor, and freshness.
- Expected impact range, uncertainty, and explicit reason.
- Approval identity, timestamp, and scope.

Any future write must be separately authorized for the exact merchant, product/variant, channel, old/new values, cost snapshot, margin floor, reason, and expiry. A write would also require post-write read-back and reconciliation. Price and promotion writes remain disabled by default.

## Data and trust boundaries

- Merchant-owned records are the primary source for actual sales, costs, inventory, and cash.
- Marketplace APIs and account insights are conditional on seller scopes, partner approval, and terms.
- Competitor data must be lawfully collected and accurately matched; stale or ambiguous observations must be suppressed or clearly labeled.
- Customer pricing, margins, supplier costs, and sales are commercially confidential and must be tenant-isolated and purpose-limited.
- Cross-customer benchmarking requires separate lawful authority, de-identification, sufficient cohort size, and privacy review.

## Product status

The product remains **DEFER**. The existence of this repository and the documentation does not authorize product implementation, launch, live data processing, price execution, or financial activity.

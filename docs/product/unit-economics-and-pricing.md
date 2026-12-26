# Unit economics and pricing semantics

## Purpose

This document records the business meanings that any future product or pricing scenario must preserve. It is not an API, database schema, ledger implementation, accounting policy, or architecture decision.

## Identity and commercial events

A product/channel result must be attributable to the relevant merchant, legal seller, channel, channel account, order, order line, canonical SKU, variant, bundle/component relationship, currency, and unit. GTIN or barcode identifiers should be used only where they actually identify the same product and variant.

Keep the commercial event and its timing explicit:
- Order created, accepted, fulfilled, delivered, cancelled, returned, refunded, exchanged, or disputed.
- Event time and ingestion time are separate.
- Order date, invoice date, fulfillment date, settlement date, payout date, and bank-credit date are not interchangeable.

## Revenue and deductions

Preserve the components needed to explain what the merchant actually earned:
- List price and actual line price.
- Discount allocation and who funded a voucher or subsidy.
- Shipping charged to the buyer.
- Tax included or excluded and its applicable treatment.
- Refunds, credit notes, cancellations, reversals, and chargebacks.
- Platform commission, payment fee, and other channel deductions.
- Settlement amount and the cash ultimately received.

Gross merchandise value (GMV) is not revenue or profit. Gross order value is not net sales. Net sales must explicitly define discounts, cancellations, returns, and tax treatment. A tax invoice being issued or accepted does not prove that the merchant has been paid.

## Cost basis

Candidate costs include:
- Purchase invoice cost.
- Landed freight, customs, insurance, and other ancillary acquisition costs.
- Packaging, pick/pack, fulfillment, and shipping subsidy.
- Payment fees and marketplace commissions.
- Seller-funded promotions and discounts.
- Return handling, damage, write-off, and other variable costs.
- Inventory carrying cost where relevant.

Each amount must state whether it is estimated, invoiced, accrued, or settled. Unknown fees or costs remain unknown, not zero.

## Inventory and replacement cost

Keep these concepts distinct:
- Historical purchase invoice cost.
- Weighted-average or other declared inventory valuation.
- Landed ancillary cost.
- Current supplier replacement quote and its validity period.
- Available, reserved, damaged, and received stock.
- Replenishment quantity, lead time, and supplier payment terms.

A replacement-cost price floor must identify its source, quote age, replenishment quantity, freight/tax assumptions, and target contribution. A new replacement quote must not silently rewrite historical cost of goods sold.

## Settlement and cash

Cash-flow analysis is based on dated receipts and disbursements, not accrual revenue alone. Distinguish:
- Expected settlement and actual payout.
- Reserves, withholdings, and fee deductions.
- Payout batch and bank receipt.
- Supplier due dates, purchase orders, operating expenses, refunds, and existing obligations.
- Reconciliation status between order, invoice, payout, and bank statement.

A sales forecast is not a cash forecast. A merchant can have high order volume and still face a liquidity gap because of settlement lag, refunds, supplier terms, or replenishment costs.

## Tax and currency

Tax rates, exemptions, invoice schemas, and effective dates can change. Preserve the authoritative source/version and effective interval for every tax assumption. A merchant's accountant must approve tax-inclusive/exclusive, recoverability, return, discount, and inventory-capitalization treatment before the product presents it as advice.

Preserve the source currency and unit exactly. Distinguish Rial, Toman, IRR, and IRT explicitly where applicable; use decimal-safe arithmetic and never infer or silently scale currency units from the amount's magnitude. Distinguish an executed merchant FX rate from an official reference series.

## Metric definitions

- **GMV:** gross merchandise/order value under an explicitly stated convention; not revenue, margin, or cash.
- **Net sales:** gross line amounts adjusted for the documented discount, cancellation, return, refund, and tax treatment.
- **Gross margin:** requires a declared cost-of-goods-sold valuation method.
- **Contribution margin:** must name the included variable channel, payment, fulfillment, promotion, shipping, and return costs.
- **Cash flow:** dated receipts and disbursements, not accrual revenue alone.
- **Price floor:** a scenario based on a declared cost basis, relevant variable costs, tax/fee treatment, and target contribution; not a universal or legally required minimum price.

If required cost or settlement fields are incomplete, label the result as partial contribution or an illustrative scenario, not net profit. Show a range and sensitivity when cost, FX, tax, or settlement inputs are uncertain.

## Elasticity and demand evidence

Observed price changes and sales changes are not automatically causal. Promotions, seasonality, competitor moves, stockouts, assortment changes, distribution, and supply shocks can confound the relationship.

Any future elasticity analysis must:
- Require enough independent price variation and adequate history.
- Separate promotional and non-promotional periods where appropriate.
- Preserve product identity and channel context.
- Report evidence months, observation/pair count, dispersion, omitted variables, and confidence limitations.
- Keep elasticity null or diagnostic when evidence is weak; any fallback value must be labeled as a scenario assumption, never an observed estimate.
- Avoid extrapolating beyond observed price support.

Causal claims require an appropriately designed merchant-approved experiment, not an observational correlation. A controlled test should pre-register its primary metric and guardrails, control/treatment, duration, contamination checks, and stock-availability requirements.

## Recommendation and approval record

A future recommendation should include:
- Source links and timestamps.
- Product/variant and channel match confidence.
- Cost basis, fee schedule, tax/FX assumptions, and price floor.
- Scenario assumptions, sensitivity, uncertainty, and expected impact range.
- Last-updated time, explanation, and expiry.
- Merchant approval and audit evidence before any write.

No recommendation may publish a price, discount, promotion, stock change, purchase order, payment, or transfer without separate explicit authorization. All such writes remain outside the current product scope.

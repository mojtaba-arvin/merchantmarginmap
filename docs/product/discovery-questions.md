# Product discovery questions

These questions identify evidence needed to validate MerchantMarginMap. They intentionally do not prescribe an API, schema, package, service, provider, architecture, model, or implementation.

## Buyer, merchant, and workflow

1. Which merchant segment, category, and channel mix has the clearest recurring profitability problem?
2. Who is the economic buyer, daily user, accountable product owner, and decision approver?
3. Is the first buyer a merchant, an accountant/adviser, a marketplace, or a POS/ERP provider?
4. Which exact decision should the first workflow improve: product profitability, channel choice, price floor, replenishment, or liquidity?
5. Which one merchant, product family, and two channels could support a lawful, representative evaluation?
6. What current ERP, accounting, marketplace, POS, or spreadsheet workflow is already the source of truth?
7. What evidence would show that a standalone product is needed rather than a feature in an existing merchant system?

## Product and financial semantics

8. Which cost components are required for the first contribution calculation?
9. How are discounts, vouchers, returns, refunds, chargebacks, shipping, packaging, and platform fees allocated?
10. Which cost basis is appropriate for the first price-floor scenario: invoice cost, weighted-average cost, landed cost, or current replacement cost?
11. How are replacement quotes validated, timestamped, and expired?
12. How should product bundles, variants, duplicate SKUs, and channel-specific identifiers be matched?
13. What does the merchant mean by profit, margin, contribution, cash available, and acceptable price?
14. Which tax treatments must be approved by the merchant's accountant?
15. How will Rial/Toman, IRR/IRT, FX sources, and rounding be handled without inferred unit conversion?

## Channel and competitor data

16. Which channel exports or APIs are available to the first merchant under written authority?
17. Which seller scopes are needed for product, order, finance, invoice, commission, payout, or price-update endpoints?
18. Which channels expose actual fees and settlements, and which expose only product/order data?
19. What is the permitted source for competitor observations?
20. How will exact product/variant, condition, pack size, delivery geography, tax inclusion, seller reliability, and observation time be matched?
21. What freshness threshold makes a competitor observation stale?
22. Are manual snapshots sufficient for the first evaluation, or is a permitted partner feed required?

## Data rights, privacy, and compliance

23. Who owns each account and who can authorize access for the merchant?
24. What terms permit collection, storage, analytics, derived metrics, support-provider processing, and cross-border hosting?
25. What data must remain tenant-isolated, encrypted, audited, and purpose-limited?
26. What retention, correction, deletion, revocation, backup, and incident-response requirements apply?
27. Which jurisdiction and hosting region govern the first pilot?
28. Which tax, privacy, platform, competition, and consumer/SME rules require qualified legal or accountant review?

## Pricing methodology and evaluation

29. What minimum history and independent price variation are needed before elasticity is even diagnostic?
30. How will promotions, seasonality, stockouts, assortment changes, competitor moves, and supply shocks be controlled or disclosed?
31. Which primary metric and guardrails should a merchant-approved price experiment pre-register?
32. What sample size, duration, control/treatment, and contamination checks are feasible?
33. How will recommendation uncertainty and incomplete cost coverage be displayed?
34. What evidence would justify a price recommendation versus a scenario-only warning?
35. How will the workflow prove that a recommendation improved realized contribution rather than only predicted revenue?

## Approval, commercial model, and readiness

36. Who can approve a price, discount, promotion, or stock change?
37. What exact evidence must be attached to a future approval, and how will a post-write result be reconciled?
38. Is a subscription SaaS model acceptable to the first merchant segment, and what willingness-to-pay evidence supports it?
39. Is Persian-language assistance a meaningful differentiator for the selected workflow and user group?
40. What evidence would justify changing the current DEFER status or authorizing a focused pilot?

# MerchantMarginMap product documentation

This directory records the multi-channel merchant pricing and financial decision-support concept, its product boundaries, unit-economics semantics, data readiness, research references, adjacent products, provisional naming status, and open discovery questions.

## Documents

- [Product overview](overview.md) — merchant problem, intended users, concept, candidate workflow, and unvalidated commercial hypotheses.
- [Product scope and boundaries](scope.md) — candidate capabilities, exclusions, merchant authority, and deferred areas.
- [Unit economics and pricing semantics](unit-economics-and-pricing.md) — commercial events, costs, inventory, settlement, cash, currency, tax, margin, and price-scenario evidence.
- [Data readiness and access requirements](data-readiness.md) — primary data dependencies, public-data limitations, channel/API constraints, and compliance gates.
- [Research and reusable references](research-landscape.md) — datasets, marketplace interfaces, open-source analogues, and license caveats.
- [Competitive landscape](competitive-landscape.md) — directional comparison with Pricefx, Prisync, and Omnia Retail.
- [Naming status](naming.md) — provisional working identity and outstanding checks.
- [Discovery questions](discovery-questions.md) — evidence required before the product boundary, buyer, data, and operating model can be validated.

## Current status

The product remains **DEFER**. The data research supports a conditional discovery path for a narrow, human-reviewed workflow only when merchant-authorized first-party data and the required source permissions exist. No merchant sample, customer agreement, pilot, integration, or legal approval has been verified.

No named buyer, product owner, pilot merchant, validated market size, measured margin improvement, ROI, or production model is established. Repository creation does not change the product disposition or authorize implementation.

## Documentation principles

- Treat merchant sales, costs, prices, margins, inventory, and cash information as commercially confidential.
- Preserve source, timestamp, currency, unit, status, and provenance for every financial value.
- Keep order value, earned revenue, contribution, accounting profit, settlement, and bank cash distinct.
- Treat missing, stale, unauthorized, or unreconciled amounts as unknown, not zero.
- Use competitor observations only when the source and collection method are permitted; record exact product-match confidence and observation time.
- Distinguish observed elasticity from modeled assumptions and causal experiment results.
- Keep every consequential price or promotion change under explicit merchant approval.
- Do not infer access rights, data representativeness, legal compliance, or production readiness from a public API, benchmark, or repository.
- Do not introduce architecture, API, schema, provider, deployment, or implementation decisions through product documentation.

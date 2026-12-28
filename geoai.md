# Case study 1 — KUBERA GeoAI

**Property evidence that is useful, traceable and honest about gaps**

[Live demonstration](https://kubera-geoai.pages.dev/) · Assessment: 23–27 December 2026

## Problem and approach

Property research often combines transaction records, energy certificates and location information. The risk is not just missing data but presenting a low-confidence match as a fact. I defined an evidence-first demonstration: an interactive map, source-linked property cards and exportable reports, with missing information and matching limits visible to the user.

The product uses selected completed-sale snapshots for Mitcham and Croydon, rather than a live listing feed. An AI assistant answers within the available evidence. The implementation and its independent checks were carried out with AI coding assistants under my direction.

## What was verified

| Check | Observed result |
|---|---|
| Map, 23 and 26 Dec | 581 completed-sale records (107 Mitcham + 474 Croydon); area switching worked. |
| Sample review, 23 Dec | 10 cards reviewed with PDF outputs. Eight EPCs opened in the official register; two marked MISSING. |
| Transaction cross-check | Seven of ten sample transaction IDs matched the available 2026 Land Registry file; three remained unverified. |
| Assistant, 23 Dec | Six targeted questions passed, including requesting a full postcode before resolving a contradictory property description. |
| Import and export, 23 Dec | Two synthetic CSV records imported and a PDF downloaded. Locations used postcode centres; imported EPCs were not verified. |
| Availability, 27 Dec | Public homepage returned HTTP 200. |

These are bounded acceptance checks, not a claim about every record or question.

## Sources and limits

Sources include [HM Land Registry Price Paid Data](https://www.gov.uk/government/statistical-data-sets/price-paid-data-downloads), the [official EPC register](https://www.gov.uk/find-energy-certificate) and [Environment Agency planning flood information](https://www.gov.uk/get-flood-risk-information-for-planning-application). Reuse depends on each provider's terms; open access is not blanket commercial permission.

Snapshots can become stale. Postcode-level location or mapped flood extent does not establish an individual property's risk. The demo is not a valuation, legal or insurance service and is not evidence of commercial adoption.

## What I learned

A reliable demonstration must communicate not only what is available but also what is missing or unverified. Data quality, truthful outputs and manageable acceptance criteria matter as much as the interface.

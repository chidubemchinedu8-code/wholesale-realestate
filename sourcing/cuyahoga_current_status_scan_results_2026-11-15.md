# Cuyahoga Current-Status Scan — Results Log

**Retrieved:** 2026-11-15  
**Queue:** `sourcing/cuyahoga_scan_manifest_from_worklist_2026-11-15.csv`  
**Scope completed in this log:** source ranks 1–51 of 51  
**Detailed rows:** `cuyahoga_current_status_scan_results_2026-11-15.csv`

## Purpose and evidence standard

This is a segregation pass, not underwriting. It checks whether a worklist address has sufficiently current public listing evidence to be considered for the next gate. The original worklist’s “live”/“Active” label is historical input, **not** current confirmation.

A row may be marked `active-stated` only where a public page or MLS-syndicated card displayed a for-sale state. It is not an active-listing confirmation unless there is retained direct, current broker/MLS evidence without a date, price, or listing-cycle conflict. The log explicitly distinguishes:

- **direct current listing evidence** — only retained when a broker IDX page itself presented a contemporaneous status;
- **MLS-syndicated / public-card evidence** — discovery only; and
- **historic, missing, or conflicting evidence** — not eligible for underwriting.

The public cards returned inconsistent or temporally unreliable listing-cycle information. In particular, some indexed cards displayed dates later than this session’s 2026-11-15 retrieval date. Those cards were not accepted as current evidence, and no later-than-retrieval-date facts were used to confirm status.

## Final status inventory (all 51 ranks)

| Inventory bucket | Count | Addresses | Treatment |
|---|---:|---|---|
| **Current public active — preliminary** | **3** | 12010 Farringdon; 3216 W 95th; 2166 W 93rd | Retained only for the next eligibility gate. Each has a dated, broker/MLS public page showing an active status and worklist-matching core facts; status must be rechecked at that gate. None has been underwritten. |
| Sold/off-market public record | 2 | 9206 Miles; 10606 Olivet | Segregated from the active path unless a newer direct MLS relist is independently established. |
| Excluded nonstandard path | 2 | 3654 E 53rd; 710 Linn | 3654 E 53rd remains mixed-use/storefront excluded. 710 Linn carries a public no-wholesalers restriction, so it cannot enter the ordinary assignment/wholesale lane. |
| Unresolved or hold | 44 | All other source ranks | Includes no-exact-listing results, stale syndication, price/listing-cycle conflicts, material fact conflicts, existing canonical holds, safety/remediation, property identity, legal use, tenancy/access, and estate/code/POS/title gates. No row in this bucket may advance to underwriting. |

### Current-public-active preliminary set

| Rank | Address | Dated direct public evidence retained | Why it is not yet an acquisition candidate |
|---:|---|---|---|
| 40 | 12010 Farringdon Ave | Broker/MLS page for MLS 5252574, active at $95,000, 2 bed / 1 bath / 900 sf; page dated 2026-10-24. | Verify status again, extra-lot inclusion, as-is condition, scope, code/POS, and systems. |
| 43 | 3216 W 95th St | Broker/MLS pages for MLS 5245168, active at $99,900, 3 bed / 1 bath / 1,440 sf; pages dated 2026-09-30 and 2026-10-12. | Confirm condition/systems/code-POS and reconcile above-grade versus total/basement area before underwriting. |
| 45 | 2166 W 93rd St | Broker/MLS pages for an active $110,000 cycle, 3 bed / 1 bath / 1,342 sf. | Reconfirm listing status and demonstrate a condition-matched, exit-specific all-in-basis discount before any fair-condition analysis. |

`3716 E 50th` is the only scanned record with retained broker IDX evidence specifically showing **Contingent**. It is treated as unavailable pending, not as an active opportunity. It also has material price and size conflicts with the worklist.

The detailed CSV's `status_inventory_bucket` column is the authoritative machine-readable partition.

## Controls preserved

- No agents, owners, brokers, courts, municipalities, or occupants were contacted.
- No property was promoted into an active acquisition inventory.
- No comp work, repair budget, MAO, offer, contact enrichment, or outreach was performed.
- Portal/IDX facts, pricing, rents, and status remain preliminary public discovery only.
- The immutable 254-record canonical Cuyahoga pipeline is untouched.

## Next controlled action

The status scan is complete. Do **not** source a new property pull or underwrite the 44 unresolved/hold rows. If work continues, start only with the three `current_public_active_preliminary` rows, in rank order, by applying the standard-path eligibility screen and rechecking current status immediately before analysis. A row that fails that recheck returns to the unresolved inventory. No dossier, comp set, repair budget, MAO, contact enrichment, or outreach has been created in this scan.

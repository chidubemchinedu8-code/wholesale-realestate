# Cuyahoga Property Scan Manifest — Worklist Intake — 2026-11-15

## Correction and authoritative scan order

The prior public-search-snippet pull is **withdrawn from the scan queue**. Search cards mixed historic sales, stale records, and conflicting cycles, so they are not a sound first-stage property list.

The property list to scan is instead this 51-row, user-connected-sheet worklist:

- Spreadsheet: **Cuyahoga Lead List - Cleveland OH (RealVenture buy box)**
- Tab: **`WORKLIST - 51 callable`**
- Source range: **`A3:S54`**
- Source priority: `#` / `scan_order`, lowest number first
- Local machine-readable manifest: [`cuyahoga_scan_manifest_from_worklist_2026-11-15.csv`](cuyahoga_scan_manifest_from_worklist_2026-11-15.csv)

This change establishes the list before underwriting or external discovery. The manifest intentionally stores property facts and scan gates only—it does not copy agent phone numbers or emails, and **no outreach occurs**.

## Important date and status rule

The worksheet itself identifies the worklist as captured on **2026-12-04**, which is later than the current session date of 2026-11-15. It cannot prove a current live listing today. Its `Active` entries are therefore stored only as **`active-stated in source worklist`**. Every row starts with a current-status/identity verification gate before any comp, rent, repair, MAO, or agent-contact-provenance work.

## Manifest composition

| Disposition | Count | Handling |
|---|---:|---|
| `pending_scan` | 37 | Verify current status and property facts, then progress through eligibility and separate retail/rental analysis. |
| `fair_condition_discount_candidate` | 3 | Verify status and prove an all-in-basis discount with condition-matched sales before calling it discounted. |
| Safety, access, legal-use, or identity hold | 7 | Cure the named material issue before ordinary screening. |
| `existing_canonical_hold` | 3 | Do not duplicate the immutable 254-record index; review the previous record/package first. |
| `excluded_mixed_use` | 1 | Storefront/mixed-use path is outside the current residential-only scope. |

The 51-row source list includes 35 rows with a stated square footage and 16 without stated square footage. Missing area remains missing; it will not be inferred for an ARV or repair calculation.

## First status-and-eligibility gates

The scan sequence applies to each list entry in `scan_order`:

1. **Status and identity:** Directly reconcile address, source listing cycle, ask, public status, property type, and above-grade area. A stale, sold, pending, cancelled, duplicate, or address-conflicted entry stops there.
2. **Scope:** Exclude auction, REO/bank-owned, commercial/mixed use, condo, land, mobile-home-on-leased-land, package-only, or another non-standard path unless scope expressly expands.
3. **Material fact cure:** Confirm legal use/unit count, permits/POS/code, systems, occupancy, tenant rights, title, safety conditions, and access. No basement, attic, garage, additional unit, public rent claim, or claimed improvement is credited without support.
4. **Separate exit analysis:** Only after the gates pass, use recent condition-matched sold sales for the retail-resale screen and separately develop the rent/NOI/stabilized-value view.
5. **Fair-condition discount lane:** A fair-condition property is not a discount because it is marketed as updated, well-maintained, or priced-to-sell. It needs a conservative all-in basis and a buffer versus condition-matched evidence.
6. **Public agent-contact provenance:** Only for a newly analyzed eligible listing, separately record the professional listing-contact source and email if publicly available—without contacting anyone.

## Immediate exclusions and existing-record controls

- **3654 E 53rd St** is marked `excluded_mixed_use` because the source describes a storefront with units.
- **3237 W 30th St, 4403 Fenwick Ave, and 3408 Paris Ave** are marked `existing_canonical_hold`; they are already present in the immutable canonical index and are not re-added.
- **3810 E 54th St** (public fire-damage narrative), **9521 Prince Ave** (public mold disclosure), **12727 Benwood Ave** (no showing before accepted offer), **4101 Germaine Ave** (bedroom/area conflict), **3749 E 69th St** (address conflict), **11709 Lenacrave Ave** (property-identity/location conflict), and **12503 Marston Ave** (legal-use fact cure) have a specific hold before ordinary underwriting.

## No valuation or communication yet

This is a property list and scan plan—not a claim that the 51 entries are currently live. No ARV, MAO, rent, offer, repair bid, public-email enrichment, or outreach has been generated from this manifest.

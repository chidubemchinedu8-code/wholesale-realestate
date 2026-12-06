# Cuyahoga On-Market Refresh — Property Pull 01 — 2026-11-15

## Purpose and boundary

This is a **property-discovery pull only** for the next Cuyahoga on-market refresh. It is deliberately separate from the immutable 254-record Cuyahoga capture index and does not alter `underwriting/cleveland_cuyahoga_underwriting_pipeline.csv`.

The pull contains 16 residential SFH/duplex/quadruplex candidates surfaced through public listing-search pages. It is **not** an active-listing certification, valuation, condition assessment, rental analysis, repair bid, ARV, MAO, contact list, offer, or recommendation to pursue. No outreach occurred and no agent contact information was researched in this property-first stage.

Public listing status, availability, timing, price, DOM, facts, unit count, occupancy, rents, repairs, legal use, code status, and marketing language are discovery inputs only. Several sources returned timestamps that are stale or inconsistent with the session date; every candidate therefore begins in `status verification required` until a current broker/MLS or other direct source confirms the listing cycle.

## Search surfaces used

The public searches were run across the following listing-search surfaces and exact-address result pages:

- [Zillow Cleveland cash-only search](https://www.zillow.com/cleveland-oh/cash-only-sale_att/) and [Cleveland investment search](https://www.zillow.com/cleveland-oh/excellent-investment_att/)
- [Redfin Cuyahoga fixer-upper search](https://www.redfin.com/county/2177/OH/Cuyahoga-County/fixer-upper), [44109 fixer-upper search](https://www.redfin.com/zipcode/44109/fixer-upper), and neighborhood-level fixer searches
- [Movoto Cleveland multi-family search](https://www.movoto.com/cleveland-oh/multi-family/)
- Public MLS-syndication mirrors surfaced through the address searches, including the source URLs recorded per row in the CSV

Search-result pages are useful discovery leads, but they can mix historic cycles with current cards and do not replace a current MLS/broker verification.

## Pulled candidate queue — no underwriting yet

| Pull ID | Address | Public intake cue | Initial lane | Mandatory first gate |
|---|---|---|---|---|
| `CMR01-001` | 19303 Arrowhead Ave, Cleveland 44119 | Cash-only search card | Hold | Reconcile public active-stated card with prior-sale record and confirm current listing cycle. |
| `CMR01-002` | 1482 E 84th St, Cleveland 44105 | Four-unit investor/full-rehab narrative | Heavy-rehab candidate | Confirm legal unit count, permits, occupancy, scope, and status; a public record classification conflicts with the four-unit marketing. |
| `CMR01-003` | 1312 E 82nd St, Cleveland 44103 | Investor/rehabber; roof/windows/updating narrative | Heavy-rehab candidate | Reconcile current status, bed/area presentation, roof/windows, scope, and legal use. |
| `CMR01-004` | 1349 E 90th St, Cleveland 44106 | As-is/full-renovation narrative | Heavy-rehab candidate | Confirm status, legal bedrooms, systems, code/POS, and scope. |
| `CMR01-005` | 5827 Portage Ave, Cleveland 44127 | Handyman-special/as-is narrative | Heavy-rehab candidate | Confirm current cycle, condition, systems, title, code/POS, and scope. |
| `CMR01-006` | 1594 Victoria Ave, Lakewood 44107 | Cash/hard-money and foundation-repair narrative | Heavy-rehab candidate | Verify foundation evidence, legal units, POS/code, insurance, scope, and status. |
| `CMR01-007` | 17712 Puritas Ave, Cleveland 44135 | As-is, minor updates/repairs narrative | Fair-condition discount candidate | Confirm current status and bed-count conflict, then run a condition-matched all-in-basis discount test. |
| `CMR01-008` | 4115 E 138th St, Cleveland 44105 | Public price-reduction/tenant narrative | Fair-condition discount candidate | Confirm price history, lease/tenant facts, condition, and comparable-sale buffer. |
| `CMR01-009` | 12903 Oakfield Ave, Cleveland 44105 | Public price reduction and minor-repair narrative | Fair-condition discount candidate | Confirm price history, systems, condition, and conservative all-in-basis buffer. |
| `CMR01-010` | 3349 W 63rd St, Cleveland 44102 | As-is/repairs-and-updates narrative | Rehab candidate | Confirm status, scope, systems, code/POS, and title. |
| `CMR01-011` | 4368 W 28th St, Cleveland 44109 | As-is/needs-rehab narrative | Rehab candidate | Confirm status, scope, systems, code/POS, title, and matched sold sales. |
| `CMR01-012` | 4101 Germaine Ave, Cleveland 44109 | Estate/as-is with additional-bedroom marketing conflict | Hold | Verify legal bedrooms/area, estate authority, code/POS, title, and condition before analysis. |
| `CMR01-013` | 10117 South Blvd, Cleveland 44108 | Handyman-special cue | Rehab candidate | Confirm listing cycle, condition, systems, code/POS, title, and scope. |
| `CMR01-014` | 1738 Cliffview Rd, Cleveland 44112 | Framed/drywall-unfinished duplex narrative | Rehab candidate | Confirm municipality, legal duplex/permits, construction scope, and status. |
| `CMR01-015` | 1682 Cliffview Rd, Cleveland 44112 | Occupied/vacating-unit and minor-repair narrative | Fair-condition discount candidate | Confirm municipality, status, leases/rights, utility allocation, legal units, and all-in-basis discount. |
| `CMR01-016` | 3216 W 95th St, Cleveland 44102 | As-is/TLC/value-add narrative | Rehab candidate | Confirm status, scope, systems, code/POS, title, and matched sold sales. |

The row-level, machine-readable public inputs, exact source URL, and specific gate are in [`cuyahoga_on_market_refresh_pull_01_2026-11-15.csv`](cuyahoga_on_market_refresh_pull_01_2026-11-15.csv).

## Reconciliation and exclusions at pull stage

### Not duplicated from the closed canonical index

The following surfaced in public searches but already exist in the immutable 254-record canonical index. They were not re-added to this refresh queue and their prior package/pipeline history remains authoritative:

| Address | Canonical ID | Pull handling |
|---|---|---|
| 3185 W 58th St, Cleveland 44102 | `CLE-44102-001` | Not duplicated; current public short-sale/as-is path would require its own status/terms recheck. |
| 14720 Coit Rd, Cleveland 44110 | `CLE-44110-015` | Not duplicated; public cash/hard-money marketing is not a current status confirmation. |
| 3408 Paris Ave, Cleveland 44109 | `CLE-44109-001` | Not duplicated. |
| 4403 Fenwick Ave, Cleveland 44113 | `CLE-44113-021` | Not duplicated. |
| 7611 Marble Ave, Cleveland 44105 | `CLE-44105-006` | Not duplicated; public open-violation wording requires municipal cure before ordinary underwriting. |

### Excluded or held out of the ordinary wholesale lane

- **944 Rondel Rd, Cleveland 44110** — public [syndication page](https://www.stoufferrealty.com/real-estate/5249811/944-rondel-cleveland-oh-44110/) says no assignable-contract offers. It is not placed in the ordinary wholesale-assignment intake lane.
- **3468 E 130th St, Cleveland 44120** — public results describe a package-only sale with another address and historic-cycle information; it is not a standalone ordinary-path candidate.
- **1191 E 79th St and 1054 E 71st St, Cleveland 44103** — public search cards described storefront/commercial components, outside the residential-only lane.
- Auction/REO/foreclosure cards and listings with non-refundable bidding/premium paths were excluded rather than mixed into ordinary acquisition screening.

## Sequence after this pull

1. **Current-status and property-identity cure:** reconcile each candidate to one current public MLS/broker source; record current terms and status as verified or retain hold.
2. **Eligibility and fact cure:** confirm fee-simple/property type, legal units, area, use, code/POS, occupancy, title, safety, and any estate/permit issues.
3. **Separate exit analysis:** only eligible candidates with adequate evidence receive condition-matched retail sold comps and a distinct rental/BRRRR view.
4. **Fair-condition discount test:** for fair-condition candidates, document the current ask, all-in basis, three to five condition-matched sales, and remaining conservative buffer. No list-price, ZIP-median, AVM, or renovated-comp shortcut is a discount proof.
5. **Agent-contact provenance:** only once an eligible candidate reaches the analysis stage, independently record a publicly available professional listing-agent email and source without contacting anyone.

No ARV, repair budget, MAO, public-agent email, or outreach was generated in this property-pull stage.

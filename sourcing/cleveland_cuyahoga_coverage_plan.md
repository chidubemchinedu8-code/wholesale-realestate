# Cleveland on-market sourcing coverage plan

**Plan date:** 2026-11-15
**Phase:** Property capture only. No ARV, rehab budget, MAO, offer, contact, draft, buyer marketing, or underwriting until the capture-and-deduplication pass is complete.

**Status update — 2026-11-15:** All **45 valid ZIP codes** in this plan have received an initial public-web screen. This remains a discovery-level coverage statement, not a direct MLS/broker verification, candidate-capture, underwriting, or buy recommendation. The final pass covered 44112, 44117, 44119, 44123, 44124, 44137, and 44146; see `cleveland_cuyahoga_final_7_zip_preflight_2026-11-15.md` for its public-result and conflict log.

**ZIP correction:** `44150` was removed from the Westlake cluster. It is not included in the current Cuyahoga ZIP listing checked during the final pass, and public Westlake listing results resolve to 44145. This is a plan-data correction—not a completed property screen.

## Execution boundary and order

The current run covers **Cuyahoga County, Ohio**, with Cleveland city ZIP/neighborhood clusters first, then the surrounding Cuyahoga municipalities. This preserves the user's ZIP-by-ZIP/neighborhood-by-neighborhood instruction without silently treating a city name as a single ZIP.

Adjacent counties are listed as a **separate later expansion queue**, not part of the Cuyahoga completion claim. I will not represent market coverage as complete until each zone has had its public listings status-checked and the county-wide duplicate pass has finished.

### 1. Cleveland city — first sequence

| Run order | ZIP / cluster | Neighborhood focus |
|---:|---|---|
| 1 | 44102 | Detroit-Shoreway, Edgewater, Cudell, West Boulevard edge — public capture recorded; status preflight pending |
| 2 | 44103 | Hough, St. Clair-Superior, Asiatown/Goodrich-Kirtland Park — public capture recorded; status preflight pending |
| 3 | 44104 | Central, Kinsman, Fairfax edge — public capture recorded; status preflight and county-wide dedupe pending |
| 4 | 44105 | Slavic Village, North Broadway, South Broadway, Union-Miles edge — public capture recorded; status preflight pending |
| 5 | 44106 | University Circle, Fairfax, Little Italy edge — public capture recorded; status preflight pending |
| 6 | 44108 | Glenville, St. Clair-Superior edge — public capture recorded; temporal/direct-status preflight pending |
| 7 | 44109 | Old Brooklyn, South Broadway, Brooklyn Centre edge — public capture recorded; temporal/direct-status, legal-use, rent, and fact preflight pending |
| 8 | 44110 | Collinwood, Nottingham, St. Clair-Superior edge — public capture recorded; temporal/direct-status, legal-use, price, rent, occupancy, FSBO, and fact preflight pending |
| 9 | 44111 | West Boulevard, Jefferson, Kamm's Corners / West Park edge — public scan recorded; same-day MLS/broker status checks and conflict resolution pending |
| 10 | 44113 | Ohio City, Tremont, Duck Island, Flats edge — public capture recorded; temporal/direct-status, legal-use, parcel, price, rent, occupancy, FSBO, and fact preflight pending |
| 11 | 44114 / 44115 | Downtown, Flats, Campus District — public capture recorded; temporal/direct-status, ZIP, fee-simple/HOA, pending, auction, price, and factual preflight pending; condos, land, and commercial excluded |
| 12 | 44120 | Buckeye-Shaker, Mt. Pleasant, Lee-Harvard edge — public capture recorded; temporal/direct-status, price, legal-use, rent, occupancy, stale-cycle, foreclosure/auction, and factual preflight pending; condos, land, commercial/mixed-use, REO, packages, and apparent 5-plus-unit assets excluded |
| 13 | 44125 | North Broadway / city edge; normalize separately from Garfield Heights records |
| 14 | 44127 | Tremont, Clark-Fulton, Industrial Valley edge |
| 15 | 44128 | Lee-Seville, Mt. Pleasant, Harvard/Union-Miles edge; normalize separately from Warrensville Heights/North Randall records |
| 16 | 44135 | West Park, Puritas-Longmead, airport edge |
| 17 | 44144 | Brooklyn Centre and Old Brooklyn edge |

### 2. Cuyahoga County inner-ring sequence

| Run order | ZIP / cluster | Municipality / neighborhood focus |
|---:|---|---|
| 18 | 44107 | Lakewood |
| 19 | 44112 | East Cleveland; Cleveland Heights edge |
| 20 | 44117 / 44119 / 44123 | Euclid |
| 21 | 44118 / 44121 / 44124 | Cleveland Heights, University Heights, South Euclid, Lyndhurst, Mayfield Heights (dedupe by municipality and address) |
| 22 | 44120 / 44122 | Shaker Heights and Warrensville Heights |
| 23 | 44125 | Garfield Heights |
| 24 | 44128 | North Randall and Warrensville Heights |
| 25 | 44137 | Maple Heights |
| 26 | 44146 | Bedford, Bedford Heights, Oakwood, Walton Hills |

### 3. Cuyahoga County south/west sequence

| Run order | ZIP / cluster | Municipality / neighborhood focus |
|---:|---|---|
| 27 | 44129 / 44130 / 44134 | Parma and Parma Heights |
| 28 | 44131 | Seven Hills and Independence |
| 29 | 44136 / 44149 | Strongsville |
| 30 | 44138 | Olmsted Falls and Olmsted Township |
| 31 | 44140 / 44145 | Bay Village and Westlake |
| 32 | 44141 / 44147 | Brecksville and Broadview Heights |
| 33 | 44142 | Brook Park |
| 34 | 44017 | Berea |
| 35 | 44070 | North Olmsted |
| 36 | 44116 / 44126 | Rocky River and Fairview Park |

### 4. Adjacent county expansion queue — not yet started

| County | Principal markets to queue after Cuyahoga is deduplicated |
|---|---|
| Lorain | Lorain, Elyria, Avon, Avon Lake, North Ridgeville, Sheffield / Sheffield Lake, Oberlin |
| Lake | Euclid-border communities already captured above, then Wickliffe, Willowick, Eastlake, Willoughby, Willoughby Hills, Mentor, Painesville |
| Medina | Brunswick, Medina, Wadsworth, Lodi, Seville, Valley City / Hinckley |
| Summit | Akron, Cuyahoga Falls, Barberton, Stow, Tallmadge, Twinsburg, Hudson |
| Geauga | Chardon, Chesterland, Bainbridge / Auburn, Middlefield |

## Required keyword and source protocol for every zone

Each ZIP/neighborhood run uses the complete keyword set below, with address-level direct-page status checks for any candidate. These phrases are searched as appropriate exact phrases and OR families; combinations are varied across the public portals rather than assuming one portal has complete inventory.

1. **Physical condition:** `as-is`, `as is`, `TLC`, `needs work`, `fixer`, `fixer upper`, `handyman`, `handyman special`, `sweat equity`, `contractor`, `bring your tools`, `rehab`, `rehabilitation`, `renovation`, `remodel`, `updates needed`, `deferred maintenance`, `great bones`, `full gut`, `gutted`, `fire damage`, `water damage`, `flood`, `roof damage`, `foundation`, `structural`, `mold`, `code violation`, `condemned`.
2. **Financing / access:** `cash only`, `cash`, `conventional only`, `no FHA`, `no VA`, `hard money`, `proof of funds`, `investor only`, `seller will make no repairs`, `no repairs`, `where is`, `no seller financing`.
3. **Investment / tenancy:** `investor special`, `investment opportunity`, `value add`, `value-add`, `rental`, `income property`, `tenant occupied`, `vacant`, `lease`, `month to month`, `immediate occupancy`, `house hack`.
4. **Seller situation / motivation:** `estate`, `estate sale`, `probate`, `inherited`, `motivated seller`, `motivated`, `must sell`, `priced to sell`, `price reduction`, `price cut`, `all offers`, `bring offers`, `below market`, `liquidation`, `owner retiring`, `tired landlord`, `absentee owner`.
5. **Time / disposition screens:** `days on market`, `back on market`, `expired`, `cancelled`, `FSBO`, `for sale by owner`.

Public sources per ZIP: Zillow, Redfin, Realtor.com-indexed results, Homes.com, Movoto, Trulia, RE/MAX, Howard Hanna, Coldwell Banker, Berkshire Hathaway HomeServices, Keller Williams, eXp, public MLS Now/broker feeds, and niche public listing pages where indexed. Craigslist/Facebook/auction results may be reviewed only as discovery signals; public auctions, tax deeds, REO/bank-owned, vacant land, commercial, condos, leased-land mobile homes, and non-residential assets are excluded from the candidate pool.

## Capture and deduplication protocol

1. **Raw capture while searching:** address, municipality/ZIP, list status, asking price, type, beds/baths/sq ft where shown, exact distress evidence, platform/URL, public listing agent/broker contact, source date, and status confidence.
2. **Address normalization:** standardize street directional/suffixes, unit numbers, municipality, ZIP+4, MLS number, and property type.
3. **Cross-portal dedupe after capture:** merge the same address/listing/MLS across portals; retain all URLs as source evidence but one canonical property record. Do not merge adjacent properties, similarly numbered addresses, or different MLS cycles without a matching address/parcel/listing identity.
4. **Status resolution:** direct current broker/MLS page supersedes stale snippets; label pending, contingent, sold, off-market, status-conflict, or not-yet-verified rather than calling it active.
5. **County-wide duplicate pass:** run after all Cuyahoga zones are captured, then before any underwriting batch begins.

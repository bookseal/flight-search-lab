# Flight Search Lab

Public, versioned reports for comparing flight-search methods and date/route strategies. The GitHub Pages home page opens the latest report by default; its top-bar dropdown switches among preserved versions.

## Versioning

Each report is preserved under `versions/YYYYMMDD_HHMM_topic/index.html`. Do not overwrite an earlier version. Add a new folder and update the root `index.html` dropdown when a new report is ready.

## Reports

- `20261216_1010_shenzhen-hongkong-fli-v30`: Resets the trip around Shenzhen rather than Hanoi. Compares 10/12/15-night nonstop ICN–HKG and ICN–SZX round trips for two adults; recommends Hong Kong entry on Fli's current fare snapshots, ranks three Hong Kong round-trip candidates across HK Express and Air Premia, separates Fli/Google Flights estimates from official-site evidence, embeds carrier screenshots, and preserves the Fli JSON search responses. No ticket was purchased.

- `20261215_1648_hkexpress-two-order-total-v26`: Compares ICN→HAN→HKG→ICN and ICN→HKG→HAN→ICN in HK Express-style dark ticket cards. Shows each 2-adult one-way fare beside the 3-leg total, adds a 30-night alternative, and preserves the 103 daily Fli fare rows.
- `20261215_1510_icn-hkg-han-fli-date-sweep-v25`: Keeps the v21 dark navy/mint/gold theme and top archive dropdown; also aligns the low-price recommendation sentence with the ranked table (1/21, 1/25, 2/18).
- `20261215_1508_icn-hkg-han-fli-date-sweep-v24`: Applies v21's dark navy/mint/gold color theme and wider card/table layout while keeping the report data and the archive dropdown at the top. Preserves the corrected low-price summary, 74-date Fli sweep, per-leg JSON, 28-night alternative, and official-site recheck guide.
- `20261215_1239_icn-hkg-han-fli-date-sweep-v23`: Corrects the low-price summary to match the ranked table (24 Hanoi nights; 1/21, 1/25, 2/18; ₩1,022,300 detailed Fli sum). Preserves the full 74-date UO direct-fare sweep, per-leg JSON, 28-night alternative, and step-by-step HK Express official-site recheck guide. v22 is preserved unchanged.
- `20261215_1227_icn-hkg-han-fli-date-sweep-v22`: Fli CLI 2-adult UO direct-fare sweep for 2027 ICN–HKG, HKG–HAN, HAN–HKG and HKG–ICN dates. Ranks same-day 2-leg connections, shows 4-leg trip sums as estimates (not official through-ticket prices), preserves all 74 date rows and search JSON, and gives a step-by-step HK Express official-site recheck guide.
- `20261213_2143_four-routes-cabin-only-v16`: January-only, cabin-baggage comparison. Hanoi 7 nights uses VietJet Eco at ₩341,452.10; the Hanoi–Shenzhen option uses a lower VietJet Eco outbound and still returns nonstop to Incheon. Separate-ticket risks and HK Express personal-item restrictions are labeled. v15 is preserved.

- `20261213_2105_four-routes-jan-official-v15`: Dark-mode, responsive ticket-row comparison for four January 2027 routes, with airline logos, prominent dates/weekdays, carrier-direct booking links, and official-screen evidence. Shenzhen 7-night option returns nonstop from Shenzhen to Incheon; Hanoi–Shenzhen is three separately booked tickets with an overnight wait in Hanoi. No Agoda/OTA fare is used in the totals. Passenger details and payment were not entered.
- `20261213_2007_four-routes-verified-v14`: Preserved version before the January-only, carrier-direct revision. Single-column comparison of four routes with seller/airline booking-screen totals and embedded screenshots. Shenzhen and Hong Kong direct trips are both 7 nights; Hanoi–Shenzhen uses three separately booked tickets with per-leg seller prices.
- `20261213_1928_four-routes-ticket-view`: Preserved v13 ticket-style comparison; its Shenzhen/Hong Kong trips were 3 nights and its prices were search quotes, not seller checkout totals.
- `20261213_1900_icn-han-szx-three-options`: Compares Hanoi nonstop round-trip, current v3 Shenzhen return stop, and a separate nonstop ICN–SZX round trip. Fli results shortlist candidates; Google Flights verifies current seller totals. Expandable Fli JSON logs are included.
- `20261213_1731_icn-szx-han-db-history`: Adds a column-based database view of the full Fli search logs, historical fare reconciliation, and a cautious assessment of a separate Hanoi–Shenzhen round trip; preserves the single-column high-contrast v10 layout.
- `20261213_1709_icn-szx-han-readable`: Readability update to v9 with explicit high-contrast colors, larger type, and a single-column layout across summary, itinerary cards, and logs. Preserves the full Fli-only report and minimum 3-night Shenzhen filter.
- `20261213_1626_icn-szx-han-3night-min`: Fli-only ICN–SZX–HAN–ICN search with a minimum 3-night Shenzhen stop and 30 Hanoi nights. Includes the three tied lowest derived itineraries and the full search logs in collapsible sections; summed one-way fares are not a confirmed through-ticket price.
- `20261209_1905_icn-han-hk-db-sweep`: 46 Google Flights one-way route/date searches and 190 derived Hong Kong–Hanoi itinerary combinations. The report distinguishes observed leg quotes, calculated sums, and the separately confirmed multi-city summary.

- `20261208_1729_icn-han-hongkong-flexible`: Flexible 2027 ICN–HAN trip with Hong Kong on the outbound or return; records the explored combinations and explicitly marks the search as incomplete.

- `20261208_1640_icn-han-japan-seasia-stopovers`: Japan and Southeast Asia 7-night stopover comparison; separates search-card fares from confirmed booking-summary totals.

- `20261208_1542_icn-han-stopover-price-comparison`: live Google Flights recheck comparing the lowest direct ICN–HAN fare with Hong Kong 7-night and Shenzhen 7-night stopovers; preserves Google Flights summary screenshots and booking links.
- `20261207_1231_fli-google-flex-multistop`: fli vs Google Flights for an actual ICN–HAN connecting itinerary, flexible dates, stop-count semantics, and Anywhere/Anytime limits. fli uses Google Flights data, so this is not an independent fare-source comparison.
- `20261206_1724_icn-han-flexible-fares`: historical v1, comparing fli, Google Flights, and Skyscanner for ICN–HAN flexible one-month travel dates. Preserved unchanged.

Prices are time-sensitive search snapshots, not booking guarantees. No purchase is made from this site.

- `20261215_1715_hkexpress-booking-layout-v27`: Recasts the two route options as dark HK Express-style flight-selection rows; each ticket shows one adult's one-way fare, while the itinerary summary keeps the 2-adult total.

- `20261215_1729_hkexpress-official-flight-picker-v28`: Rebuilds the two route options around the live HK Express booking pattern: booking-summary band, progress-like comparison stage, per-leg date/fare carousel, and horizontal flight results with minimum one-adult fare. Keeps dark mode and the 2-adult trip total separately.

- `20261215_1820_hkexpress-one-and-two-fares-v29`: Uses HK Express official one-adult fare-only prices for six UO flights, preserves each prior v29 two-adult amount in parentheses, and marks 7C2201/VN414 as existing Fli references. Includes a six-query JSON evidence record and an explicit tax/fee exclusion note.

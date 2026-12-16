# Vehicle database sweep, 16 Dec 2026

Scheduled sweep. Window: 9 Dec 2026 (the `vehicles` date in `checks/last-checked.json` and the newest report, `Vehicle-Sweep-2026-12-09.md`; both say 9 Dec) to 16 Dec 2026, plus that report's open items. Starting point: car list v1.35.0, 146 rows.

**How it was done.** About 15 web searches and page reads, covering the open items first, then AU PHEV and REEV launch, pricing and update news in the window. Several outlets refused page reads (HTTP 403), so more of this run rests on search summaries than usual. "Single" means one outlet only; "snippet" means a search result summary, page not read. BOC = before on-road costs, d/a = drive-away.

## What changed

Nothing in `phev-specs-au.json`. No new figure in the window met the rules (a source for every number, a second source unless it is the maker, AU launch before an entry). This report is the only file changed.

## 1. Ready to add

None. No new PHEV or REEV went on sale in Australia in the window, as far as these searches show. The two cars priced in the window (below) are both pre-launch.

## 2. On sale or priced, but held

| Model | Why held | What was found |
|---|---|---|
| **XPeng G9L REEV** (Pro, Ultra; AWD; six or seven seats) | Priced 15 Dec, but pre-launch: "showrooms early next year", no on-sale date [1]. Waits for AU launch | Pro $74,900 and Ultra $87,900 BOC, same as the EV [1][2][3]. REEV per Drive [1]: 63 kWh LFP, 280 km EV and 1,150 km combined WLTP, 370 kW / 695 Nm, 6.6 kW AC, dual-motor AWD. Not published: engine cc and cylinders, tank, kerb mass, battery warranty; 2,000 kg towing not said to apply to the REEV. The 2 Dec report's preliminary 287 km / 1,200 km differ: use the AU figures at launch |
| **BMW X5 50e** (new generation, G65) | Pre-launch: dealers from end of Q1 2027 or mid-2027, sources differ [4][5]. Price unconfirmed: $156,900 BOC appears only in an aggregator dated 14 Dec [4]; CarExpert says the 50e will be priced closer to arrival (snippet) [5] | 360 kW / 700 Nm (3.0 six + 145 kW motor) [5]. The existing `BMW X5 xDrive50e` 2026 row is the outgoing car and stays as is |
| **Chery Stockman** (diesel PHEV dual-cab) | Still pre-launch: deliveries from 1 Feb 2027 [6]. Developer's ruling on the 10 Nov "add once priced" note still open | Unchanged: Urban $52,990, Ultimate $57,990 BOC [6] |
| **GWM Cannon Hi4-T**, 2027 row with AC blank | AC rating still has no source for the Hi4-T itself. 6.6 kW in results is the Cannon Alpha's [7] | No change |
| **GWM Haval H7 PHEV** engine cc and DC rate | Unchanged | No change; the note's "to 30 Nov" offer date still waits for the next change to the row |
| **BYD M9 Dynamic** | AC rating and EV range still unpublished by BYD. CarExpert's Dynamic page says 6.6 kW AC while other outlets give 7 kW for the M9 (Premium) [8]: unsettled | Unchanged: $61,990 BOC, 20.39 kWh, arriving later |
| **Mercedes GLE 450e, AMG, Bentley, Ferrari, McLaren** | Unchanged from the 10 Nov report | Not re-researched this run |
| **Audi A6 allroad e-hybrid** | Not here until H1 2027 | $127,900 BOC, up to 87 km EV range (snippet) [9] |

## 3. Rows already in the file

- **XPeng L03 Power-X:** still no report of first AU deliveries found; the newest press read still says November or December, pending ADR compliance (snippets) [10]. Row stays as is.
- No corrections found this run.

## 4. Coming

- **XPeng G9L REEV:** see section 2.
- **BMW X5 50e (new generation):** see section 2.
- **Haval Jolion Max PHEV:** January 2027 launch; PHEV still unpriced, GWM says full pricing "in the coming weeks"; 19 kWh, about 100 km EV range [11].
- **Omoda 7 SHS:** H1 2027, unpriced [12].
- **Chery Stockman:** see section 2.
- Everything else on the 10 Nov list: nothing new found in this window.

## 5. Completeness check

No per-model PHEV list for November 2026 VFACTS was found; one outlet's summary has the Shark 6 at 2,329 (about one in five PHEVs) (snippet) [13], already in the file. Drive's H1 2026 FCAI table is still the newest per-model list. Nothing new to compare.

## Sources (read 16 Dec 2026 unless dated)

1. https://www.drive.com.au/news/xpeng-g9l-priced-for-australia-as-electric-or-range-extender-palisade-rival/ (15 Dec 2026)
2. https://evcentral.com.au/xpeng-g9l-priced-for-australia-starts-at-74900-for-both-553km-ev-and-1154km-range-extender/ (snippet; page refused, HTTP 403)
3. https://zecar.com/reviews/xpeng-g9l-price-specs-australia and https://gaycarboys.com/xpeng-g9l-price-specs-australia/ (snippets)
4. https://www.evshift.com/552987/2027-bmw-x5-50e-plug-in-hybrid-lands-at-156900-matching-the-mercedes-gle-450-e/ (14 Dec 2026, snippet, single)
5. https://www.carexpert.com.au/car-news/2027-bmw-x5-price-and-specs and https://www.chasingcars.com.au/news/new-car-prices/bmw-x5-2027-pricing-confirmed-for-australia-with-only-minimal-rise-from-outgoing-generation/ (snippets)
6. https://www.carexpert.com.au/car-news/2027-chery-stockman-pricing-diesel-phev-ute-undercuts-byd-shark-6 and https://www.mynrma.com.au/open-road/news/2026/chery-stockman-ute-confirmed (snippets)
7. https://gwmanz.com/au/models/ute/cannon-alpha-phev (snippet; Cannon Alpha, not Hi4-T)
8. https://www.carexpert.com.au/byd/m9/2026-dynamic-1-5l-mpv-fwd-electric-jsm8s8as20260918 and https://www.carsales.com.au/editorial/details/byd-m9-pricing-confirmed-for-australia-153045/ (snippets)
9. https://evcentral.com.au/2027-audi-a6-allroad-suv-goes-plug-in-hybrid-new-phevs-australian-price-undercuts-diesel-by-10000/ (snippet)
10. https://www.cars24.com.au/car-news/2027-xpeng-l03-price-specs/ and https://www.xpeng.com/au/insight/xpeng-l03-goes-global-q4-overseas-deliveries (snippets)
11. https://www.whichcar.com.au/news/gwm-haval-jolion-max-launch-january-2027-australia-price-specs and https://carsauce.com/news/2027-gwm-haval-jolion-max-ev-phev-australia-price (snippets)
12. https://www.carsguide.com.au/car-news/launch-of-2027-omoda-7-plug-in-hybrid-family-suv-delayed-in-australia-with-budget-battle (snippet)
13. https://www.evshift.com/549155/tesla-model-y-tops-november-aussie-sales-electrified-vehicles-claim-record-market-share (snippet)

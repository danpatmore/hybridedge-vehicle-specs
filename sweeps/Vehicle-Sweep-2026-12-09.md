# Vehicle database sweep, 9 Dec 2026

Scheduled sweep, run by hand off its schedule. Window: 2 Dec 2026 (the `vehicles` date in `checks/last-checked.json` and the newest report, `Vehicle-Sweep-2026-12-02.md`; both say 2 Dec) to 9 Dec 2026, plus that report's open items. Starting point: car list v1.34.2, 145 rows.

**How it was done.** About 15 web searches and page reads, covering the open items first, then AU PHEV and REEV launch news in the window. GWM's AU site has no Wey page yet (404), so press was used, with each figure in at least two outlets. "Single" means one outlet only; "snippet" means a search result summary, page not read. BOC = before on-road costs, d/a = drive-away.

## What changed

`phev-specs-au.json` v1.34.2 → v1.35.0 (minor: one new car), `lastUpdated` 2026-12-09.

- **Added: GWM Wey G9 PHEV Hi4** (2027, mpv). On sale from 4 Dec 2026, $81,990 d/a [1][2][3][4][5]. 44.28 kWh (usable repeats it, estimated), 155 km EV range and 846 km total WLTP, 0.4 L/100km WLTP combined, 1.5 turbo four, 324 kW / 642 Nm, AWD. Every field without two sources is null (see below).

## 1. Ready to add

- **GWM Wey G9 PHEV Hi4:** added (above). The hybrid G9 ($75,990 d/a) is not a plug-in and gets no row.
  - **Blank in a build-242 optional field, so hidden on phones until `showCarsWithBlanks` is on:** `batteryChemistry` (NMC in CarExpert only [2]), `batteryWarrantyYears` / `batteryWarrantyKm` (not published at launch [3][4]; a 7-year vehicle warranty is reported, and one page says 8 years for the battery: neither settled), `acChargerKW`, `acChargerPhases`, `acPlugType`, `estimatedHomeChargeHours` (GWM published no charging rates [4]), `engineCC` (1.5 L only).
  - Other blanks: DC rate and plug, tank, kerb mass, electric consumption, towing (CarsGuide says the PHEV isn't rated to tow [3]; The Beep lists none [5]; left null rather than 0).
  - Conflicts settled by count: power 324 kW ([1][2][3]; 325 kW in [4][5]); torque 642 Nm ([1][3][5]; 624 Nm in [2]).

## 2. On sale or priced, but held

| Model | Why held | What was found |
|---|---|---|
| **Chery Stockman** (diesel PHEV dual-cab) | Still pre-launch: deliveries from 1 Feb 2027 [6]. Developer's ruling on the 10 Nov "add once priced" note still open | Nothing new in the window |
| **GWM Cannon Hi4-T**, 2027 row with AC blank | AC rating still has no source for the Hi4-T itself. 6.6 kW in results is the Cannon Alpha's [7] | No change |
| **GWM Haval H7 PHEV** engine cc and DC rate | Unchanged | No change; the note's "to 30 Nov" offer date still waits for the next change to the row |
| **BYD M9 Dynamic** | AC rating and EV range still unpublished | Not re-researched beyond a search; nothing new |
| **Mercedes GLE 450e, AMG, Bentley, Ferrari, McLaren** | Unchanged from the 10 Nov report | Not re-researched this run |
| **Audi A6 allroad e-hybrid** | Not here until H1 2027 | — |

## 3. Rows already in the file

- **XPeng L03 Power-X:** still no report of first AU deliveries found [8]. Row stays as is.
- No corrections found this run.

## 4. Coming

- **Haval Jolion Max PHEV:** January 2027 launch; PHEV still unpriced, GWM says pricing "in the coming weeks"; 19 kWh, about 100 km EV range [9].
- **XPeng G9L REEV:** still no AU price found; early 2027 [10].
- **Chery Stockman:** see section 2.
- **Omoda 7 SHS** and everything else on the 10 Nov list: nothing new found in this window.

## 5. Completeness check

November 2026 VFACTS came out 3 Dec (market 100,016; PHEV up about 146% year on year, per press summaries, snippets) [11]. No per-model PHEV list was read, so no model-by-model comparison this run; Drive's H1 2026 FCAI table is still the newest per-model list.

## Sources (read 9 Dec 2026)

1. https://carsauce.com/news/2027-gwm-wey-g9-australian-price-specs (3 Dec 2026)
2. https://www.carexpert.com.au/car-news/gwm-debuts-premium-sub-brand-in-australia-with-luxurious-hybrid-people-mover
3. https://www.carsguide.com.au/car-news/gwms-premium-wey-brand-lands-in-australia-with-2026-wey-g9-hybrid-and-plug-in-hybrid
4. https://zecar.com/reviews/gwm-wey-g9-launch-australia-price-specs (4 Dec 2026)
5. https://thebeep.com.au/car-news/gwm-wey-g9-price-specs-australia/ (4 Dec 2026)
6. https://www.carexpert.com.au/car-news/chery-stockman-no-more-delays-for-diesel-phev-ute-as-final-tuning-continues (snippet)
7. https://gwmanz.com/au/models/ute/cannon-alpha-phev (snippet; Cannon Alpha, not Hi4-T)
8. https://www.xpeng.com/au/insight/xpeng-l03-goes-global-q4-overseas-deliveries (snippet)
9. https://carsauce.com/news/2027-gwm-haval-jolion-max-ev-phev-australia-price and https://www.carexpert.com.au/car-news/2027-gwm-haval-jolion-max-new-details-emerge-for-budget-friendly-ev-phev-suv (snippets)
10. https://evcentral.com.au/xpeng-g9l-suv-australian-pricing-looms-flagship-suv-targets-early-2027-showroom-arrival/ (snippet)
11. https://theevreport.com/australia-ev-sales-november-2026-vfacts and https://carsauce.com/news/vfacts-november-2026-ev-sales-toyota-rav4-byd (snippets)

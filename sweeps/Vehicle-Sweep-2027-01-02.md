# Vehicle database sweep, 2 Jan 2027

Scheduled sweep. Window: 16 Dec 2026 (the `vehicles` date in `checks/last-checked.json` and the newest report, `Vehicle-Sweep-2026-12-16.md`; both say 16 Dec) to 2 Jan 2027, plus that report's open items. Starting point: car list v1.35.0, 146 rows.

**How it was done.** About 15 web searches and page reads: the open items first, then AU PHEV and REEV launch, pricing and update news in the window. Drive refused a page read (HTTP 403). "Single" means one outlet only; "snippet" means a search result summary, page not read. BOC = before on-road costs, d/a = drive-away.

## What changed

Nothing in `phev-specs-au.json`. No car in the window was both on sale in Australia and fully sourced under the rules. This report is the only file changed.

## 1. Ready to add

None. The one PHEV priced in the window, the Haval Jolion Max, is held until it is confirmed on sale (section 2).

## 2. On sale or priced, but held

| Model | Why held | What was found |
|---|---|---|
| **GWM Haval Jolion Max PHEV** (Lux, Ultra; FWD) | Priced 18 Dec, but sources split on whether it is on sale yet. CarExpert says it "launches next year", with stock arriving at east-coast ports and dealer deliveries expected before Christmas in Qld, NSW and Vic and early January elsewhere [1]. GoAuto and EV Central say first shipments are arriving [2][3], and GWM's page shows a price and build-your-own but no on-sale date [4]. Add at the next run once dealers or GWM confirm sales | Lux $36,490 and Ultra $40,490 d/a (national) [1][2][3][4]. 1.5 turbo four (cc not published) + 140 kW motor, 240 kW / 513 Nm system; engine 110 kW / 240 Nm [2]. FWD [2][3]. LFP [1][2][3]; 18.0 kWh [1][3], though one search summary has Drive at 19 kWh and about 95 km, from an overseas drive (snippet, page refused) [5]. 101 km EV and 1,051 km total range [1][2][3][4]: CarExpert says WLTC, EV Central says WLTP, so at entry the EV-range field stays null unless GWM states WLTP (Chinese-brand rule). 0.7 L/100km (cycle as for range) [1][2][3]. 6.6 kW AC, 39 kW DC [1][2][3]. 55 L tank, 1,880 kg kerb [1][3]. 1,500 kg braked towing [2][3]. Battery warranty 8 years / unlimited km [2][3]. At entry, engine cc would be blank, so the row would be hidden on build 242+ until `showCarsWithBlanks` is on |
| **XPeng G9L REEV** | Still pre-launch: showrooms "early 2027", no on-sale date or delivery report found (snippets) [6] | Unchanged from the 16 Dec report |
| **BMW X5 50e** (new generation, G65) | Pre-launch: arrival by end of March 2027 (snippet) [7] | $156,900 BOC, 360 kW / 700 Nm, up to 102 km EV range (zecar snippet, count-only source; not usable) [7]. Existing `BMW X5 xDrive50e` row is the outgoing car and stays |
| **Chery Stockman** (diesel PHEV dual-cab) | Pre-launch: deliveries from 1 Feb 2027, with Chery citing software work as the remaining risk (snippets) [8]. Developer's ruling on the 10 Nov "add once priced" note still open | Unchanged: Urban $52,990, Ultimate $57,990 BOC |
| **GWM Cannon Hi4-T**, 2027 row with AC blank | Still no AC rating for the Hi4-T itself | Not re-researched beyond a search; no change |
| **GWM Haval H7 PHEV** engine cc and DC rate | Unchanged | No change |
| **BYD M9 Dynamic** | BYD still publishes no EV range for it; AC 6.6 kW (CarExpert) vs 7 kW (other outlets, for the Premium) still unsettled (snippets) [9] | Unchanged |
| **Mercedes GLE 450e, AMG, Bentley, Ferrari, McLaren** | Unchanged from the 10 Nov report | Not re-researched this run |
| **Audi A6 allroad e-hybrid** | Not here until H1 2027 | Not re-researched this run |

## 3. Rows already in the file

- **XPeng L03 Power-X:** still no report of first AU deliveries found; newest press still says November or December pending ADR compliance (snippets) [10]. Row stays as is.
- No corrections found this run.

## 4. Coming

- **Haval Jolion Max PHEV:** see section 2; likely ready next run.
- **XPeng G9L REEV**, **BMW X5 50e**, **Chery Stockman:** see section 2.
- **Nissan Navara Pro PHEV:** confirmed for 2027 (Nissan AU release, 8 Oct 2026; new to this list). 2.0 turbo petrol, preliminary 300 kW / 800 Nm; price, battery and EV range to be announced [11].
- **Toyota RAV4 PHEV GXL:** new entry grade confirmed, near $50,000 BOC, unpriced (snippet) [12].
- **MG U9 PHEV:** confirmed for 2027, unpriced (snippet, single) [13].
- **Omoda 7 SHS:** H1 2027, unpriced; not re-researched.
- Everything else on the 10 Nov list: nothing new found in this window.

## 5. Completeness check

December 2026 VFACTS is not out yet (usually the first week of the month). Drive's H1 2026 FCAI table is still the newest per-model list. Nothing new to compare.

## Sources (read 2 Jan 2027 unless dated)

1. https://www.carexpert.com.au/car-news/2027-gwm-haval-jolion-max-price-and-specs (18 Dec 2026)
2. https://www.goauto.com.au/new-models/gwm/haval/jolion-max/2026-12-18/101403.html (18 Dec 2026)
3. https://evcentral.com.au/gwm-haval-jolion-max-priced-from-36490-cut-price-electric-and-plug-in-hybrid-suvs-take-aim-at-byd-geely-and-toyota/ (21 Dec 2026)
4. https://www.gwmanz.com/au/models/suv/haval-jolion-max/ (maker)
5. https://www.drive.com.au/reviews/2027-gwm-haval-jolion-max-review-international-first-drive/ and https://www.drive.com.au/news/gwm-undercuts-byd-geely-hybrids-and-evs-with-new-haval-jolion-max/ (snippets; page refused, HTTP 403)
6. https://www.carsales.com.au/editorial/details/xpeng-g9l-australian-arrival-set-for-early-2027-153353/ (snippet)
7. https://zecar.com/reviews/2027-bmw-x5-phev-priced-for-australia-with-102km-electric-range-and-360kw (snippet)
8. https://www.carexpert.com.au/car-news/chery-stockman-no-more-delays-for-diesel-phev-ute-as-final-tuning-continues (snippet)
9. https://www.carexpert.com.au/byd/m9/2026-dynamic-1-5l-mpv-fwd-electric-jsm8s8as20260918 and https://zecar.com/reviews/byd-m9-people-mover-confirmed-australia (snippets)
10. https://cnevpost.com/2026/10/12/xpeng-mona-l03-launch-australia-new-zealand/ and https://www.xpeng.com/au/insight/xpeng-l03-goes-global-q4-overseas-deliveries (snippets)
11. https://australia.nissannews.com/en-AU/releases/all-new-nissan-navara-pro-plug-in-hybrid-confirmed-for-australia (maker; 8 Oct 2026)
12. https://www.drive.com.au/news/2027-toyota-rav4-phev-to-get-cheaper-with-new-entry-grade-in-australia/ (snippet)
13. https://www.whichcar.com.au/features/best-hybrid-models-still-to-come-2026 (snippet)

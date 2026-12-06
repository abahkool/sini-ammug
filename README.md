# AmmuG: Land and Property Scores

A single mobile-first checklist scorecard for land and property. Confirm what is present, and AmmuG ranks **34 rural and urban uses**, showing the **best five** with scores out of **1,000**.

Open [`index.html`](index.html) directly in a browser — no server, installation or build step is required. To install it as an offline app, serve the folder over HTTPS or localhost (see [Install as an app](#install-as-an-app)).

![AmmuG: Land and Property Scores](ammug.png)

## A simpler, visual app

The interface is deliberately short: a graphic hero, three summary tiles, a live score ring and icon-led use cards. The groups run **Property details → What’s there? → Best-fit uses**. Long explanations sit behind optional drawers, so the checklist stays the main event.

![AmmuG mobile](preview/simple-mobile.png)

![AmmuG desktop](preview/simple-desktop.png)

The detailed **Best-fit uses** card sits below the checklist and optional property details, while the fixed dock or rail keeps the live leader visible:

![Best-fit result](preview/simple-result-mobile.png)

| | **AmmuG** |
|---|---|
| Landing page | [`index.html`](index.html) |
| Input | Confirm individual amenities and attributes with toggles |
| Goal | None up front; the tool recommends the best uses |
| Languages | **Bahasa Melayu (default), English, 中文** |
| Themes | **Forest + ten new colour/font themes** |
| Appearance | **Light, Dark, Follow system** |
| Offline | **Installable PWA** — Android, iPhone/iPad and desktop |
| Output | **Best five uses** out of thirty-four, each scored out of 1,000 |
| Skip a category | **N/A in the category header** |
| Import / export | **`.ammug`** files (JSON structure), CSV, HTML and PDF |

---

## What it does

- **No goal selection at the start.** Enter the evidence; the scorecard works out what the site is best suited for.
- **Individual amenity toggles.** Education is not one score — it is nursery, primary, secondary, higher education, vocational centre, library and enrichment centre, each separately confirmed.
- **N/A in every category header.** Skipping a category removes it from every score and redistributes its points across the remaining categories.
- **Collapsible input groups.** Property details and the attribute checklist each collapse completely with one control. Importing an assessment collapses both and scrolls to the result.
- **One-of choices use radio behaviour** within the toggle grid: freehold / leasehold, title type, zoning, hazard, slope, soil, value, financing, cost. Pick one; click again to clear.
- **273 checks** across **43 subcategories and 13 dimensions**.
- **Search and jump navigation.** Search across all 273 checks or jump straight to a category.
- **Live best-fit result.** Top five uses with icons, progress bars and scores; the full evidence detail stays in the report.
- **Twenty additional land and property use profiles** — livestock, aquaculture, horticulture, agritourism, equestrian, forestry, self-storage, data centre, multifamily, mixed-use/TOD, medical, education, sports, urban logistics, mobility hub, urban farm, community, co-living, events and research.
- **Bahasa Melayu by default, plus English and 中文.** Switch language from the display-settings button; every category, subcategory, amenity, result and report is translated.
- **Ten new colour-and-font themes** on top of the original Forest palette — including social-feed, story, chat, professional, video, audio and pin-inspired looks.
- **Light, Dark or Follow system appearance.** Dark mode is a full dark palette; Follow system reacts to the operating-system setting.
- **Installable offline app.** A manifest and service worker make AmmuG installable on Android, iPhone/iPad and desktop; the app shell and icons are cached after the first online visit.
- **Theme-aware AmmuG logo.** The uploaded logo is split into two alpha masks, so its house and ink shapes follow the theme ink and its green check/stars follow the theme accent instead of staying fixed navy and green.
- **Live planning note.** The report flags where the recorded zoning is weaker than the strongest option for the leading use.
- **Structured suitability report** with print / PDF, standalone HTML, CSV, `.ammug` data and clipboard summary. Reports follow the selected language, theme and appearance.
- **Autosave and `.ammug` import/export**; data stays in the browser.

---

## The 34 use profiles

AmmuG evaluates **34 use profiles** and displays the **top five** in the app and report. The **full ranking** is included in the `.ammug` export (`result.allUses`).

The table below keeps the **original fourteen profiles** so the reference scenario can be compared with earlier versions:

| Rank (original 14) | Best-fit use | Profile emphasis (category points out of 1,000) | Score | Readiness | Band (BM) |
|---:|---|---|---:|---:|---|
| 1 | Long-term Planting | Natural 162 · Legal 136 · Utilities 115 · Site 111 | **701** | 100% | Sesuai |
| 2 | Farming / Agriculture | Natural 138 · Legal 121 · Utilities 116 · Site 106 | **700** | 100% | Sesuai |
| 3 | Camp-site / Team Building | Natural 171 · Infrastructure 96 · Utilities 91 · Legal 88 | **680** | 100% | Sesuai |
| 4 | Investment / Land Bank | Natural 132 · Legal 125 · Infrastructure 100 · Market 95 | **677** | 100% | Sesuai |
| 5 | Development / Subdivision | Infrastructure 110 · Legal 107 · Natural 95 · Utilities 88 | **672** | 100% | Sesuai |
| 6 | Homestay / Retreat | Natural 163 · Infrastructure 98 · Utilities 87 · Social 83 | **666** | 100% | Sesuai |
| 7 | Family Living | Natural 117 · Social 116 · Infrastructure 107 · Commercial 88 | **664** | 100% | Sesuai |
| 8 | Commercial Use | Infrastructure 144 · Commercial 99 · Legal 96 · Utilities 94 | **662** | 100% | Sesuai |
| 9 | Institutional / Civic | Social 215 · Infrastructure 160 · Legal 150 · Site 120 | **581** | 72% | Sederhana |
| 10 | Office / Business Park | Infrastructure 170 · Commercial 120 · Market 110 · Legal 100 | **549** | 64% | Sederhana |
| 11 | Hotel / Resort | Natural 210 · On-site 130 · Infrastructure 110 · Recreation 90 | **515** | 57% | Sederhana |
| 12 | Renewable Energy | Utilities 240 · Site 180 · Infrastructure 170 · Legal 150 | **494** | 40% | Sederhana |
| 13 | Conservation / Carbon | Natural 280 · Legal 220 · Safety 120 · Site 120 | **414** | 21% | Tidak Sesuai |
| 14 | Industrial / Logistics | Infrastructure 220 · Site 180 · Utilities 160 · Legal 110 | **369** | 7% | Tidak Sesuai |

The **twenty new profiles** consolidate the rural and urban ideas in the reference library into scored asset classes. Each has a critical-readiness gate, so generic amenities alone cannot lift a site into a specialised use:

| Additional profile | Main emphasis (category points out of 1,000) |
|---|---|
| Livestock / Poultry | Natural 160 · Legal 150 · Site 150 · Utilities 120 |
| Aquaculture / Fish Farm | Utilities 180 · Natural 180 · Legal 140 · Site 130 |
| Horticulture / Greenhouse | Utilities 160 · Site 130 · Natural 120 · Legal 120 |
| Agritourism / Farm Experience | Natural 160 · Recreation 130 · Market 100 · Infrastructure 90 |
| Equestrian / Stables | Site 139 · Natural 137 · Recreation 93 · Infrastructure 93 |
| Forestry / Timber | Natural 226 · Legal 153 · Site 153 · Market 102 |
| Self-storage / Vehicle Storage | Site 191 · Infrastructure 181 · Market 128 · Legal 106 |
| Data Centre / Compute | Utilities 243 · Infrastructure 182 · Smart 141 · Legal 101 |
| Multifamily Residential | Social 137 · Infrastructure 125 · Commercial 96 · Utilities 96 |
| Mixed-use / TOD | Infrastructure 153 · Commercial 143 · Social 95 · Legal 95 |
| Medical / Healthcare Campus | Social 212 · Infrastructure 131 · Legal 121 · Utilities 91 |
| Education Campus | Social 230 · Infrastructure 120 · Legal 120 · Safety 80 |
| Sports & Wellness | Recreation 209 · Infrastructure 114 · Social 95 · Site 95 |
| Urban Logistics / Last-mile | Infrastructure 220 · Site 167 · Market 115 · Utilities 104 |
| Parking / Mobility Hub | Infrastructure 246 · Site 142 · Commercial 91 · Utilities 91 |
| Urban Farm / Vertical Farm | Utilities 177 · Natural 118 · Commercial 98 · Infrastructure 98 |
| Community / Cultural Venue | Social 220 · Recreation 130 · Infrastructure 100 · Legal 100 |
| Co-living / Serviced Apartments | Social 150 · Infrastructure 130 · Utilities 100 · Legal 100 |
| Events / Outdoor Venue | Recreation 174 · Natural 115 · Social 96 · Infrastructure 96 |
| Research / Field Station | Social 150 · Utilities 120 · Natural 120 · Infrastructure 100 |

The table above is a reference comparison of the original fourteen. The app now ranks all **34** profiles together, so a new profile such as livestock, horticulture or co-living can appear in the top five.

The profile emphasis shows the four category weights (out of 1,000) that most shape each use. The score itself is the evidence-covered share of that profile, not the profile weight.

The Malay band labels run from **Sangat Tidak Sesuai** to **Sangat Sesuai**:

| English | Bahasa Melayu |
|---|---|
| Excellent | **Sangat Sesuai** |
| Strong | **Sesuai** |
| Moderate | **Sederhana** |
| Limited | **Tidak Sesuai** |
| Low | **Sangat Tidak Sesuai** |

**Readiness** applies to the specialist asset classes. Industrial, office, hotel, institutional, energy, conservation and the twenty new profiles need defining infrastructure, resources or planning conditions that generic amenity coverage cannot capture. Their coverage score is multiplied by `0.5 + 0.5 × readiness`, where readiness combines the relevant critical checks with the fit of the recorded zoning. The original eight ungated uses do not use this adjustment.

---

## Languages, themes and appearance

**Languages.** AmmuG opens in **Bahasa Melayu**. The display-settings button in the header switches to **English** or **中文**; the choice is saved on the device. Switching language saves the current assessment and reloads the page so every generated label, category, amenity, report section and export is rebuilt in the selected language.

![Chinese interface](preview/simple-zh-mobile.png)

**Themes.** The same settings sheet offers **eleven** colour-and-font themes:

| Theme | Palette / font direction |
|---|---|
| **Forest** | The original forest-green and cream palette; Fraunces + Inter |
| **Social Blue** | Bright social-feed blue; Manrope |
| **Story** | Warm gradient purple/pink with editorial serif; Playfair Display + DM Sans |
| **Chat** | Fresh chat green on soft grey; Rubik |
| **Noir** | Monochrome, high-contrast type; Space Grotesk |
| **Professional** | Navy professional-network blue; Lora + Inter |
| **Video** | Broadcast red and white; Archivo + Roboto |
| **Loop** | Black, cyan and pink with loud display type; Bebas Neue + Outfit |
| **Audio** | Deep audio green on soft grey; Sora + Inter |
| **Pin** | Cream, red and elegant serif; Playfair Display + Inter |
| **Channel** | Airy sky blue and friendly sans; Manrope + Source Sans 3 |

The original **Forest** theme is retained; the other **ten are new**. Several are deliberately modelled on familiar social, messaging, video, music and pinboard interfaces. Themes change colour and typography only — never the assessment, weights or score. The chosen theme is saved on the device, and the report and standalone HTML export use it as well.

**Appearance.** Above the theme grid, choose **Light** (the current look), **Dark**, or **Follow system**. Dark mode uses a dark paper/card palette while keeping the selected theme’s accent and fonts; Follow system switches automatically when the operating system preference changes. The choice is saved and also applies to the report and standalone HTML export.

![Dark mode](preview/simple-dark-mobile.png)

**Logo.** The AmmuG mark is rendered from two transparent alpha masks generated from `ammug.png`: the house and ink parts follow the theme’s ink, and the green check and stars follow the theme accent. In dark mode the ink layer flips to the light text colour, so the logo stays visible on dark paper without keeping a fixed navy.

![Theme picker](preview/v2-settings-mobile.png)

---

## Categories and checks

| # | Category | Subcategories | Checks |
|---|---|---:|---:|
| 01 | Social & Community | 3 | 21 |
| 02 | Recreation & Open Space | 3 | 22 |
| 03 | Commercial & Retail | 3 | 20 |
| 04 | Infrastructure & Transport | 4 | 29 |
| 05 | Utilities & Environmental Infrastructure | 3 | 27 |
| 06 | On-site Private Amenities | 3 | 22 |
| 07 | Smart Infrastructure & Digital | 3 | 14 |
| 08 | Safety & Environmental Protection | 4 | 20 |
| 09 | Natural Amenities | 5 | 36 |
| 10 | Legal, Tenure & Planning | 4 | 23 |
| 11 | Site & Geotechnical | 3 | 16 |
| 12 | Market & Growth | 3 | 15 |
| 13 | Financial & Investment | 2 | 8 |
| | **Total** | **43** | **273** |

---

## How the score is calculated

1. **Every check is binary.** Confirmed or not confirmed. An unchecked item counts as absent.
2. **Importance weights.** Within a subcategory, each option has a weight. Coverage = confirmed weight ÷ all possible weight. For one-of choices, the strongest option for that use sets the denominator, so a weaker tenure, zoning or soil type earns partial coverage.
3. **Subcategory shares.** A category’s coverage is the weighted average of its subcategories, using the base shares from the 13-dimension framework.
4. **Use profiles.** Each of the thirty-four uses has a fixed 1,000-point profile across the 13 categories.
5. **Critical readiness.** Specialist asset classes apply `0.5 + 0.5 × readiness` to the coverage score, so a site cannot rank as industrial, data centre, aquaculture or another gated use without the defining access, infrastructure, resource, legal or zoning evidence.
6. **N/A renormalises.** If a category is skipped, its category points are removed and the use profile is rescaled to exactly 1,000 points across what remains.

Bands: **Sangat Sesuai** 750+, **Sesuai** 600+, **Sederhana** 450+, **Tidak Sesuai** 300+, **Sangat Tidak Sesuai** below 300. In English: Excellent, Strong, Moderate, Limited and Low.

The leading five are the five highest-scoring uses of the thirty-four. The score describes how much of the relevant evidence has been confirmed — it is not a probability, valuation or planning approval.

---

## Using AmmuG

1. Open [`index.html`](index.html).
2. Use the display-settings button to choose **Bahasa Melayu**, **English** or **中文**, a **Light / Dark / Follow system** appearance, and a colour/font theme.
3. **Property details** opens first. Fill name, location, area and price if useful, or use **Hide** to collapse it.
4. Fill the **What’s there?** checklist. Use the search or category chips; use **N/A** only when a whole category genuinely does not apply.
5. While ticking, the fixed bottom dock or side rail keeps the live score and leader visible.
6. Use **Hide** on the checklist to collapse all attributes, then review **Best-fit uses** below the input groups.
7. Print / PDF, export HTML/CSV/`.ammug`, or copy the summary.

**`.ammug` files are JSON inside.** The extension changed; the structure is unchanged: `app`, `version`, `generatedAt`, `assessment` (property, selected, excluded, notes, ref) and `result`. The **Import data (.ammug)** picker filters to `.ammug` only. The **Export Data** action opens the system save dialog filtered to `*.ammug` where supported, with a `.ammug` download fallback; exporting an assessment produces `.ammug`.

The file pickers use the custom **`application/x-ammug`** type rather than `application/json`. Windows was automatically adding `*.json` to an `application/json` filter; the custom type keeps the dialog showing only **`*.ammug`**.

---

## Install as an app

AmmuG is a **Progressive Web App** with a manifest and service worker.

- **Android / desktop Chrome or Edge:** open the app, then use the browser’s **Install app** action or the **Install app** button in the footer.
- **iPhone / iPad:** open in **Safari**, tap **Share**, then **Add to Home Screen**.
- **Desktop:** installing creates a standalone app window with its own icon and shortcut.

The first visit must be over **HTTPS or localhost** — browsers do not allow service workers or installation from `file://`. For local testing:

```powershell
node serve.mjs
# open http://localhost:4173/
```

The service worker caches the app shell and icons, so after the first online load the scorecard opens and works offline. Google Fonts fall back to system fonts when offline.

---

## Report contents

1. Leading use, score, band and executive summary.
2. **Best-fit uses** — five uses with scores, top contributing category, biggest gap and readiness where applicable.
3. Property and evidence coverage, including recorded zoning and skipped categories.
4. Category results table with coverage and points for the leading use.
5. Detailed confirmations by category: subcategory coverage, confirmed attributes, key gaps and notes.
6. What to confirm next, ordered by points at stake for the leading use.
7. Method, limitations and baseline due diligence.

![AmmuG suitability report](preview/simple-report-mobile.png)

---

## Files

| Path | Purpose |
|---|---|
| `index.html` | **AmmuG** — the landing page and standalone app |
| `ammug.png` | AmmuG logo artwork; source for the theme-aware masks |
| `manifest.webmanifest` | PWA name, icons, start URL and display mode |
| `sw.js` | Offline service worker and app-shell cache |
| `icons/` | 192, 512, maskable and Apple touch icons |
| `serve.mjs` | Local HTTP server for install/offline testing on localhost |
| `src-v2/base.css` | Base layout and component styles |
| `src-v2/core.js` | 273 checks, 34 use profiles, readiness gates and scoring maths |
| `src-v2/i18n-data.js` | Malay and Chinese translations for every category, subcategory, amenity and use |
| `src-v2/i18n-ui.js` | Interface and report strings in Malay, English and Chinese |
| `src-v2/logo.css` | Two-mask, theme-aware AmmuG logo |
| `src-v2/app.js` | Checklist UI, live ranking, language, theme and appearance controls, report and exports |
| `src-v2/overrides.css` | Theme palettes, settings sheet, dark mode and report additions |
| `src-v2/simple.css` | Simplified visual-first hero, score ring, cards and drawers |
| `src-v2/template.html` | HTML shell for AmmuG |
| `build-v2.mjs` | Builds `index.html` |
| `build-prod.mjs` | Builds and packages the production ZIP |
| `dist/AmmuG-production.zip` | Generated deployable production package |
| `tests/core-v2.test.mjs` | Scoring and structural tests |
| `tests/i18n-v2.test.mjs` | Translation coverage for every use, category, subcategory, amenity and UI string |
| `preview/` | Preview screenshots |

### Rebuild and test

```powershell
node build-v2.mjs
node tests/core-v2.test.mjs
node tests/i18n-v2.test.mjs
```

### Production package

Create a deployable ZIP containing only the runtime files and assets:

```powershell
node build-prod.mjs
```

Output:

```text
dist/AmmuG-production.zip
```

The archive contains:

- `index.html`
- `manifest.webmanifest`
- `sw.js`
- `ammug.png`
- `icons/` (all four PWA/Apple icons)

It excludes `demos/`, `refs/`, `src-v2/`, `tests/`, `preview/`, `README.md`, `serve.mjs` and the build scripts. Unzip at the web root and serve over HTTPS or localhost for installation and offline support.

---

## Privacy and limitations

- Assessments are stored in the browser’s `localStorage`. Export an `.ammug` file if you need a durable copy or want to move devices.
- Assessment data is never transmitted. Google Fonts is requested when online; system fonts are used offline.
- These are structured suitability aids, not valuations, surveys, planning approvals or legal opinions. Confirm title, boundaries, access, utilities, zoning and hazards before committing.

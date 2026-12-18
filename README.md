# Mitkar Builders & Developers — Public Website

Official marketing and project showcase web application for **Mitkar Builders & Developers (Mitkar Group)**, highlighting flagship residential and commercial developments across Navi Mumbai (Seawoods, Nerul, Ulwe, and Panvel).

- **GitHub Repository:** `https://github.com/i-idea-lab/mitkar-builders-and-developers-public-website.git`
- **Production Hosting:** Vercel (auto-deploys from the `main` branch; SPA fallback configured in `vercel.json`)

---

## Tech Stack

- **Framework:** React `^19.3.1` with React Router DOM `^7.18.5`
- **Build Tool:** Vite `^8.3.5` (`@vitejs/plugin-react`)
- **Styling:** Tailwind CSS `^4.3.4` (`@tailwindcss/vite`)
- **Animations & Smooth Scrolling:** GSAP (`^3.15.0` + `ScrollTrigger`), Lenis (`^1.3.27`)
- **Icons & Effects:** `lucide-react`, `canvas-confetti`
- **Linter:** `oxlint` (`^1.89.0`)

---

## New Laptop Setup Guide

No `.env` files, API keys, or external databases are required to run or build this project locally.

### Prerequisites
- **Node.js** (LTS recommended) and `npm`
- **Git** authenticated with access to the GitHub repository

### Local Installation & Commands

```bash
# 1. Clone the repository
git clone https://github.com/i-idea-lab/mitkar-builders-and-developers-public-website.git
cd mitkar-builders-and-developers-public-website

# 2. Install dependencies
npm install

# 3. Start local development server
npm run dev

# 4. Run production build (verifies Vite bundling)
npm run build

# 5. Preview production build locally
npm run preview

# 6. Run linter
npm run lint
```

---

## Project Structure & Routes

### Routes (`src/App.jsx`)
- `/` — `HomePage`
- `/portfolio` — `PortfolioPage`
- `/legacy` — `LegacyPage`
- `/project/:projectId` — `ProjectDetailPage`
- `/contact` — `ContactPage`
- `*` — Catch-all fallback to `HomePage`

### Key Directories
- `src/pages/` — Top-level route views (`HomePage.jsx`, `PortfolioPage.jsx`, `LegacyPage.jsx`, `ProjectDetailPage.jsx`, `ContactPage.jsx`)
- `src/components/` — Hero sections, project explorers, footer, navbar, modals, and GSAP visualizers
- `src/data/` — Structured static data (`projectsData.js`, `amenitiesData.js`, `connectivityData.js`)
- `public/` — Static media assets (`completed/`, `hero-showcase/`, `jewel/`, brand logos, and `tabrez-mitkar.jpg`)

---

## Client Preferences & UI Constraints (Do Not Regress)

Preserve these explicitly requested behaviors across future updates:

1. **Header Contact Number (`src/components/Navbar.jsx`):**
   - The upfront phone badge in the navbar must display `73044 51177` **without** the `+91` prefix (while keeping `href="tel:+917304451177"` on the anchor).
2. **Hero Banner Carousel (`src/components/ProjectHeroBanner.jsx`):**
   - Auto-rotates every **3 seconds** (`3000ms`) and loops back to the first slide after the last slide.
   - Slide 4 (`21-high-interiors`) tagline must read: `"Travertine accents, Italian marble foyers & sunlit suites."` (without the word `"expansive"`).
   - Slide 6 (`21-high-floorplan`) title must render strictly across **2 lines**:
     - Line 1: `ENGINEERED FOR A LIFE`
     - Line 2: `BEYOND ORDINARY`
3. **Second Viewport Stick Animations (`src/components/HeroStickAnimations.jsx` & `src/components/HomeHero.jsx`):**
   - Must remain **hidden in iPad portrait mode** and **visible only in iPad horizontal/landscape mode and desktop** (`hidden lg:landscape:block xl:block`).
   - On iPad landscape (`lg`), stick animations use `scale-[0.62]` and compact corner offsets with scaled headlines (`lg:text-5xl` / `lg:text-3xl`) so they do not overlap the headline text.
   - **Desktop (`xl` / `>= 1280px`) layout must remain 100% untouched** (`xl:block`, `xl:scale-100`, `xl:text-7xl`, `xl:text-5xl`, `xl:left-8`/`xl:right-8`/`xl:left-10`/`xl:right-10`).
4. **Footer Signature Projects (`src/components/Footer.jsx`):**
   - Must include `21 High (Nerul)`, `Jewel of Panvel (M.G. Road)`, `Apramit (Seawoods)`, and `N. M. Height (Seawoods)`.
   - Must **not** list `M. Com Pride (Seawoods)`, `Villa Castle (Seawoods)`, `M. Tech Homes (Nerul)`, or `Anmol Heritage (Ulwe)` under Signature Projects.
5. **Founder Portrait (`public/tabrez-mitkar.jpg`):**
   - Authentic portrait of Managing Director **Mr. Tabrez Ahmed Mitkar** cropped from the official Saudi event image, used on the Legacy / Founder sections.

---

## Individual Project Pages Data Audit & Verification List

> **Important:** No unverified data has been stripped yet. Use this checklist to track what is **100% verified from official sources / client creatives** versus what is **placeholder, contradictory, or AI-generated** on each `/project/:projectId` page before final launch sign-off.

**Files audited:**
- [`src/data/projectsData.js`](src/data/projectsData.js) (12 project records)
- [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) (shared template)
- [`src/components/TwentyOneHighExplorer.jsx`](src/components/TwentyOneHighExplorer.jsx) (21 High deep-dive)
- [`src/components/AmenitiesExplorer.jsx`](src/components/AmenitiesExplorer.jsx) & [`src/data/amenitiesData.js`](src/data/amenitiesData.js) (Jewel of Panvel podium)
- [`src/components/FloorPlanViewer.jsx`](src/components/FloorPlanViewer.jsx) (Jewel of Panvel floor plans)
- [`src/components/ConnectivityMap.jsx`](src/components/ConnectivityMap.jsx) & [`src/data/connectivityData.js`](src/data/connectivityData.js) (Jewel of Panvel connectivity)
- `public/` assets (all referenced local image paths exist on disk; no broken local image links)

### Legend
- ✅ **100% True / Verified** — Directly observed on uploaded creatives, floor plans, or earlier search of `mitkarbuilders.com` / `jewelofpanvel.com` / public directories.
- ⚠️ **Unverified / AI-Embellished** — Written during initial build without confirmed brochure/RERA proof. Needs client sign-off.
- ❌ **Dummy / Invalid / Contradictory** — Literal placeholder, conflicting number, wrong attribution, or likely invented ID. Must be fixed before launch.

### 1. 21 High (`/project/21-high-nerul`)

**Sources used:** Client's 4 uploaded ad creatives (`showcase-01.jpg` to `showcase-04.jpg`).

| Field / Claim | Current Value on Site | Status | Notes / Action Needed |
|---|---|---|---|
| **Project Name & Brand** | `21 High` | ✅ Verified | Confirmed on `showcase-01` to `showcase-04`. |
| **City / Node** | `Nerul, Navi Mumbai` | ✅ Verified | Confirmed on `showcase-01` (*"A rare opportunity in Nerul."*). Confirm exact Sector/Plot if it should be shown. |
| **Pricing Starting** | `₹ 4.05 Cr*` | ✅ Verified | Confirmed on `showcase-02` (*"₹ 4.05 Crore (Excluding Government Taxes)"*). |
| **RERA Carpet Area** | `1,446 sq.ft RERA Carpet Area` | ✅ Verified | Confirmed on `showcase-03`. |
| **Configuration & Density** | `4 BHK Residences` • `One Residence Per Floor` | ✅ Verified | Confirmed on `showcase-03` and `showcase-01`. |
| **Floors Shown** | `1st to 8th Typical Floor Plan` | ✅ Verified | Printed on `showcase-04`; matches 8 residential floors above stilt in `showcase-02`. |
| **Room Dimensions** | Living `6.00 × 6.10 m` (`19'8" × 20'0"`), Dining `3.35 × 3.95 m` (`11'0" × 13'0"`), Kitchen `3.35 × 3.65 m` (`11'0" × 12'0"`) | ✅ Verified | Printed directly on the `showcase-04` floor plan (also Lift `1.85 × 2.10 m`, Bed 1–4 sizes, Private Lobby). |
| **Project Photos** | `showcase-01.jpg` through `showcase-04.jpg` | ✅ Verified | Authentic creatives uploaded by the client. |
| **MahaRERA Number** | `P520000xxxxx` | ❌ Dummy Placeholder | Masked placeholder in [`src/data/projectsData.js`](src/data/projectsData.js). Also [`src/components/TwentyOneHighExplorer.jsx`](src/components/TwentyOneHighExplorer.jsx) claims *"full MahaRERA compliance"* without the real ID. |
| **"4 Master Bedrooms / 4 En-Suites"** | `"4 Master Bedrooms"` / `"4 Bedrooms with ensuite master suites"` | ❌ Contradicts Plan | [`src/data/projectsData.js`](src/data/projectsData.js) & [`src/components/TwentyOneHighExplorer.jsx`](src/components/TwentyOneHighExplorer.jsx). The blueprint (`showcase-04`) shows only **2 attached toilets** (`AT. TOILET` in Bedroom 1 & 4) plus **2 common toilets** (`CM. TOILET`). |
| **"1.1 m Tempered Glass Balustrades"** | `"1.1-metre wide seamless tempered glass safety balustrades"` | ❌ Misread Spec | [`src/components/TwentyOneHighExplorer.jsx`](src/components/TwentyOneHighExplorer.jsx). The plan labels a **`1.1 M WIDE BALCONY`**, not a 1.1 m wide balustrade. |
| **"Wraparound Balcony / Sunset Verandah"** | `"Wraparound Balcony"`, `"wraparound sun decks"`, `"western horizon views"` | ❌ Overclaimed / Unverified | The plan (`showcase-04`) shows a single `1.1 M WIDE BALCONY` off the dining zone; `showcase-01` carries a disclaimer: *"Conceptual lifestyle visualisation."* |
| **Interior Finishes** | Italian marble flooring, travertine TV wall, cove lighting, acoustic double-glazing, anti-skid deck tiles, wet/dry kitchen | ⚠️ Unverified | Visualized in `showcase-03`, which explicitly states *"Conceptual interior visualisation. Finishes and furniture are illustrative."* Needs confirmation against actual builder specification sheet. |
| **Possession & Status** | `status: "Under Construction"`, `possession: "Dec 2026"` | ⚠️ Unverified | Added during build; confirm exact status and RERA possession date. |
| **Coordinates & Nearby Landmarks** | `19.0330, 73.0197` • *"Minutes from Palm Beach Road, LP Junction, DY Patil, Atal Setu"* | ⚠️ Unverified | Generic Nerul coordinates; verify actual sector location. |
| **"100% Freehold Trust"** | `"100% Freehold Trust"` | ⚠️ Unverified | [`src/components/TwentyOneHighExplorer.jsx`](src/components/TwentyOneHighExplorer.jsx). Confirm whether plot tenure in Nerul is freehold vs. CIDCO leasehold/tripartite. |

### 2. Jewel of Panvel (`/project/jewel-of-panvel`)

**Sources used:** `mitkarbuilders.com`, `jewelofpanvel.com`, `nobrokerage.com`, `jugyah.com`, official `/jewel/` assets, and commercial creatives `showcase-05.jpg` & `showcase-06.jpg`.

| Field / Claim | Current Value on Site | Status | Notes / Action Needed |
|---|---|---|---|
| **Name, Address & Land Size** | `Jewel of Panvel` • `M.G. Road, Old Panvel, Navi Mumbai` • `~2 Acres with Dual Main-Road Access` | ✅ Verified | Confirmed in official project listings (`mitkarbuilders.com`). |
| **MahaRERA Number** | `P52000028505` | ✅ Verified | Confirmed in search records (`nobrokerage.com` / Mitkar disclosures). |
| **Project Type & Towers** | Mixed Residential & Retail • Towers: `Emerald`, `Sapphire`, `Opal`, `Pearl` | ✅ Verified | Confirmed across `jewelofpanvel.com` and official wing plan images (`public/jewel/`). |
| **Base Carpet Areas** | `367` (1 BHK), `602` (2 BHK), `871` sq.ft (3 BHK) | ✅ Verified | Lower bounds matched earlier search data; terrace apartments also exist. |
| **26,000 Sq.Ft Podium & Amenities** | ~`26,000 sq.ft` podium; pool, rooftop garden, gym, jogging track, badminton court, mini-theatre, indoor games, kids play, senior sitting, solar lighting, OWC, STP | ✅ Verified | Listed in `mitkarbuilders.com` / `jewelofpanvel.com` / `jugyah.com`, with matching official imagery in `public/jewel/`. |
| **Station & ST Depot Distances** | Panvel Railway Station `~1.5 Kms`, Panvel S.T. Depot `~1.2 Kms` | ✅ Verified | Confirmed in earlier search summary. |
| **NMIA Airport Travel Time** | `12 Mins` ([`projectsData.js`](src/data/projectsData.js) & [`ConnectivityMap.jsx`](src/components/ConnectivityMap.jsx)) vs `Approx. 3.5 Kms / 10 Mins` ([`connectivityData.js`](src/data/connectivityData.js)) | ❌ Contradictory | Self-contradiction between components (10 mins vs 12 mins), and 3.5 km road distance from Old Panvel M.G. Road to NMIA should be verified. |
| **Panvel Station Travel Time** | `Panvel Stn (3m)` ([`ConnectivityMap.jsx`](src/components/ConnectivityMap.jsx)) vs `5 Mins` ([`connectivityData.js`](src/data/connectivityData.js)) | ❌ Contradictory | Two different drive times shown in the same section. |
| **Map Pins vs Destination Cards** | Graphic pins show `Atal Setu (18m)`, `Expressway (5m)`, `"100% Signal-Free Access"`; cards show `NH-66 (0.3 Km / 1 Min)`, `Orion Mall (1.5 Kms / 5 Mins)`, generic Schools/Hospitals/Parks (`5 - 7 Mins`) | ❌ Mismatched / Unverified | Pin items (`Atal Setu`, `Expressway`, `"100% Signal-Free"`) aren't in [`src/data/connectivityData.js`](src/data/connectivityData.js). Verify actual landmarks, distances, and times. |
| **Second Road Name** | `"M.G. Road & M.Y. Road"` | ⚠️ Unverified | Printed at bottom of [`src/components/FloorPlanViewer.jsx`](src/components/FloorPlanViewer.jsx). Confirm whether the second main road is actually named `M.Y. Road`. |
| **Config Names & Upper Carpet Bounds** | `1 BHK Royale (367-425)`, `2 BHK Grande (602-680)`, `3 BHK Imperia (871-995)`, `Sky Terraces (1,150+)` | ⚠️ Likely Invented | `Royale`, `Grande`, `Imperia`, `Sky Terraces`, and the upper sq.ft numbers (`425`, `680`, `995`, `1,150+`) are unverified embellishments. |
| **Pricing** | `₹ 54 Lakhs*` (1 BHK), `₹ 88 L*` (2 BHK), `₹ 1.35 Cr*` (3 BHK), `Price on Request` | ⚠️ Unverified | AI-estimated pricing; confirm real starting prices or all-inclusive ranges. |
| **Status & Possession Date** | `status: "Under Construction"`, `possession: "Dec 2026"` | ⚠️ Unverified | Verify exact current construction stage and MahaRERA completion date for `P52000028505`. |
| **Missing Tower Floor Plan** | Only Emerald (A), Opal (C), Sapphire (D) shown | ⚠️ Incomplete / Typo | `Pearl Tower` (B-Wing?) has no tab in [`src/components/FloorPlanViewer.jsx`](src/components/FloorPlanViewer.jsx). Also contains typo `"4' x 2' verified vitrified flooring"`. |
| **Coordinates & Wing Fit-Out Specs** | `18.9902, 73.1189`; granite platform, mosquito mesh, 100% DG backup, CCTV to each flat | ⚠️ Unverified | Verify exact coordinates and flat-level fit-out brochure specs. |
| **Amenity Icon Fallback Bug** | `Award`, `Tv`, `Trophy`, `Users`, `ShieldCheck` missing from `iconMap` | ⚠️ UI Bug | In [`src/components/AmenitiesExplorer.jsx`](src/components/AmenitiesExplorer.jsx), 5 amenities fall back to showing the default `Sparkles` icon. |

### 3. Delivered Landmarks (9 Projects in `src/data/projectsData.js`)

All 9 names below appear in Mitkar Builders' delivered portfolio (`mitkarbuilders.com` / `nobrokerage.com`), and each has a real photo in `public/completed/`. However, **all detailed fields inside these 9 records were invented/estimated at build time**, and **6 of them contradict their own carpet-area range** on the same page.

| # | Project Name | Location & Status | Verified ✅ | Dummy / Contradictory ❌ & Unverified ⚠️ |
|---|---|---|---|---|
| 3 | **Apramit** (`/project/apramit-seawoods`) | `Sector 50, Seawoods` • `Delivered (100% Sold Out)` | Name, Seawoods location, photo (`01-apramit-seawoods.jpg`) | ❌ `rera: "Completed & OC Received"` shown under `MahaRERA:` label; range `650 - 1,200` vs configs `680` & `1,050`. ⚠️ Invented config names (`2 BHK Prestige`, `3 BHK Elite`), `"adjacent to Seawoods Grand Central and flamingos sanctuary"`, `"biometric security"`, `"Italian marble lobby"`, `"OC received"`, `"Sold Out"`. |
| 4 | **N. M. Height** (`/project/nm-heights`) | `Sector 50, Seawoods` • `Delivered` | Name (`N.M. Heights` in search), Seawoods location, photo (`02-n-m-height-seawoods.jpg`) | ❌ `rera: "Completed & OC Received"` under `MahaRERA:`; range `550 - 980` vs config `620`. ⚠️ `2 BHK Luxury`, `"Sector 50"`, `"automated multi-level car parking"`, `"smart home provisions"`, `"Palm Beach road & Parsik hill views"`. |
| 5 | **M. Com Pride** (`/project/m-com-pride`) | `Seawoods, Navi Mumbai` • `Delivered` | Name (`M.Con Pride` / `M. Com Pride` — **check spelling**), photo (`03-m-com-pride.jpg`) | ❌ **Location conflict**: `projectsData.js` says **Seawoods**, whereas earlier search results (`mitkarbuilders.com` summary) and the previous footer said **Nerul**; `rera: "Completed & OC Received"`; range `450 - 850` vs config `450 - 750`. ⚠️ `1 & 2 BHK Modern`, `"rooftop leisure deck"`, `"100% power backup"`. |
| 6 | **M. Com Apartment** (`/project/m-com-apartment`) | `Kamothe, Navi Mumbai` • `Delivered` | Name, photo (`04-m-com-apartment.jpg`) | ❌ `rera: "Completed & OC Received"`. ⚠️ Verify whether it is in **Kamothe**, `480 - 820 sq.ft`, `1 & 2 BHK Residences`, `"near Khandeshwar & Mansarovar stations"`, `"OC received"`. |
| 7 | **M. Com Shelter** (`/project/m-com-shelter`) | `Taloja, Navi Mumbai` • `Delivered` | Name, photo (`05-m-com-shelter.jpg`) | ❌ `rera: "Completed & OC Received"`. ⚠️ Verify whether it is in **Taloja**, `400 - 750 sq.ft`, `1 & 2 BHK Homes`, `"Taloja Panchanand Metro Station"`, `"Vastu-compliant"`. |
| 8 | **M. Tech Homes** (`/project/m-tech-homes`) | `Sector 20, Nerul` • `Delivered` | Name, photo (`m-tech-homes.jpg`) | ❌ `rera: "Completed & OC Received"`. ⚠️ Verify **`Sector 20, Nerul`**, `520 - 960 sq.ft`, `1 & 2 BHK Smart Homes`, **`"Clear title CIDCO transfer project with OC"`** (legal claim needs check), `"vitrified flooring / branded sanitary fittings"`. |
| 9 | **S. M. Heights** (`/project/sm-heights`) | `Sector 50, Seawoods` • `Delivered` | Name, photo (`07-s-m-heights.jpg`) | ❌ `rera: "Completed & OC Received"`; range `600 - 1,100` vs configs `650` & `1,100`. ⚠️ Verify **`Sector 50, Seawoods`**, `2 BHK Luxury`, `3 BHK Royal`, `"automated elevators"`, `"100% legal title & OC"`. |
| 10 | **Villa Castle** (`/project/villa-castle`) | `Seawoods, Navi Mumbai` • `Delivered` | Name, Seawoods location, photo (`08-villa-castle.jpg`) | ❌ `rera: "Completed & OC Received"`; range `720 - 1,450` vs config `820 - 1,350`. ⚠️ `2 & 3 BHK Chateaux`, `"European chateaux / stone balustrades / royal portico entry"`, `"cascading water fountain"`, **`"high 11-ft clear ceilings"`** (specific measurement unverified). |
| 11 | **Anmol Heritage** (`/project/anmol-heritage`) | `Sector 19, Ulwe` • `Delivered` | Name, Ulwe location, photo (`09-anmol-heritage.jpg`) | ❌ `rera: "Completed & OC Received"`; range `400 - 780` vs config `420 - 710`. ⚠️ Verify **`Sector 19, Ulwe`**, `1 & 2 BHK Smart Homes`, `"Bamandongri / Kharkopar"`, **`"Atal Setu towards South Mumbai in 20 minutes"`**, `"rain harvesting"`. |

### 4. Mitkar Business Arcade (`/project/mitkar-arcade`) — ❌ Entire Entry Needs Verification / Removal

Located in [`src/data/projectsData.js`](src/data/projectsData.js).

| Field | Current Value on Site | Status | Notes |
|---|---|---|---|
| **Project Existence** | `Mitkar Business Arcade` | ❌ Unverified | No official search result or client upload referenced this standalone commercial project name. (`showcase-05` & `showcase-06` commercial retail ads are for **Jewel of Panvel**.) |
| **MahaRERA Number** | `P52000030112` | ❌ Likely Invented | No source found for this RERA registration number. |
| **Hero Image** | `/jewel/05-slide.jpg` | ❌ Wrong Project Photo | Reuses a **Jewel of Panvel** render. |
| **Location** | `Old Panvel - Seawoods Corridor` | ❌ Invalid / Vague | Old Panvel and Seawoods are ~25 km apart; not a real plot address. |
| **Status / Possession / Prices** | `Ready for Fit-outs / Booking` • `Ready Soon` • `₹ 68 L*` / `₹ 85 L*` • `280 - 4,500 sq.ft` | ❌ AI-Generated | All dates, areas, and prices are fabricated. |
| **Highlights** | Double-height AC lobby, revolving glass doors, EV charging stations, fire suppression | ❌ Boilerplate | Unverified generic commercial copy. |

### 5. Template-Level Issues (`src/pages/ProjectDetailPage.jsx` — Affects Multiple Pages)

| Item | Code Location | Status | Issue Description |
|---|---|---|---|
| **"Download E-Brochure" Button** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ⚠️ Misleading UX | Does not download a file — opens the VIP booking/enquiry popup (`onOpenBooking`). |
| **`MahaRERA:` Label on Delivered Projects** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ❌ Label Mismatch | Always prefixes `project.rera` with `"MahaRERA:"`, producing `MahaRERA: Completed & OC Received` for old projects. |
| **Status Pill Always Green** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ⚠️ Styling | Uses `bg-emerald-500/20 text-emerald-400` for all statuses (`Under Construction`, `Delivered`, `Ready for Fit-outs`). |
| **`gallery` Field Unused** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ⚠️ Template Gap | `projectsData.js` defines `gallery` arrays for 21 High and Jewel, yet the template ignores `project.gallery`; the other 10 projects only ever display 1 image. |
| **Invalid Slug Silent Fallback** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ⚠️ Routing | Unknown `/project/anything` silently loads `21 High` instead of a 404 / "Project not found" screen. |
| **"View All 25+ Projects" Link** | [`src/pages/ProjectDetailPage.jsx`](src/pages/ProjectDetailPage.jsx) | ⚠️ Routing | Points to `/` instead of `/portfolio` (unlike the Footer link which goes to `/portfolio`). |

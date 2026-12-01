# TahanLama: Building Health Passport

> **Team project** · **Team MYGA** (Universiti Malaya) · Sime Darby Property University Hackathon 2026, PEOPLE track (Safety & Security).
> **Lim Lian Ching** was the technical lead and wrote the prototype code.
> Demo video: https://youtu.be/ewbJJMI2Bas · Team submission repository: [SJTEO/SIMEHACKATHON_MYGA_TahanLama](https://github.com/SJTEO/SIMEHACKATHON_MYGA_TahanLama)

TahanLama forecasts when the major parts of a strata building (roof, lifts, pumps, pipes, wiring, paint) will need replacing, turns that into what each owner will pay and when, and shows the result as a building health passport graded A to E. Residents report defects with a photo, and the management committee uses those reports to keep the forecast up to date.

This repository holds the prototype built for the Sime Darby Property University Hackathon 2026, PEOPLE track (Safety & Security).

## Running it

Everything is in one file, `index.html`. There is no build step, no backend and nothing to install.

- Open `index.html` in any modern browser, or
- Turn on GitHub Pages for this repository (Settings → Pages → Deploy from branch → `main` / root).

The page loads three.js r128 from cdnjs and the Plus Jakarta Sans font from Google Fonts. Without an internet connection it still works: the 3D view falls back to a built-in SVG drawing and the text uses the system font.

All data lives in memory. Refreshing the page, or pressing the reset button at the top right, returns everything to the sample building.

## The four views

The tabs at the top switch between four people's views of the same building.

| View | Who | What they see |
| --- | --- | --- |
| Buyer | Aina, about to buy | The passport: grade, real monthly cost, levy risk, biggest bill ahead, and a timeline of when each part is due |
| Resident | Uncle Lim, upstairs | A helpdesk chat: send a photo, pick a location, get a suggested category, then follow the report's progress |
| Committee | The management committee | **Planner**: 3D building twin, plan simulator, ten-year fund forecast, report verification and parts register. **Work orders and log**: contractor work orders raised from verified reports, plus an audit trail. **Building setup**: edit the building and its parts; every view recalculates |
| SDP | Sime Darby Property | Sponsorship calculator per project and an at-scale report revenue illustration |

## Demo walkthrough

The **Demo walkthrough** button (top right) steps through the main story. Press Next and the page, scroll position and 3D camera follow along, or click a step number to jump to it. Each step rebuilds its own starting state, so steps can be shown in any order.

1. **Start.** Grade C, real cost RM462 a month, levy risk about RM2,000 per unit.
2. **A resident reports a roof leak.** The committee verifies it as high priority: the roof moves from 2032 to 2027, the grade drops to D and the levy risk rises to about RM2,900.
3. **The committee tests options.** Phase the lifts, defer repainting and raise collection from 70% to 85%. The gap becomes a top-up of RM49 a month instead of a RM2,470 levy.
4. **Close the gap and adopt the plan.** Grade A, on track, sinking fund RM84 a month, real cost RM434.

## How the forecast works

The forecast runs year by year from 2026 for ten years.

- **Due year** for each part = year last replaced + expected life. After that it repeats every `life` years.
- **Cost** = quantity × unit cost, rising 4% a year.
- **Money in** each year = units × sinking fund per unit × 12 × collection rate.
- **Grade** = (fund today + 5 years of money in) ÷ major works due in the next 5 years. A ≥ 100%, B 80–99%, C 60–79%, D 40–59%, E < 40%.
- **Levy risk** = the lowest fund balance in the next 5 years, if negative, ÷ number of units.
- **Top-up** = the smallest extra amount per unit per month that keeps the balance from going negative in the next 5 years (found by binary search).
- **Real monthly cost** = maintenance fee + sinking fund + top-up.

Plan options change the schedule: phasing the lifts replaces half of them in the due year and the other half two years later, and deferring repainting moves it two years back.

A verified resident report changes a part's condition: high priority moves it to next year, medium cuts its remaining life by 40%, and three low reports count as one medium.

## Code layout

`index.html` has three parts: the `<style>` block, a small HTML shell (header, four empty `<section>` elements, one per view), and a single `<script>` that builds everything else. Inside the script, in order:

| Section | Main names | What it does |
| --- | --- | --- |
| Settings and sample data | `BASE_YEAR`, `HORIZON`, `WINDOW`, `DEFAULT_BUILDING`, `DEFAULT_COMPONENTS` | The sample building and its six parts |
| State | `freshState()` | Reports, work orders, audit log, draft and adopted plans |
| Engine | `events()`, `project()`, `metrics()`, `topUpNeeded()`, `effectOf()` | The forecast rules above |
| Buyer | `renderBuyer()` | The passport and roadmap |
| Resident | `renderResident()`, `classifyPhoto()`, `manualKind()` | Helpdesk chat and report tracking |
| Committee | `renderCommittee()`, `renderPlanner()`, `renderOps()`, `renderSetup()` | Planner, work orders and log, building setup |
| Building twin | `TG` (WebGL), `TW` (SVG fallback) | The 3D model; the SVG version is used when WebGL or three.js is unavailable |
| SDP | `renderSDP()`, `PROJECTS` | Sponsorship calculator |
| Demo | `DEMO`, `BEATS`, `buildDemoState()` | The guided walkthrough |

Each view is rendered from `state` as an HTML template, so a change to the state shows up once the view re-renders.

To try a different building, edit `DEFAULT_BUILDING` and `DEFAULT_COMPONENTS`, or change values in Committee → Building setup (those edits reset on refresh).

## Photo check

When a resident sends a photo, `classifyPhoto()` asks Claude to suggest which part is affected and how urgent it looks. This uses `window.claude`, which only exists when the page is opened as a published claude.ai artifact. Anywhere else, including GitHub Pages and a local file, the chat asks the resident what the problem looks like instead, and `manualKind()` maps their answer and location to a part and priority. The rest of the flow is the same either way.

The suggestion is never applied on its own. A committee member verifies every report before the forecast changes. TahanLama does not judge structural safety or give repair quotes, and all lifespans are estimates.

## Sample data and assumptions

Residensi Sampel Block B is a sample building, not a real one: built 2004, 18 floors, 300 units, fund RM580,000, maintenance RM350 a month, sinking fund RM35 (10%), collection rate 70%.

The lift replacement benchmark (about RM420,000 per lift) comes from KPKT's 2026 lift replacement programme. Prices such as RM50 per unit a year and RM99 per report are assumptions to be tested in a pilot.

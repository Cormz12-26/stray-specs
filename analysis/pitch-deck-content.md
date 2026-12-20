# CritterCare Stray — Pitch Deck Content

**Deck format:** 7 slides, 16:9. **Primary font:** Aptos (sans-serif). **Secondary font:** Georgia (serif, short emphasis only). **Title:** 32–40 pt bold. **Tagline:** 18–24 pt. **Headings:** 24–32 pt. **Body:** 18–24 pt. **Footnotes:** 10–12 pt.  
**Design:** large key figures, cards, and a discovery-to-review flow; no body bullet lists on the slides. The cover's directory panel is an illustrative concept based on requirements, not a product screenshot.

## Slide 1 — CritterCare Stray
**Tagline:** Find known strays. Share reviewed information. Care safely.  
**Team:** CritterCare  
**Visual:** Illustrative directory/profile card; show a safe public area and a visible review date.  
**Presenter note:** The available project artifacts do not contain a team contact address or channel. Add a verified contact before external circulation.

## Slide 2 — Safer choices start with trusted local information
**36.8%** — children under 15 among animal-bite patients in the cited case series.  
**59.3%** — providers in a separate survey reported poor knowledge of rabies prevention and control.  
**Bridge:** Unverified stray information can leave people without reliable guidance for safer encounters and care.

**Product response:** Reviewed profiles, safe public areas, and local care guidance.

**Presenter note:** These are the populations in the studies summarized by Sense Making. They are not pilot-city prevalence figures and do not prove that Stray will reduce bites or improve health outcomes. The bridge is a safety rationale: unverified records can leave residents without dependable encounter/care guidance; it is not a measured causal claim that records increase bite incidence. Sources: Castellano et al. (2025); Tubeo-Dilao et al. (2024).

## Slide 3 — A community directory with human review
**Discover:** Approved map/list profiles; safe area, review date, care guidance.  
**Contribute:** Sign in; submit profiles and structured updates; flag issues.  
**Review:** Approve, correct, hide, or archive before public release.  
**Protect:** Restrict precise locations; no user trails; thresholded aggregate counts.  
**Platforms:** Android-first community app; public listings and moderation on web.

**Presenter note:** This is a requirements-based product concept. No implemented software screen or code is supplied as evidence. Features are drawn from Business Requirements and Use Case Model. Business Logic v1.1 is marked Proposed and is not treated as an approval record.

## Slide 4 — Mobile is mainstream; access still varies
**98.8%** — Filipino internet users age 10+ used a cellphone in the 2024 survey.  
**48.8%** — Philippine households had internet at home; access varied by region.  
**58.3%** — households without home internet cited service cost as a barrier.  
**Product implication:** 98.8% mobile use + 48.8% home internet -> Android-first + public web.

**Pilot design hypothesis:** Low-data access; validate with residents.

**Presenter note:** The percentages are national survey findings, not the size of Stray's addressable market. The Android-first/public-web direction follows the mobile-use and home-access context. Low-data access is a design hypothesis to validate, not an existing specified feature or a demonstrated demand result. The project has no selected pilot city, validated user count, or willingness-to-pay research. Source: Philippine Statistics Authority (2025), 2024 National Information and Communications Technology Household Survey, as summarized in Sense Making.

## Slide 5 — Test sponsor economics before full-cost scale
**Pilot test case:** 1 sponsor × PHP 10 × 500 monthly active users × 12 = **PHP 60,000/year**.  
**Full-salary feasibility case:** **−PHP 7.12M NPV at 10%; no payback by Year 10.**  
**Next gate:** Pilot first. Prove demand; revisit full-pay costs before scale.

**Presenter note:** The sponsor, PHP 10 yield, and 500 Year-1 monthly active users are feasibility assumptions, not contracted revenue or observed adoption. The exact full-salary case reports Year 0 investment PHP 292,000 and NPV −PHP 7,121,490 at 10%, without payback by Year 10. The one-founder lean case also has negative NPV (−PHP 3,301,274); adding an Android Developer in Year 3 yields −PHP 8,798,950. No positive-NPV path is demonstrated. The responsible pitch is to validate sponsor interest and adoption, then rebuild the cost/compensation model before staffing or scaling. Do not call the current model sustainable.

**Scope decision for this deck:** Business Requirements is the product-scope authority here and explicitly requires a clearly labeled, non-targeted sponsor message. The feasibility note that says no sponsor feature is specified is treated as stale for this deck; update the feasibility artifact before an external funding submission. The sponsor revenue remains a scenario assumption.

## Slide 6 — Two founder roles shape the operating plan
**Business Lead**  ·  **Technical Lead**  
**Feasibility model:** two founders build the software.

**Presenter note:** The two roles and self-build approach are model assumptions in Feasibility Analysis. The artifact does not give names, qualifications, or confirm actual role assignments. Do not infer capability claims from the role titles.

## Slide 7 — Start with one local pilot
**Build local trust. Keep records reviewed. Grow from evidence.**  
1. Choose a pilot city.  
2. Assign a moderator.  
3. Validate resident need and sponsor interest.  
**Call to action:** Help shape the pilot.

**Presenter note:** The requirements and use-case model define moderator review; Feasibility Analysis uses a one-pilot-city scenario. No city or named moderator is selected in the artifacts. A verified team contact is also needed for an external pitch.

## Slide-to-artifact map

| Slide | Supporting artifacts |
|---|---|
| 1 | `stray-specs/analysis/business-logic-v1.0.md`; project identity in `stray-specs/analysis/business-logic-v1.1-proposed.md` (proposed only) |
| 2 | `stray-specs/planning/sense-making.md`; studies cited there: Castellano et al. (2025), Tubeo-Dilao et al. (2024) |
| 3 | `stray-specs/analysis/business-requirements.md`; `stray-specs/analysis/use-case-model.md` |
| 4 | `stray-specs/planning/sense-making.md`; PSA 2024 National ICT Household Survey (published 2025) |
| 5 | `stray-specs/planning/feasibility-analysis.md`; sponsor-message requirement in `stray-specs/analysis/business-requirements.md` |
| 6 | `stray-specs/planning/feasibility-analysis.md` |
| 7 | `stray-specs/analysis/business-requirements.md`; `stray-specs/analysis/use-case-model.md`; pilot-city model in `stray-specs/planning/feasibility-analysis.md` |

## Evidence-status note
The repository does not record explicit approval status for Sense Making, Feasibility Analysis, Business Requirements, or Use Case Model. This deck uses their supplied contents without claiming a formal approval record. Business Logic v1.1 is explicitly Proposed and is not treated as approved. Before external circulation, verify the artifact approvals, add a real team contact, and update Feasibility Analysis to align its sponsor-feature note with the requirements.

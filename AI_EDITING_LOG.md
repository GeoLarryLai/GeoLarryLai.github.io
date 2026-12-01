---
id: AI_EDITING_LOG
path: AI_EDITING_LOG.md
audience: LLM
purpose: domain ledger so new chats skip rediscovery
updated: 2026-11-12
quality_gate: visual check at 1440 and phone width, links and images resolve
---

# AI_EDITING_LOG

**MANDATORY:** Before non-trivial edits in this project, Read this file (min: DOMAIN_GOALS, FAILURES, CONTRACTS, ANTI, latest EDIT_LOG). After method changes, append EDIT_LOG; patch FAILURES/CONTRACTS/OPEN if truth changed. Follow END_RITUAL below.

**Talk / Work prefs** live in Cursor **User Rules** only. This file is the **domain** ledger for this project.

---

## DOMAIN_GOALS

Personal academic site for Syu-Heng (Larry) Lai (GitHub `GeoLarryLai`). Static HTML/CSS/JS on GitHub Pages, no build step.
Look: professional, clean, unique, aesthetic, one consistent topographic identity (faint Oso-lidar contour lines, small uppercase labels above titles).
References the user cited: rubenkuipers.design (cards, fonts), watracz.com (case-study pages), academic-project-astro-template (project pages), gitfolio (sticky profile), academicpages.

---

## GLOSSARY

| Term | Meaning |
|------|---------|
| Oso contours | SVG lines from `Ososlid2014_m_6ftgrid.tif`, in `assets/contours/` |
| contour-bg | CSS class that shows the contour SVG through a mask |
| case page | Research topic page: sticky facts column + body (`.case`) |
| sample pages | `projects/pyTopoComplexity/index.html` (project) and `research/east-taiwan-basins.html` (research); copy their markup |

---

## COLD_START

1. Read DOMAIN_GOALS, FAILURES, CONTRACTS, ANTI, latest EDIT_LOG.
2. Plan: one issue, confirm, next.
3. Do not rediscover closed FAILURES without new evidence.
4. Local preview: `python3 -m http.server 8765 --bind 127.0.0.1` in the project root; add `?v=N` to dodge cache.

---

## PROGRESS

| Era | What | Result |
|-----|------|--------|
| 2026-10 | Site-wide polish: design system, 7 project pages, 6 research pages, About, Projects, front page, 404, favicon/og | Pushed and published at the user's request |

---

## FAILURES

| ID | Symptom | Cause | Fix | St |
|----|---------|-------|-----|-----|
| F1 | Contour strip empty on the right | crop rows not evenly covered | `best_start()` in `drafts/make_contours.py` | closed |
| F2 | Headless Chrome width floor ~500px | Chrome limit | phone shots via 390px iframe wrapper in `drafts/phone_*.html` | closed |
| F3 | Resume iframe blank grey in screenshots | headless cannot render Google Docs | expected, not a bug | closed |
| F4 | Research facts column squeezed on phone | 2-column grid on dt/dd | `.case-facts dl{display:block}` at max-width 900px | closed |
| F5 | Browser tool shows old page | cache | `?v=N` | closed |

---

## DECISIONS

| Topic | Chose | Rejected |
|-------|-------|----------|
| Identity | Topographic contours | other motifs |
| Project pages | One shared order, long README text in "How it works" fold-outs | long single page |
| Research pages | Case-study layout with sticky facts | old prose pages |
| Old pages | Delete `blogs.html` and `contact.html` | keep |
| Images | `.webp` siblings next to PNG/JPG, originals kept | replace originals |
| pyLogCrafter | Repo is private: never link github.com | |
| pyRockImageLab | Public on GitHub, AGPL-3.0, GitHub button on the project page | leave private |

---

## CONTRACTS

Break = bug.
- Repo is public (GitHub Free cannot serve a public site from a private repo). Pages custom domain is `www.geolarrylai.com` (`CNAME` file; DNS CNAME → `geolarrylai.github.io`). The apex `geolarrylai.com` is still on Squarespace and currently 301-redirects to `http://www.geolarrylai.com` (not HTTPS). Squarespace still needs the apex forwarding target changed to `https://www.geolarrylai.com`. `geolarry.com` is NXDOMAIN and is not a site domain. No further DNS/Squarespace edits unless the user asks.
- `css/style.css` is the only stylesheet (`projects/project.css` deleted). `js/site.js` = nav toggle, tabs, copy buttons, home expertise slider, reduced-motion video autoplay off, and scroll fade-in for `[data-reveal]`. `js/reveal.js` animates `.stagger .card` on `projects.html` and `research/index.html` (and is also included on `index.html`). `js/pypi-version.js` fills live package versions on project pages.
- Palette: paper `#f4f0e8`, ink `#1b2330`, muted `#5a6370`, rust `#7c341f`, ridge `#1a3948`.
- Every page uses the shared head (og, favicon, theme-color, `js` class script), header with `.nav-toggle`, and footer with `.footer-contour`. The front page keeps its skydive closing block.
- Page width: `--page-max: clamp(1160px, 80vw, 1600px)`; `.teaser` caps at 1280px; reading columns keep their own caps.
- Front page: intro (label, h1, portrait flush on the contour band) + one sliding expertise row (`.slider[data-slider]`, scroll-snap, arrows from `js/site.js`) + contact block over the skydive photo. No `.stagger` on the front page.
- Every inner page footer is only the contour strip and "(c) 2026 Larry Syu-Heng Lai" (`.footer-base`). Bluesky is not used anywhere.
- Animated figures are looping muted `<video autoplay muted loop playsinline>` with a `-poster.webp`; the GIF originals stay in `assets/from-site/`. `research__quantitative-stratigraphic-analysis.gif` stays a GIF (100 KB). Reduced-motion users get no autoplay (`site.js`).
- `og:image` is the absolute URL `https://www.geolarrylai.com/assets/og-image.png` on every page.
- Photos are never cropped on project/research pages (`height:auto`).
- Videos: `preload="none"` + poster, except the pyLogCrafter overview (autoplay, muted, no loop, 720p copy `pyLogCrafter_explain_720p.mp4`; the 1080p original is kept, unused).
- `404.html` uses root-absolute paths. `cv.html` stays as the redirect to `about.html#resume`.
- Do not edit SubsurfiX or CISR source folders.
- Do not invent facts, years, versions or collaborators. Move text, do not rewrite.
- `drafts/` is gitignored (scripts, shots).

---

## OPEN

- `pyLogCrafter_explain_1080p.mp4` (28 MB) is unused now; delete only if the user says so.
- The in-app browser caches `css/style.css`; force a fresh load with `fetch(url,{cache:"reload"})` then reload before testing CSS changes.
- Local server: run `python3 -m http.server 8765 --bind 127.0.0.1` as a background terminal (a `nohup` from a short shell dies).
- `portrait-full-body.webp` on About is the reframed chest-up photo (576×1024). The front page uses `portrait-cutout-hd.webp`.
- Unknown facts left blank: pyValleyWidth version/license/install; pyPetrograph Python version; pyBasinSubs license; research project years, funding, coordinates (except Eastern Taiwan "23.5N 121.4E", taken from the plan).
- `https://www.geolarrylai.com` already serves the GitHub Pages site. The remaining HTTPS gap is the Squarespace apex redirect: `https://geolarrylai.com` still 301s to `http://www.geolarrylai.com`. Change that target to `https://www.geolarrylai.com` in Squarespace (DNS/registrar), not in this repo.

---

## ANTI

- Edit methods without updating this file.
- Add github.com links to pyLogCrafter.
- Edit `css/style.css` or `js/` from a subagent; main agent owns shared pieces.
- Commit, push or enable Pages without being asked.

---

## END_RITUAL

After page or style edits:

1. Check against DOMAIN_GOALS and CONTRACTS above.
2. Link check: every local `src`/`href`/`poster` exists (`drafts/audit.py` checks head/header/footer pieces).
3. Screenshot at 1440 and phone width (`drafts/shot.sh NAME W H PATH`), look at the changed pages and one neighbor that shares the CSS.
4. Click-test interactions touched (nav toggle, tabs, copy, fold-outs).
5. Append EDIT_LOG.

---

## EDIT_LOG

Append only. ≤15 lines each entry.

### 2026-10-19 — Site-wide polish (local only)
Symptom: non-front pages and project pages looked amateur | Cause: no shared design system | Decision: topographic identity, shared header/footer/labels, project template with fold-outs, research case layout, About timeline, 404, favicon/og | Files: css/style.css, js/site.js, all HTML pages, assets/contours/*, many .webp siblings; deleted blogs.html, contact.html, projects/project.css | Cache_bump: none | Status: DONE (not pushed)

### 2026-10-19 — pyLogCrafter overview autoplay
Symptom: 28 MB overview needed a click | Cause: preload none, 1080p | Decision: 7.5 MB 720p copy (no audio track in original), autoplay muted, controls kept, no loop | Files: projects/pyLogCrafter/index.html, videos/pyLogCrafter_explain_720p.mp4 | Cache_bump: none | Status: DONE

### 2026-10-19 — Front page redesign + review fixes
Symptom: front page still looked heavy (6 screens of cards), wide screens wasted space, small review gaps | Cause: stagger columns, fixed 1160px width | Decision: one sliding expertise row, title-block intro, wider page, contact block with icons, footer icons + (c), GIFs to video, repeated lede sentences removed from 5 project pages, 404 pill arrows, absolute og:image | Files: index.html, css/style.css, js/site.js, all inner pages (footer, og), 4 research/project pages (video swaps), assets/from-site/*.mp4 + posters | Cache_bump: none | Status: DONE (not pushed)

### 2026-10-19 — Titles, intro, contact copy
Symptom: user wanted PhD as a title (not after the name), fuller intro, tighter contact | Decision: titles "Quantitative geoscientist | Sedimentologist | PhD" (front) and three lines (About); QCL moved into the 2024-2026 Employment entry; degrees spelled out; front intro blends the user's self-intro (no invented years); contact shows only the Gmail address and the work address with mail and briefcase icons | Files: index.html, about.html, css/style.css | Cache_bump: none | Status: DONE

### 2026-10-19 — Front page fade-in, bigger labels, minimal footer
Decision: front intro fades in top to bottom on load (`.fx`, `--d` order); expertises head, cards and contact fade in on scroll (`[data-reveal]` + IntersectionObserver in `js/site.js`; slider cards reveal as they slide into view); reduced-motion shows everything. "Expertises" and "Contact" labels enlarged. Intro text width 40em. Inner-page footers now only "(c) 2026 Larry Syu-Heng Lai" (address, emails, social icons removed; Bluesky removed everywhere). Note: headless screenshots show unrevealed items hidden (no scroll, no animation clock); verify fades in the in-app browser | Files: index.html, css/style.css, js/site.js, 16 inner pages | Status: DONE

### 2026-10-19 — Publish
Decision: user asked to push and make the site public. Repo set public, Pages enabled from main /, CNAME larrysyuhenglai.com. DNS records are the user's step at the registrar | Files: CNAME, this log | Status: DONE
### 2026-10-19 — Résumé / CV buttons
Decision: each Résumé and Academic CV card on About has blue "Google Doc" (opens /edit) and "PDF" (direct /export?format=pdf) buttons at the upper right (`.doc-head`, `.doc-actions`, `.btn-blue`; wraps under the title on phones). User pasted the same Résumé link twice; CV buttons use the Doc ID already embedded on the page. Both PDF exports return application/pdf. Not pushed yet | Files: about.html, css/style.css | Status: DONE

### 2026-10-20 — Skills list rewrite
Decision: About Skills now five groups (Geoscience, Field and lab, Data analytics, Programming, Software) with the user's exact items, first letter of each skill uppercase | Files: about.html | Status: DONE

### 2026-10-20 — About portrait reframe
Decision: About portrait replaced with the user's reframed photo (576×1024 WebP). Front page cutout unchanged. Src has `?v=20261020` so browsers don't keep the old file | Files: assets/portrait-full-body.webp, about.html | Status: DONE

### 2026-10-20 — Drop segyio
Decision: removed segyio from the About Software tags | Files: about.html | Status: DONE

### 2026-10-20 — pyRockImageLab public + site link
Decision: user asked to open the repo and link it. LICENSE was already AGPL-3.0; GitHub now reports AGPL-3.0 and visibility public. Project page gained a GitHub pill (PyPI stays, outline), same pattern as pyPetrograph. Checked local page at desktop and 390px. User asked to push | Files: projects/pyRockImageLab/index.html | Status: DONE


### 2026-10-26 — Project pages reorder, README figures, data-driven Projects page
Decision: every project page now Overview → visuals → Key features. pyCoreRelator: Fig00, Overview, correlation-algorithm animation, Figs 1–3 (3-col, captions only), Key features, correlation-confidence animation, Figs 5–6; Sedimentology paper cited before Zenodo. Gallery "Fig. N —" counter removed site-wide. pyLogCrafter workflow clips removed (files deleted). README figures added (pyRockImageLab, pyValleyWidth Congo + Ifremer credit, pyPetrograph v0.1.1 app/AMICS). Projects page generated from `data/projects.json` by `tools/build_projects.py` (theme groups, badges, copyable citation, `hidden` flag) | Files: projects.html, data/, tools/, css/style.css, projects/*/index.html | Status: DONE

## EDIT_LOG 2026-10-26 — Task 4
- pyLogCrafter: removed PyPI button/text and card PyPI badge; version 0.5.0; QCL credit; overview and features expanded from the private README (no code, data, paths, or repo link).
- Projects page: removed status labels and "Under development." from cards; removed card Copy-button padding CSS.
- pyCoreRelator: both animations autoplay.
- pyBasinSubs: separated published R code (BasinSubs, 2022 paper, Zenodo, BSD-3) from the Python version on the way.
- Citation boxes: removed Copy buttons (install-block copy buttons and JS kept).
- 2026-10-26: removed all status rows/labels/sentences from project pages (Larry: no status anywhere).
- 2026-10-26: pyPetrograph card image -> figures/app_web_outputs.webp (1200x712).
- 2026-10-26: pyRockImageLab card image -> figures/app_web_mark_sections.webp (1440x860, app 'Mark core sections' step).
- 2026-10-26: pyRockImageLab page: new 'Browser app' section (two autoplay/loop demo videos + WebP posters in projects/pyRockImageLab/videos/) between Key features and Installation; version 0.1.0; removed QuadPicker/desktop-plot-window wording for the 0.1.0 browser app.
- 2026-10-26: PyPI version auto-update: js/pypi-version.js replaces [data-pypi] spans (fallback kept, sessionStorage cache, silent failure); Version fact added/wired on pyCoreRelator, pyTopoComplexity, pyValleyWidth, pyPetrograph, pyRockImageLab pages; tools/update_versions.py + daily workflow refresh fallbacks. pyLogCrafter and pyBasinSubs stay static.
- 2026-10-26: badges trimmed to version/license/language only: card labels -> language only; removed downloads (pepy, conda), DOI badges from cards (build_projects.py); removed Methods/Example data/Built on/Examples/Developed at facts from project pages.
- 2026-11-04: SubsurfiX page: correlation figure (figures/ex_well_correlation.webp, 1329x726) redrawn with the managua colormap at band alpha 0.35; removed 'own implementations' sentence from the porosity-map caption.
- 2026-11-08: SubsurfiX 0.2.0 page: FVM-vs-FEM and faulted-CO₂ videos (H.264 High, 4 fps, CRF 20, webp posters), fluids video re-encoded with FVM labels, old methods video and two unused figures removed; card text mentions FVM solvers and the experimental FEM solver | Files: projects/SubsurfiX/index.html, projects/SubsurfiX/videos/*, projects/SubsurfiX/figures/*, data/projects.json, projects.html | Cache_bump: none | Status: DONE
- 2026-11-10: pyBasinSubs 0.3.0 page: property-evolution section (1-D property-log and VG1 porosity MP4s with webp posters and GIF previews), re-recorded wizard demos including the property step, 0.3.0 Zenodo version DOI 10.5281/zenodo.24121914 | Files: projects/pyBasinSubs/index.html, projects/pyBasinSubs/videos/*, data/projects.json, projects.html | Cache_bump: none | Status: DONE
- 2026-11-10: pyBasinSubs page: renamed Property evolution to Property modeling, removed optional-overlay wording, kept the section before Local browser workflows, shortened video captions | Files: projects/pyBasinSubs/index.html | Cache_bump: none | Status: DONE
- 2026-11-10: pyGeoMapper page: added conda-forge version and downloads badges beside the existing PyPI badges | Files: projects/pyGeoMapper/index.html | Cache_bump: none | Status: DONE
- 2026-11-10: pyBasinSubs 0.3.2 page: replace VG1 porosity video with present-day porosity/permeability/stress animation (MP4, webp poster, GIF preview), drop the redundant Property modeling wizard-step sentence, citation updated to 0.3.2 Zenodo version DOI 10.5281/zenodo.24122693 | Files: projects/pyBasinSubs/index.html, projects/pyBasinSubs/videos/* | Cache_bump: none | Status: DONE
- 2026-11-11: pyLogDigitizer 0.3.0 page: page reordered like the README (installation section, no hero); app Curves screenshot as card image; STONE 5-19 figures, KGS data source per example and 5-tab app demo (visible cursor; VP9 webm + H.264 1280×720, webp poster); Chitwood 12 and USA 'A' 16 figures; Utah FORGE example and the accuracy table removed; version DOI 10.5281/zenodo.24150637 filled in; concept DOI kept on the card | Files: projects/pyLogDigitizer/index.html, videos/*, figures/app_curves_view.webp (added), figures/hero_scan_to_las.webp (deleted), figures/ex_color_stone_detect.webp, figures/ex_color_stone_trace.webp, figures/ex_linestyle_usa.webp, figures/ex_qc_usa.webp, figures/ex_qc_chitwood.webp, figures/overlay_scan_chitwood.webp, data/projects.json, projects.html, projects/SubsurfiX/index.html | Cache_bump: none | Status: DONE
- 2026-11-11: pyLogDigitizer page: drop TIFF-centric file-type wording; describe input as image scans and digital-print PDFs (TIFF, PNG, JPEG, PDF) | Files: projects/pyLogDigitizer/index.html, data/projects.json, projects.html, projects/SubsurfiX/index.html | Cache_bump: none | Status: DONE
- 2026-11-12: pyLogDigitizer 0.4.0 page: Vector and mixed PDFs card, any LAS step, file-type note matching the README, IBDP data credit (non-commercial), notebook 06 line, re-recorded STONE app video (live poster kept), new CCS1 vector app video (MP4/webm, webp poster), citation updated to 0.4.0 Zenodo version DOI 10.5281/zenodo.24166606; card unchanged | Files: projects/pyLogDigitizer/index.html, projects/pyLogDigitizer/videos/* | Cache_bump: none | Status: DONE
- 2026-11-12: pyLogDigitizer page: describe it as a machine-learning-assisted digitizer in the lede, meta and card; retitle feature 03 to ML-assisted layout and header and add the U-Net and deep-learning OCR wording | Files: projects/pyLogDigitizer/index.html, data/projects.json, projects.html, projects/SubsurfiX/index.html | Cache_bump: none | Status: DONE
- 2026-11-12: Align package cards, ledes, meta and next-project teasers with current README overviews for pyTopoComplexity, pyCoreRelator, pyValleyWidth, pyRockImageLab, pyPetrograph and pyBasinSubs; leave pyLogDigitizer, pyGeoMapper and SubsurfiX website overviews (already consistent); do not touch pyLogCrafter | Files: data/projects.json, projects.html, projects/pyTopoComplexity/index.html, projects/pyCoreRelator/index.html, projects/pyValleyWidth/index.html, projects/pyRockImageLab/index.html, projects/pyPetrograph/index.html, projects/pyBasinSubs/index.html, projects/pyGeoMapper/index.html (pyPetrograph teaser only), projects/pyLogDigitizer/index.html (pyBasinSubs teaser only) | Cache_bump: none | Status: DONE
- 2026-11-12: Trim project card descriptions and next-project teasers to short, brief lines; leave project-page ledes and meta descriptions unchanged | Files: data/projects.json, projects.html, projects/pyTopoComplexity/index.html, projects/pyCoreRelator/index.html, projects/pyValleyWidth/index.html, projects/pyRockImageLab/index.html, projects/pyPetrograph/index.html, projects/pyBasinSubs/index.html, projects/pyGeoMapper/index.html, projects/pyLogDigitizer/index.html, projects/SubsurfiX/index.html, projects/pyLogCrafter/index.html (pyRockImageLab teaser only) | Cache_bump: none | Status: DONE

- 2026-11-12: Quick consistency and style fixes (local only, not committed). Renamed the front-page heading and slider aria-labels from "Expertises" to "Expertise". Recolored About Résumé/CV `.btn-blue` from one-off `#2563b8`/`#1b4c92` to `--ridge`/`--ridge-2`. Synced `pyLogCrafter` CSS cache tag and bumped every page to `?v=20261112a` for the button-color change. Added the missing conda-forge pill on `pyGeoMapper` (`https://anaconda.org/conda-forge/pygeomapper`), matching other project pages. Updated CONTRACTS/OPEN: custom domain is `www.geolarrylai.com`, `og:image` uses that host, `site.js` description matches the file, and the Squarespace apex still forwards to `http://www.geolarrylai.com` (needs `https://`). `geolarry.com` is NXDOMAIN. Did not touch unlinked/upcoming research or goSPL-LandLab-Bridge cards. | Files: index.html, about.html, css/style.css, projects/pyGeoMapper/index.html, projects/pyLogCrafter/index.html, all other HTML pages (cache bump only), this log | Cache_bump: 20261112a | Status: DONE (not pushed)
- 2026-11-12: Replace the pyBasinSubs projects card (1-D geohistory at 199 Ma) with stacked 0 Ma stills, 1-D above 2-D, using the existing card-figs pattern. | Files: data/projects.json, projects.html, projects/pyBasinSubs/figures/hero_geohistory_north_sea_30-4-1_0ma.webp, projects/pyBasinSubs/figures/vg1_growth_restoration_0ma.webp, this log | Cache_bump: none | Status: DONE

- 2026-11-12: Remove "(concept DOI)" labels from citations, keeping the DOI links. pyBasinSubs and pyLogDigitizer project-page citations now say "All versions" only; the pyLogDigitizer extra sentence about the header and card was dropped. projects.json editor note now says "all-versions DOI". | Files: projects/pyBasinSubs/index.html, projects/pyLogDigitizer/index.html, data/projects.json, this log | Cache_bump: none | Status: DONE
- 2026-11-12: Swap the pyBasinSubs card top image to the 1-D thermal-history geotherm at 199 Ma (base / TD); keep the 2-D 0 Ma restoration below. | Files: data/projects.json, projects.html, projects/pyBasinSubs/figures/thermal_history_north_sea_30-4-1_199ma.webp, projects/pyBasinSubs/figures/hero_geohistory_north_sea_30-4-1_0ma.webp (removed), this log | Cache_bump: none | Status: DONE
- 2026-11-12: Add a brief AGPL meaning sentence on every public project page; put the pytopotoolbox GPL note on its own line; change 1-D/2-D to 1D/2D in pyBasinSubs prose, cards, alts and the pyLogDigitizer next-project teaser. File paths and historical log entries are unchanged. The pyLogCrafter license is still listed as Proprietary. | Files: data/projects.json, projects.html, projects/pyBasinSubs/index.html, projects/pyLogDigitizer/index.html, projects/SubsurfiX/index.html, projects/pyGeoMapper/index.html, projects/pyRockImageLab/index.html, projects/pyPetrograph/index.html, projects/pyTopoComplexity/index.html, projects/pyValleyWidth/index.html, projects/pyCoreRelator/index.html, this log | Cache_bump: none | Status: DONE
- 2026-11-13: Update the SubsurfiX Kansas CO2 comparison video, poster and caption to the 20 MPa producer BHP case. | Files: projects/SubsurfiX/index.html, projects/SubsurfiX/videos/faulted_co2_kansas.mp4, projects/SubsurfiX/videos/faulted_co2_kansas-poster.webp, this log | Cache_bump: none | Status: DONE
- 2026-11-13: Update the SubsurfiX Kansas FVM-vs-FEM video and poster to turbo pressure and RdYlBu_r temperature colormaps. | Files: projects/SubsurfiX/videos/fem_vs_fim_kansas.mp4, projects/SubsurfiX/videos/fem_vs_fim_kansas-poster.webp, this log | Cache_bump: none | Status: DONE

- 2026-11-13: Trim the SubsurfiX description, examples and feature cards for 0.2.1; update the version and citation DOI to 10.5281/zenodo.24213288. | Files: data/projects.json, projects.html, projects/SubsurfiX/index.html, this log | Cache_bump: none | Status: DONE
- 2026-12-01: pyLogDigitizer 0.5.0 project page: new overview, feature cards and limitations text, a SHUMWAY 4 straightening section with a stages figure, a 0.5.0 walkthrough video below the IBDP CCS1 clip, and the version 0.5.0 citation DOI 10.5281/zenodo.24729066. | Files: projects/pyLogDigitizer/index.html, projects/pyLogDigitizer/figures/app_step1_stages_shumway.webp, projects/pyLogDigitizer/videos/app_walkthrough_050.mp4, projects/pyLogDigitizer/videos/app_walkthrough_050.webm, projects/pyLogDigitizer/videos/app_walkthrough_050-poster.webp, this log | Cache_bump: none | Status: DONE

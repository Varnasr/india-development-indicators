# India Development Indicators

Shared engineering standard: @.claude/engineering-standards.md. It applies to all work in this repository. This file adds what is specific to the project, and wins where the two disagree.

Thirteen World Bank indicators for India, fetched live, with three hand-typed sets of figures beside them. Single page, no build step, deployed on Netlify.

## Commands

```bash
python3 scripts/check.py        # static checks, run by CI
python3 -m http.server 8000     # then open http://localhost:8000
```

Note that a local server does **not** send the `netlify.toml` headers, so the
Content-Security-Policy you see locally is only the `<meta http-equiv>` one.

## The CSP is declared twice, and that is the thing to get right

`index.html` carries a `<meta http-equiv="Content-Security-Policy">` and
`netlify.toml` sets the same header. A browser enforces the **intersection**, so
whichever is tighter governs and the looser one is invisible.

They had drifted. The header was carried over verbatim when this site was split
out of the Experiments repository, which hosts many tools, so it allowed ten
origins this site never touches: unpkg, cdnjs, openlibrary.org, the three
open-meteo endpoints, api.dhsprogram.com, tessdata.projectnaptha.com,
basemaps.cartocdn.com and licensebuttons.net.

Nothing broke, and nothing would have. The meta policy was a strict subset of
the header for every directive, so the intersection already equalled the meta
policy. The hazard ran the other way: delete the meta tag believing the header
covered it, and the policy silently widens by ten origins.

The header is now the meta policy verbatim, plus `object-src`, `worker-src` and
`media-src`, which a meta tag has no reason to carry. `scripts/check.py` fails
if the two drift apart again.

## The top bar and the look come from ImpactMojo

Since 25 December 2026 the page opens with the ImpactMojo top bar. It fills
`<div class="im-bar-slot" data-im-bar data-theme-key="idi.theme">`; without
JavaScript the slot shows one link to impactmojo.in. `site-chrome/` is a copy.
Edit the originals in the ImpactMojo repository, run
`python3 scripts/sync-guest-chrome.py` there, and commit the result here.

- The bar owns the theme and the reading font. It keeps `light`, `dark` or
  `system` under `idi.theme`, sets `data-theme` on `<html>` and sends `im:theme`.
  A script in `<head>` that sets the theme before first paint must treat
  `system` as no choice.
- Google Analytics loads only after the reader presses Accept on the notice the
  bar shows (`site-chrome/ga-load.js`). The choice is kept in `im-analytics-consent`, and
  "Cookie settings" in the bar's Aa panel asks again. A page with analytics needs
  `ga-load.js` and the consent default before `gtag('config')`. Never put a
  googletagmanager tag in a page. `scripts/check.py` checks this.
- Log in always looks signed out here, because the session belongs to
  www.impactmojo.in.
- `data-site.css` is the page's design, shared by Climate Emissions, Development
  Indicators and SDG Progress: Source Serif 4 and Inter, a ruled page, light and
  dark tokens. Put a rule in `index.html` only when it belongs to this page.
- `data-forms.js` draws the forms that replaced long bar charts, at the owner's
  request (25 December 2026: no endless bar charts). They are drawn on canvas,
  redraw on `im:theme`, and each keeps its data table, CSV and PNG. Do not bring
  the bar lists back.
- The site icon is ImpactMojo's and comes from the same script. `_site_icon` in
  `scripts/check.py` fails if a page stops naming it.
- `_shared_bar` in `scripts/check.py` fails if the slot, a file or the theme key
  goes missing. It was fault-injected.

## Libraries

Chart.js comes from jsDelivr at an exact version with an
`integrity` hash. To move a version, take the hash from the file itself
(`openssl dgst -sha384 -binary FILE | openssl base64 -A`, on the copy in the npm
package) and change the address and the hash together. A wrong hash stops the
script, and the charts give way to their tables.

Give Chart.js a tick `callback` only when there is one. `callback: undefined`
replaces the default, and a category axis then prints 0, 1, 2 in place of its
names. No error is raised; it was found in a screenshot.

## Watch out for

- **A CSP that is too tight fails silently.** The script does not load, the
  chart does not draw, and only the browser console says why. If you add a CDN,
  add it to **both** policies.
- **Inline event handlers work here only because `script-src` carries
  `'unsafe-inline'`.** Tighten that to a nonce or a hash and every one of them
  stops firing with nothing on the page to show it. A check pairs the two.
- **Fonts and icons are served from this site** since 25 December 2026, so
  `font-src` is `'self'` and Google Fonts and Iconify are out of both policies.

## Data

`const BASE = 'https://api.worldbank.org/v2/country/IND/indicator/'`, with thirteen series listed in `INDICATORS`. All thirteen answered on 24 December 2026, when the World Bank's last update was 16 December.

The page derives its most recent year from the clock rather than pinning one, so
it advances on its own. A check fails if a literal year is introduced, because
that is how a live explorer becomes quietly stale a year later without anything
erroring.

**The page carried wrong figures until 24 December 2026.** The central spending
chart was labelled Union Budget 2024-25. Its roads and defence values were right
(2.78 and 1.72 lakh crore rupees). Railways was 2.65 against 2.55 in the
expenditure budget, housing and urban affairs 0.84 against 0.83, renewable energy
0.92 against 0.19, and ports and shipping 0.34 against 0.02. The telecom value was
not checked. It also set ministry totals beside a capital outlay under the word
"capital". Ten state HDI values were labelled UNDP 2022; Global Data Lab's 2022
values, as Wikipedia lists them, differ for the three compared (Kerala 0.758
against 0.782 on the page, Delhi 0.734 against 0.760, Himachal Pradesh 0.715
against 0.717). Several insight sentences gave a cause or a direction the figures
did not support. Nothing failed, because nothing compared them with a source.

- **The World Bank retired `EN.ATM.CO2E.PC`.** The API answers 200 with a message
  and no data, which the page read as an empty series. It is
  `EN.GHG.CO2.PC.CE.AR5` now, which leaves out land use change, and a message
  from the API is treated as a failure.
- **A series that did not arrive and a series with no figures for the years
  chosen are different things**, and the page says which.
- **Every figure names its year.** Series end in different years, so two numbers
  side by side may be for 2024 and 2025. The sector chart uses the latest year
  that all its parts share.
- **Sentences are computed from the figures**, direction included. Do not write a
  cause into one.

### Refreshing the hand-typed figures

`scripts/check.py` holds these, so change the check in the same commit.

- **Union Budget**, each February: Expenditure Profile, Statement 3
  (`indiabudget.gov.in/doc/eb/stat3a.pdf`). The chart shows the nine largest
  demands in Rs crore and the statement's own grand total.
- **State HDI**: Global Data Lab, Subnational HDI (`globaldatalab.org/shdi`).
  All 36 states and union territories, one version, one year. UNDP does not
  publish state values.
- **National HDI**: UNDP, Human Development Report, Table 1. A rank is
  comparable only inside one report. The national value there and Global Data
  Lab's India value differ, because their versions differ.
- **Timeline**: an entry needs a source link that was opened.

## Testing

`.github/workflows/ci.yml` runs `scripts/check.py` on every push and pull
request. Before 2026-09-22 there was no CI in this repository at all.

On 24 December 2026 checks were added for the pinned libraries, the canonical
address and share image, dashes and unsupported wording, the text alternative and
downloads of every chart, the closed maintainer notes, and the World Bank codes and
hand-typed figures.
Each was fault-injected, 18 faults in all, and each fault failed. The check for a
pinned year used to pass as soon as the page called `getFullYear()` anywhere; it
now looks for a pinned year first.

The checks need no network and cannot see what an API answers. After changing the
page, open it in a browser at 390x844 and 1280x900 in both themes, and also with
the API blocked and with the CDN blocked.

## One row, one footer and full width across the ImpactMojo sites (25 December 2026)

The ten sites listed on impactmojo.in/live-projects.html share the ImpactMojo
bar, the row under it (mark, name, this site's pages) and the footer, at the
owner's request. The row and footer rules are `.sr-row` and `.sr-foot`, from
`css/site-row.css` in the ImpactMojo repository, which `sync-guest-chrome.py`
adds to the end of the copied `site-chrome.css`. Change them there.
- `.sr-nav` holds links to the page's own sections, so a renamed section id breaks one.
- Everything runs the width of the window with `--im-edge` at each side, so the
  bar, the row, the page and the footer line up. Do not bring back a centred
  container. Introductions and notes stop at 72rem.
- The device, light and dark buttons are always visible in the bar, except
  under 380px where one button steps through them. The bar's menu folds at 1220px.
- The list of sister sites in the footer is filled by the bar's script into
  `[data-im-family]`; without JavaScript it is one link to the list.

# App Privacy Pages

One static website holding every app's privacy policy under a single address —
one page per app, so each Google Play listing can point at its own page URL.
Plain HTML/CSS, no build step: the site works by serving this folder as-is, and
it can be dropped into GitHub Pages unchanged.

## Hosting (planned — not yet deployed)

GitHub Pages, account `silvesterweber-lgtm`, repo `app-pages`:

- Home: `https://silvesterweber-lgtm.github.io/app-pages/`
- Each app's Play listing uses:
  `https://silvesterweber-lgtm.github.io/app-pages/<page>`

## Page paths (28 apps)

| App | Path | Play privacy URL |
|---|---|---|
| BinderCan | `bindercan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/bindercan/privacy.html |
| Buy and Sell | `buyandsell/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/buyandsell/privacy.html |
| CampCan | `campcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/campcan/privacy.html |
| CleanCan | `cleancan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/cleancan/privacy.html |
| DealCan | `dealcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/dealcan/privacy.html |
| DetentionCan | `detentioncan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/detentioncan/privacy.html |
| Diesel Mate | `dieselmate/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/dieselmate/privacy.html |
| EquipCan | `equipcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/equipcan/privacy.html |
| FleetCan | `fleetcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/fleetcan/privacy.html |
| GateCan | `gatecan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/gatecan/privacy.html |
| InspectCan | `inspectcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/inspectcan/privacy.html |
| JobCan | `jobcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/jobcan/privacy.html |
| Legal Aid Helper | `legalaidhelper/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/legalaidhelper/privacy.html |
| LegalCan | `legalcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/legalcan/privacy.html |
| MeasureCan | `measurecan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/measurecan/privacy.html |
| PetCan | `petcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/petcan/privacy.html |
| PawPorch | `pawporch/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/pawporch/privacy.html |
| PillCan | `pillcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/pillcan/privacy.html |
| PlainPaper | `plainpaper/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/plainpaper/privacy.html |
| PlantCan | `plantcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/plantcan/privacy.html |
| ReceiptCan | `receiptcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/receiptcan/privacy.html |
| RemoteCan | `remotecan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/remotecan/privacy.html |
| RemoteWeb | `remoteweb/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/remoteweb/privacy.html |
| SleepCan | `sleepcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/sleepcan/privacy.html |
| SportCan | `sportcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/sportcan/privacy.html |
| TaxiCan | `taxican/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/taxican/privacy.html |
| TrekCan | `trekcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/trekcan/privacy.html |
| UnlockCan | `unlockcan/privacy.html` | https://silvesterweber-lgtm.github.io/app-pages/unlockcan/privacy.html |

## Sources

Policy wording is copied exactly from each app's own source — the
`*-app/store-listing/` privacy file where one exists; otherwise the privacy
section of the app's preview page (Dec 28, 2026 disclaimer/privacy pass),
GateCan's corrected policy in `fuelcan/policies/`, and EquipCan's website
privacy page. Markdown sources (PillCan, GhostCan, GateCan) were rendered to
HTML with the wording unchanged.

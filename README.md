# Fuel

A meal, macro and weight log that lives in one HTML file and never phones home.

![Fuel: progress trend, today's log and the add-food sheet](docs/0-hero.png)

> All screenshots use a made-up sample user with eight weeks of generated logs. No real data.

## The problem

Every macro app I tried wanted an account, a subscription, or a barcode-scanning habit I wasn't going to keep. What I actually needed was smaller: log the same twenty foods fast, see whether the week is on target, and know my real maintenance calories instead of a formula's guess. And I didn't want my weight history sitting on someone else's server.

## What it does

- **Today:** calories left, protein / carbs / fat bars, and the week so far as a strip of days, so one big dinner reads as one day and not a failed week.
- **Fast logging:** an add sheet per meal with Recent (last portion pre-filled), Foods, saved Meals and a live USDA search. "Copy last day" and saved "Usual days" fill a whole day in one tap.
- **Foods and recipes:** your own ingredients and meals with per-100 g macros; recipes roll up into one food.
- **Progress:** 7-day weight trend with weekly rate, intake vs target by week, body fat / lean mass trends.
- **Energy:** an estimated TDEE that calibrates the watch's burn against what you actually ate and how your weight moved.
- **Apple Health in, no server:** an iPhone Shortcut copies yesterday's burn and this morning's weigh-in; you tap Paste. A second Shortcut lets you describe a meal in plain words and paste the result.
- **Backups:** automatic local snapshots plus a JSON export / import.

## How it works

```mermaid
flowchart LR
  A[iPhone Shortcut<br/>Health burn + weight] -- clipboard --> P[Paste on Today]
  C[Shortcut + Apple Intelligence<br/>'two eggs and toast'] -- clipboard --> P
  U[USDA FoodData Central] -- search --> L
  P --> S[(State in localStorage)]
  L[Log sheet] --> S
  S --> V[Today · Week · Progress · Energy]
  S -. snapshots .-> I[(IndexedDB)]
  S -. export .-> J[JSON backup file]
```

Everything is one `index.html`: plain JavaScript, no framework, no build step. State is a single JSON object saved to `localStorage` on every change, with rolling snapshots in IndexedDB so a cleared tab can be recovered. A small service worker caches the app shell, so it opens offline from the home screen. The only network call is the optional USDA search.

The energy estimate compares average intake on *complete* days with the weight trend over the same weeks (about 7,700 kcal per kg), then uses that to correct the watch's reported burn.

## Screenshots

| | | | |
|---|---|---|---|
| ![Today](docs/1-today.png) | ![Add food](docs/2-log-food.png) | ![Foods](docs/3-foods.png) | ![Weight trend](docs/4-trend.png) |
| Today: macros left and the week so far | Add sheet: last portions pre-filled | Food library and meals | 7-day weight trend |
| ![Week](docs/5-week.png) | ![Energy](docs/6-energy.png) | ![Body](docs/7-body.png) | ![Settings](docs/8-settings.png) |
| Intake vs target, by week | Calibrated TDEE | Body fat and lean mass | Targets, Health and USDA setup |

## Stack

| Part | Choice |
|---|---|
| App | One HTML file, vanilla JS, inline SVG charts |
| Storage | `localStorage` + IndexedDB snapshots, JSON export |
| Offline | Service worker, installable PWA |
| Food data | USDA FoodData Central API (optional) |
| Health data | iPhone Shortcuts → clipboard |

## How to run

No build and no dependencies. Serve the folder over HTTP (service workers don't run from `file://`):

```bash
python3 -m http.server 8000
# open http://localhost:8000
```

On iPhone, host it anywhere static (GitHub Pages works), open it in Safari, then Share → Add to Home Screen.

USDA search works out of the box with the shared `DEMO_KEY`, which is rate-limited. For regular use, get a free key at [fdc.nal.usda.gov](https://fdc.nal.usda.gov/api-key-signup) and paste it in Settings → USDA food search. There are no environment variables: the key stays in the browser with the rest of your data.

## What I learned

- **"Complete day" is the most important button in the app.** Averages over half-logged days lie. Marking a day complete is what makes the weekly average and the TDEE estimate honest.
- **Weekly beats daily.** Showing the week's budget turned "I blew today" into "I have 5,600 left for four days", which is the version of the number people actually act on.
- **One file is a feature.** No build means I can fix something from my phone and it ships when the page reloads. The service worker version bump is the whole release process.
- **The clipboard is a perfectly good API.** Shortcuts → clipboard → Paste got Apple Health data into a web app with no native code and no server.

## License

MIT. See [LICENSE](LICENSE).

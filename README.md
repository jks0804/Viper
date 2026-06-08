# Viper

Internal multi-window "tab reducer" — a single-page personal dashboard
(in-page title **STROH HUB**, originally **Sx3 HUB**). Live demo:
<https://viper.stroh.io/>.

The app is a single self-contained `index.html`: editable iframe tab
system, a green-bar notepad with per-line copy, a sticky-notes board
(latest: the *NeoBoard v10* workspaces system), an inline clock + weather
widget with a stopwatch, a password generator, and dual web search.

## Branches

- **`main`** — the current app plus its reconstructed version history.
- **`OLD`** — the original GitHub Pages repository, kept untouched as an
  archive (its own `CNAME`, `_config.yml`, and legacy assets).

## Reconstructed history

This project predates the author's use of git: each iteration was saved
as a separate file (`v1.html`, `v2.1.html`, … `pre-final.html`, plus the
live `PROD/index.html`). The `main` branch replays those files as a
linear history of `index.html`, one commit per saved version, ordered by
version number and corroborated by feature/library evolution.

**Dates are approximate.** Each commit's author/committer date is the
original file's last-saved timestamp (`mtime`). Many files were mass
re-saved in November 2025, so the early dates are not true authoring
dates and are not strictly monotonic — trust the commit *order*, not the
timestamps.

Excluded from the history: `v3.html` (empty), the `mobile/*` UX
experiments, `v14.html` (an abandoned long-press stopwatch experiment
that was reverted before release), and the `index.html` "Redirecting…"
sandbox stub.

### Version map

| Commit | Source file | Highlights |
|--------|-------------|------------|
| v1 | `v1.html` | ~2017 original: Bootstrap 2 / jQuery 1 / Knockout, image-ping status, service embeds |
| v2.1 | `v2.1.html` | Bootstrap 5 rewrite, editable tabs, sticky notes; renamed STROH HUB |
| v2.5 | `v2.5.html` | Logo watermark, Tasks tab, auto-copy passwords, persistent caps |
| v2.7 | `v2.7.html` | Stripped green-bar notepad, confetti, analytics |
| v4 | `v4.html` | Green-bar notepad + sticky organize return, Clock tab |
| v5 | `v5.html` | Inline clock + Open-Meteo weather widget |
| v6 | `v6.html` | Dark-mode toggle; password cap 64→128 |
| v7 | `v7.html` | "Hide Top Bar" toggle; consolidated JS init |
| v8 | `v8.html` | System/Light/Dark theme picker |
| v9 | `v9.html` | Responsive notepad, per-item top-bar toggles |
| v10 | `v10.html` | Sticky-note JS dedupe (last `sx3-` key prefix) |
| v11 | `v11.html` | Rename `sx3-`→`stroh-`, mobile responsive + pinch-resize |
| v12 | `v12.html` | DDG/DuckAI search tweaks, omni-search autoselect |
| v13 | `v13.html` | Inline stopwatch returns |
| final | `final.html` | Stopwatch reverse-direction button (despite the name, not the tip) |
| pre-final | `pre-final.html` | Notepad render-perf rewrite, green-bar alignment fixes |
| PROD | `PROD/index.html` | NeoBoard v10 sticky workspaces, rich-text — current live build |

## Files

- `index.html` — the dashboard (current = the PROD build).
- `clock.html` — the Clock tab's iframe widget; a live dependency of the
  current build (current snapshot only — earlier per-version clock files
  were not preserved).
- `assets/` — legacy CSS/JS/fonts/images the original `v1` build depends
  on; later versions are self-contained / CDN-based.

## License

GPLv3. See [LICENSE](LICENSE).

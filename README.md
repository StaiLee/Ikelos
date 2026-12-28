<div align="center">

<img src="assets/readme-banner.svg" alt="Ikelos — tactical website cloner & web-recon engine" width="100%"/>

<p><em>« Absorb. Replicate. Browse offline. » — named after Ikelos, the Greek daemon of realistic dreams: a faithful replica of the original.</em></p>

<p>
  <img src="https://img.shields.io/badge/Go-1.24%2B-0891B2?style=flat-square&logo=go&logoColor=white&labelColor=0D0D12" alt="Go 1.24+"/>
  <img src="https://img.shields.io/badge/Bubble_Tea-1.3.10-0891B2?style=flat-square&labelColor=0D0D12" alt="Bubble Tea 1.3.10"/>
  <img src="https://img.shields.io/badge/goquery-1.11.0-0891B2?style=flat-square&labelColor=0D0D12" alt="goquery 1.11.0"/>
  <img src="https://img.shields.io/badge/Mirror-MIRROR_%C2%B7_SHADOW_%C2%B7_BLITZ-0D0D12?style=flat-square&logoColor=00F0FF" alt="3 operational modes"/>
  <img src="https://img.shields.io/badge/License-MIT-0891B2?style=flat-square&labelColor=0D0D12" alt="MIT License"/>
</p>

**Concurrent website mirroring engine in Go · goquery HTML/CSS surgery · live Bubble Tea dashboard · offline-browsable output**

[Overview](#sec-overview) · [Features](#sec-features) · [Architecture](#sec-arch) · [Quick start](#sec-quickstart) · [CLI reference](#sec-cli) · [Runtime controls](#sec-controls) · [Limits & security](#sec-security)

</div>

---

<a id="sec-overview"></a>
## 🧬 Overview

**Ikelos** (`v8.0.0 "THE SURGEON"` in the engine identity) is a concurrent command-line website mirroring and web-surface acquisition engine written in Go. Point it at a URL: it hunts `robots.txt` and `sitemap.xml` first, crawls in-scope pages with a bounded worker pool, downloads referenced assets (images, stylesheets, scripts, fonts, media), rewrites DOM and CSS references to local paths, and writes a filesystem-safe tree you can open **offline** in a browser.

While it runs, a full-screen [Bubble Tea](https://github.com/charmbracelet/bubbletea) dashboard renders target metrics, ingestion counters, worker saturation and a scrolling live feed — all fed by lock-free snapshots so the UI never stalls the crawl.

- **To whom it is for**: pentesters and bug bounty hunters capturing a target's web surface, developers keeping offline documentation archives, OSINT/recon workflows preserving page layouts, and CTF players hoarding static docs.
- **Where it sits in StaiLee's ecosystem**: an independent Go tool focused on faithful replication rather than exploitation. Its `-proxy` flag drops cleanly into interception setups (`http://127.0.0.1:8080` for Burp Suite) or local SOCKS5 relays, complementing StaiLee's recon and offensive tooling without depending on them.

---

<a id="sec-features"></a>
## ✦ Key features

| Area | What the code actually does |
|:---|:---|
| ⚙️ **Bounded concurrency** | Fixed pool of `-threads` goroutines (default `20`, minimum `1`) fed by a mutex + `sync.Cond` queue (`dispatcher.go`). An **exact `pending` counter** (not a racy `WaitGroup`) detects true completion; periodic queue compaction releases processed URL strings. |
| 🔁 **Disciplined retries** | Up to **3 attempts** on transient failures only (network errors other than context cancellation, HTTP `5xx`, HTTP `429`). Exponential backoff `200ms × 2ⁿ` capped at `5s` plus up to 50 % random jitter. Permanent `4xx` responses are never retried. |
| 🔬 **goquery surgery** | Rewrites `src`, `href`, `data-src`, `data-original`, `poster` on `img`, `source`, `link`, `script`, `video`, `audio`, `iframe`, `embed`, plus **`srcset`** (keeping `2x` / `640w` descriptors) and inline `style="url(...)"`. |
| 🎨 **Stylesheet surgery** | Localizes `url(...)` and `@import "..."` inside external `.css` files and inline style attributes, skipping `data:` URIs and normalizing paths to forward slashes. |
| 🕸️ **Seeding & scope** | Fetches `robots.txt` (bot token `ikelos`, `Allow`/`Disallow`, `*`/`$` wildcards) and `sitemap.xml` (**one level of sitemap-index nesting**) synchronously *before* workers start. Follows `<a href>` links only on the same host (port-insensitive) with page-like extensions. |
| 🌐 **CDN assets still mirrored** | Asset URLs discovered by the rewriter (`rewrite.Sink.Localize`) are enqueued **even on other hosts** (CDNs), so offline pages keep their external stylesheets and scripts. Non-HTTP schemes (`data:`, `javascript:`, `mailto:`, `tel:`, `blob:`, fragments `#...`) are dropped by `urlx.Resolve`. |
| 🗂️ **Hardened storage** | Deterministic URL → path mapping under `<out>/<host>/`: extensionless paths get `.html`, directories get `index.html`, query strings get an 8-char MD5 suffix, segments over 100 chars collapse to MD5 + extension, Windows-forbidden characters become `_`. Every path is checked with `filepath.Rel` so **nothing writes outside `-out`**. |
| 🕶️ **Identity & network** | Rotating pool of 5 browser User-Agents unless `-ua` pins one; HTTP/HTTPS or SOCKS5 proxy via `-proxy`; keep-alive transport (`1000` max idle conns, `256` per host, `90s` idle timeout); per-job panic recovery. |
| 🖥️ **Mode-themed TUI** | Three palettes tied to `-mode` (Cyberpunk Cyan MIRROR, Void Purple SHADOW, Magma Red BLITZ), gradient header, 40-sample activity sparkline, saturation bar and colour-coded log tags (`SCAN`, `SAVE`, `FAIL`, `PACK`, `SEER`, `WARN`). |

### Honest I/O and link accounting

A file increments `Files` **only after `store.Save` succeeds** (`0644` files, `0755` directories); write failures increment `Errors` and surface in the live feed. Ingestion counters split saved files into `HTML` (rewritten pages), `CODE` (CSS + JS) and `IMG` (images and all other binary assets). `RelPath` computes relative paths between mirrored files and falls back to the absolute URL on error so links never silently break.

---

<a id="sec-arch"></a>
## 🏗️ Architecture & pipeline

<div align="center"><img src="assets/readme-pipeline.svg" alt="Ikelos pipeline: preflight robots/sitemap and urlx scope, dispatcher and fetch pool, goquery surgery and safe store, Bubble Tea TUI" width="100%"/></div>

`main.go` is deliberately thin: it parses flags, normalizes the target URL (defaulting to `https://` when no scheme is given), builds an `engine.Config` and runs `engine.Run()` in a goroutine alongside the Bubble Tea `Program`. The engine depends only on small leaf packages and never knows about the UI.

1. **Preflight (`robots` + sitemap)** — `robots.txt` is parsed unless `-ignore-robots` is set; `sitemap.xml` (with same-host `<loc>` seeds, one nested index level) is ingested unless `-nositemap` is set. Seeds enter the queue **before** any worker can drain it.
2. **Dispatch (`engine.dispatcher`)** — jobs are either `jobCrawl` (page-like links up to `-depth`) or `jobAsset`. Deduplication happens at enqueue time via a `sync.Map`, keeping the pending counter exact. Parent jobs submit discovered links/assets **before** calling `disp.complete()`, so `pending` never hits zero prematurely.
3. **Fetch & process (`engine.fetch`)** — persistent HTTP client with optional proxy, per-request `Referer` propagation and response cap. Non-200 responses are dropped after retry policy; non-HTML payloads fetched by a crawl job are saved directly as assets.
4. **Rewrite (`rewrite` via `Sink`)** — `rewrite.HTML` and `rewrite.CSS` are pure functions whose only side effect goes through `Sink.Localize(absURL, base)`: the engine registers an asset download job and gets back its future relative path immediately, before the asset itself is even downloaded.
5. **Render (`tui`)** — the TUI polls `eng.Snapshot()` every `100ms` (atomic counters + dispatcher `pending`) and consumes `eng.Logs()`. Log sends use a non-blocking `select` on a `4096`-entry buffered channel: **slow UI = dropped log lines, never a blocked crawler**.

### Package map

| Package | Responsibility |
|:---|:---|
| `main.go` | Flag parsing, URL normalization, `Config` assembly, engine goroutine + Bubble Tea lifecycle, final summary print. |
| `internal/engine` | Worker pool, `dispatcher`, HTTP fetcher, retry/backoff, sitemap hunter, orchestration, `Stats` snapshot. |
| `internal/rewrite` | Pure goquery HTML rewriting, `srcset` parser, CSS `url()` / `@import` rewriting, `Sink` interface. |
| `internal/store` | Deterministic URL → safe path mapper, query/length MD5 hashing, path-traversal guard, file writes, `RelPath`. |
| `internal/robots` | `robots.txt` parser and matcher (user-agent groups, `Allow`/`Disallow`, `*` and `$`). |
| `internal/urlx` | Absolute URL resolution (`Resolve`) and port-insensitive host comparison (`SameHost`). |
| `internal/tui` | Bubble Tea dashboard (`dashboard.go`), 3 mode palettes (`theme.go`), gradient/bar helpers (`render.go`), multi-page interactive manual (`help.go`). |

---

<a id="sec-quickstart"></a>
## ⚡ Installation & quick start

**Requirements:** Go **`1.24+`** (module `go 1.24.0`, toolchain `go1.24.11` in `go.mod`) and a terminal with TrueColor support for the dashboard.

```bash
git clone https://github.com/StaiLee/Ikelos.git
cd Ikelos

# Build (produces ./ikelos with stripped symbols)
go build -ldflags="-s -w" -o ikelos .

# ...or run the full pipeline: dependency tidy + vet + tests + build
make
```

Cross-platform prebuilt binaries (`linux/amd64`, `linux/arm64`, `windows/amd64`, `darwin/amd64`, `darwin/arm64`, built with `CGO_ENABLED=0` and `-ldflags="-s -w"`) are produced by the release workflow on `v*` tags — see the [Releases page](https://github.com/StaiLee/Ikelos/releases).

Run your first mirror:

```bash
./ikelos -url https://example.com -out ./cloned_site
```

Running `./ikelos` with **no `-url`** opens the built-in interactive manual in alternate-screen mode. After a crawl finishes, the dashboard shows **`💎 ARCHIVE SECURED.`**; press **`Q`** to exit the TUI and print the final summary (`[+] ARCHIVE COMPLETE. N files downloaded (X MB).`).

### Makefile targets

| Target | Action |
|:---|:---|
| `make` (`all`) | `check-deps` (`go mod tidy`) → `vet` → `test` (`go test ./...`) → `build` |
| `make build` | `go build -ldflags="-s -w" -o ikelos .` |
| `make run` | Builds then runs `./ikelos` (opens the interactive manual without `-url`) |
| `make test` | `go test ./...` — 18 test functions across `engine` (unit + integration), `rewrite`, `robots`, `store` and `urlx` |
| `make vet` | `go vet ./...` |
| `make install` | Builds then moves `./ikelos` to `/usr/local/bin/ikelos` (uses `sudo`) |
| `make clean` | Removes the `ikelos` binary and `./cloned_site` (use with care if `-out` was the default) |
| `make help` | Prints the command summary |

---

<a id="sec-cli"></a>
## 🚀 CLI reference

```bash
./ikelos -url <TARGET> [flags]
```

### Operational modes (`-mode`, case-insensitive)

| Mode | Default timeout | Behaviour & TUI accent | Best for |
|:---|:---|:---|:---|
| `MIRROR` *(default)* | `45s` | No artificial delay, Cyberpunk Cyan theme (`#00F0FF`) | Full-fidelity archives, UI reference |
| `SHADOW` | `45s` | Random **400–1399 ms jitter** before each page fetch, Void Purple theme (`#A020F0`) | Rate-limited targets, low-profile crawling |
| `BLITZ` | `15s` | Short timeouts, Magma Red theme (`#FF3300`) | Fast docs dumps, CTFs, data hoarding |

Unknown mode strings fall back to `MIRROR` (`engine.ParseMode`).

### Flags

| Flag | Default | Description (from `main.go`) |
|:---|:---|:---|
| `-url` | `""` | Target URL. Scheme optional (`https://` prepended); only `http` and `https` accepted. Omit for the interactive manual. |
| `-out` | `./cloned_site` | Output directory for the mirror. |
| `-mode` | `MIRROR` | Operational profile: `MIRROR`, `SHADOW` or `BLITZ`. |
| `-depth` | `2` | Maximum recursion depth for `<a href>` page links. |
| `-threads` | `20` | Concurrent workers (values `< 1` clamped to `1`). |
| `-proxy` | `""` | Proxy URL, e.g. `http://127.0.0.1:8080` or `socks5://127.0.0.1:9050`. |
| `-ua` | `""` | Custom `User-Agent` header (overrides the 5-browser rotation pool). |
| `-nositemap` | `false` | Disable the `sitemap.xml` hunter. |
| `-ignore-robots` | `false` | Skip `robots.txt` fetching and rules entirely. |
| `-insecure` | `true` | Skip TLS certificate verification (`-insecure=false` to enforce TLS checks). |

### Built-in limits (constants, not flags)

| Constant | Value | Where |
|:---|:---|:---|
| Max response body per resource | **64 MiB** (`64 << 20`, read via `io.LimitReader` — larger bodies are truncated at the cap) | `main.go` `defaultMaxBody` |
| Max fetch attempts | **3** (`defaultRetries`) | `main.go` `defaultRetries` |
| Retry backoff base / cap | `200ms × 2^attempt`, capped at `5s`, + up to 50 % jitter | `internal/engine/fetch.go` |
| SHADOW crawl jitter | Random `400–1399 ms` per page crawl (`400 + rand(1000)`) | `internal/engine/engine.go` |
| Log channel buffer | `4096` entries (non-blocking drop when full) | `internal/engine/engine.go` |

### Examples

```bash
# High-fidelity offline archive
./ikelos -url https://example.com -mode mirror -out ./archives/example

# Low-profile crawl through a local SOCKS5 relay, custom UA, depth 3
./ikelos -url https://example.com -mode shadow -depth 3 -proxy socks5://127.0.0.1:9050 -ua "Mozilla/5.0"

# Fast documentation dump: 50 workers, sitemap disabled, enforce TLS validation
./ikelos -url https://docs.example.com -mode blitz -threads 50 -nositemap -insecure=false
```

---

<a id="sec-controls"></a>
## 🎮 Runtime controls & dashboard

| Key (dashboard) | Action |
|:---|:---|
| `P` | Toggle pause / resume — paused workers hold their slot and make **zero network I/O** (checked every `200ms`); borders turn warning-coloured and status shows `SYSTEM HALTED.` |
| `Q` / `Ctrl+C` | Abort immediately — calls `eng.Cancel()` (cancels in-flight HTTP requests via `context.Context` and shuts down the dispatcher), exits the TUI and runs `eng.Cancel()` a second time after `Program.Run()` to guarantee teardown. |
| `↑` / `↓` (viewport keys) | Scroll the live feed viewport. |

| Key (interactive manual, no `-url`) | Action |
|:---|:---|
| `→` / `l` / `Enter` / `Space` | Next manual page |
| `←` / `h` / `Backspace` | Previous manual page |
| `Q` / `Ctrl+C` | Exit manual |

The dashboard displays `MEM` (heap allocated MB via `runtime.ReadMemStats`), `GRT` (live goroutine count via `runtime.NumGoroutine()`), `NET` (average MB/s since start), `ACT` (active workers / pool size), `QUE` (outstanding pending jobs) and a 40-column sparkline of active workers (capped at 10 bars).

---

## 🗂️ Project layout

```
.
├── assets/
│   ├── banner.svg                # original project banner (preserved)
│   ├── readme-banner.svg         # animated hero banner (SMIL, self-contained SVG)
│   └── readme-pipeline.svg       # animated architecture / dataflow diagram
├── .github/workflows/
│   ├── ci.yml                    # GitHub Actions CI: go build ./... + go vet + go test -v
│   └── release.yml               # tag v* → cross-compiled release archives (5 OS/arch targets)
├── internal/
│   ├── engine/                   # engine.go, dispatcher.go, fetch.go (+ dispatcher & integration tests)
│   ├── rewrite/                  # rewrite.go: goquery HTML, srcset and CSS surgery via Sink (+ tests)
│   ├── robots/                   # robots.go: robots.txt parser and rule matcher (+ tests)
│   ├── store/                    # store.go: URL→path mapping, MD5 collapse, traversal guard, Save, RelPath (+ tests)
│   ├── tui/
│   │   ├── dashboard.go          # live Bubble Tea dashboard model and layout
│   │   ├── help.go               # multi-page interactive manual model
│   │   ├── render.go             # gradient text and progress bar helpers
│   │   └── theme.go              # MIRROR / SHADOW / BLITZ lipgloss palettes
│   └── urlx/
│       ├── urlx.go               # Resolve and SameHost helpers
│       └── urlx_test.go
├── go.mod                        # module ikelos, go 1.24.0, bubbletea, bubbles, lipgloss, goquery
├── go.sum
├── LICENSE                       # MIT License
├── Makefile                      # build / test / vet / run / install / clean / help targets
├── main.go                       # thin CLI wiring: flags → engine.Config → engine + TUI
├── README.md
└── SECURITY.md                   # private vulnerability disclosure policy
```

---

<a id="sec-security"></a>
## ⚖️ Honest limitations, security & ethics

### Technical limits to know before pointing it at a target

- **TLS verification is off by default (`-insecure=true`).** Convenient against self-signed internal/CTF hosts, but for integrity-sensitive archiving pass `-insecure=false`.
- **64 MiB per-resource cap truncates silently.** `io.LimitReader` reads at most `64 MiB` of a response body; an oversized video or archive is saved truncated rather than rejected.
- **`robots.txt` matching uses bot token `ikelos`, not the rotated HTTP User-Agent.** HTTP `User-Agent` headers rotate through 5 browser strings unless `-ua` pins one, whereas robots groups are selected by matching group tokens as substrings of `ikelos` (longest token wins, falling back to `User-agent: *`). Among matching rules, the longest pattern wins and `Allow` beats `Disallow` on equal length.
- **HTML only — no JavaScript execution.** Ikelos fetches raw HTML over HTTP and parses it with goquery (plus lazy-load attributes `data-src` / `data-original`). Client-side rendered SPAs that inject DOM or assets purely via JavaScript will only yield their static HTML shell and referenced assets.
- **Scope is host-based and port-insensitive.** `urlx.SameHost` compares hostnames ignoring ports; linked pages on another port of the same hostname are considered in-scope, and assets on external hosts (CDNs) are fetched into the mirror. Total asset count is bounded by discovered unique URLs (`sync.Map`), not by a hard global file budget.
- **TUI requires a real terminal.** The dashboard and manual run in Bubble Tea alternate-screen mode; non-interactive scripted use expects a PTY.

### Legal & ethical use

Ikelos is built for **digital archiving, offline reading, security research and authorized testing**. Mirroring websites you do not own or lack permission to test may violate terms of service, rate limits or copyright law. Keep `robots.txt` respected unless you have a reason and authorization to override it, prefer `SHADOW` or modest `-threads` against fragile targets, and route traffic deliberately when using proxies.

Found a vulnerability in Ikelos? Please **do not open a public issue** — follow [SECURITY.md](SECURITY.md) and report it privately by email to **102300908+StaiLee@users.noreply.github.com** (initial response target: within 72 hours).

### License

Distributed under the **MIT License** — see [LICENSE](LICENSE).

<div align="center">
<br/>

**StaiLee** — pentester · red teamer · builder of autonomous tools<br/>
<sub>Ikelos — absorb · replicate · browse offline · <b>Go</b> · <b>Bubble Tea</b> · <b>goquery</b></sub>

</div>

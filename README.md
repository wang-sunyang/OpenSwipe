<p align="center">
  <img src="assets/cover.svg" alt="OpenSwipe" width="100%">
</p>

<p align="center">
  <b>A GitHub discovery feed built for developers</b><br>
  Real-time data · Custom ranking · Zero build · Single-file frontend
</p>

<p align="center">
  <b>English</b> | <a href="README.zh-CN.md">简体中文</a>
</p>

<p align="center">
  <img alt="HTML5" src="https://img.shields.io/badge/HTML5-E34F26?logo=html5&logoColor=white">
  <img alt="JavaScript" src="https://img.shields.io/badge/JavaScript-F7DF1E?logo=javascript&logoColor=111">
  <img alt="GitHub API" src="https://img.shields.io/badge/GitHub-Search%20API-181717?logo=github">
  <img alt="License" src="https://img.shields.io/badge/license-MIT-0E9384">
  <img alt="Version" src="https://img.shields.io/badge/version-1.1.0-0E9384">
</p>

---

## Overview

**OpenSwipe** (开源刷刷) is an open-source discovery tool for developers. It turns real-time GitHub repository data into an endless recommendation feed and ranks it with a custom scoring system that gradually adapts to your follows, likes, and browsing behavior.

The project is an **original practice work** built with plain HTML, CSS, and JavaScript. There is no build step and no backend.

> Not affiliated with Bilibili or GitHub. This is not an official GitHub product.

## Features

| Module | Description |
| --- | --- |
| Real-time feed | Pulls real repositories from the GitHub Search API by channel, shows 8 at a time, and loads more on scroll |
| Network scheduling | Preconnect, request coalescing, two-layer cache, RTT-adaptive timeouts, rate-limit backoff, and near-bottom prefetch |
| Custom ranking | Two channels: mainstream recommendations and hidden gems, with 1 gem slot per 4 items |
| Hidden gems | Scores low-star but active repositories separately; filters out empty descriptions and stale projects |
| Personal profile | Follow +3, like +2, view +0.5; language and topic preferences are scoped per account |
| Diversity control | At most 2 items per owner; language share is capped |
| Recommendation reasons | Cards explain “Hidden gem · fast star growth”, “You often read JavaScript”, “Matches #react”, and more |
| Follow / like | Follows and likes persist locally; the Following page lists saved repositories |
| Repository detail | Gradient hero, author follow, like/copy/GitHub actions, ranking explanation, and related repositories |
| Scroll isolation | The detail page scrolls independently, locks the background, and restores the home position on close |
| Dark mode | Manual toggle with persistence, driven by the same design tokens |
| Shop / settings | A membership-store-style shop page and a grouped settings page as product demos |
| Offline fallback | Automatically falls back to local sample data when GitHub is rate-limited or unavailable |

## Ranking

Candidates come from the GitHub Search API. Each channel has its own query, for example:

```text
Recommend: stars:>1000 pushed:>last year
Frontend:  topic:frontend stars:>500 pushed:>last year
Rust:      language:Rust stars:>1000 pushed:>last year
```

OpenSwipe Rank then computes a combined score:

```text
score =
  34% quality (log10 stars)
+ 24% freshness (exponential decay since the latest push)
+ 20% language preference (normalized profile)
+ 14% topic preference (normalized topic matches)
+ 5%  popularity
+ 3%  exploration (deterministic hash + random salt)
```

After scoring, diversity constraints are applied:

- At most 2 repositories per owner;
- A single language can occupy at most 50% of the candidate pool;
- “Shuffle” changes the exploration salt and re-ranks without re-requesting the same data.

Profiles are stored in the browser and scoped per account. When signed out, ranking falls back to quality + freshness + exploration.

### Hidden Gems

In addition to the mainstream feed, each channel maintains a low-exposure candidate query:

```text
Recommend: stars:50..1500 pushed:>last 180 days fork:false archived:false
Frontend:  topic:frontend stars:50..1500 pushed:>last 180 days fork:false archived:false
Rust:      language:Rust stars:50..1500 pushed:>last 180 days fork:false archived:false
```

Gem candidates are filtered for missing descriptions, no push in the last 180 days, or fewer than 50 stars, then ranked with a separate score:

```text
gemScore =
  28% freshness (latest push)
+ 24% low exposure (fewer stars scores higher)
+ 18% star velocity (stars / project age)
+ 14% language preference
+ 10% topic preference
+ 6%  exploration
```

The two streams are then interleaved: one gem slot for every four recommendation slots, about 25%. Gems are subject to the same owner and language diversity limits and are marked “💎 Gem” on the card. The goal is not to force obscure projects into the feed, but to give low-exposure projects a stable exploration quota behind a quality floor. The Trending channel stays purely trending; other channels enable gem slots.

## Network Scheduling

`NetBoost` is a browser-side request scheduler. It cannot change physical bandwidth; it reduces perceived latency and duplicate work:

- `preconnect` / `dns-prefetch` warm-up for `api.github.com`;
- In-memory + `sessionStorage` two-layer cache with a 5-minute hit window;
- Concurrent requests for the same URL are coalesced into one;
- Timeouts adapt to the recent RTT average (6–15 seconds);
- `X-RateLimit-*` / `Retry-After` are honored; prefetch stops during cooldown;
- The next page is prefetched during browser idle time near the bottom of the feed;
- Prefetch is disabled on slow networks or when data saver is enabled.

## Quick Start

No dependencies to install. Start any static file server:

```bash
git clone https://github.com/<your-username>/OpenSwipe.git
cd OpenSwipe
python3 -m http.server 8000
```

Open <http://localhost:8000>.

You can also open `index.html` directly, but a local server is recommended because some browsers restrict `fetch` and `sessionStorage` on `file://` pages.

## Deploy to GitHub Pages

1. Push the repository to GitHub with `main` as the default branch;
2. Open **Settings → Pages**;
3. Under **Build and deployment → Source**, choose **Deploy from a branch**;
4. Select the `main` branch and the `/ (root)` folder;
5. Save and visit `https://<your-username>.github.io/OpenSwipe/`.

The repository includes `.nojekyll`; no extra build configuration is required.

## Project Structure

```text
.
├── index.html          # Entry point: markup, styles, interactions, and ranking
├── assets/
│   └── cover.svg       # README cover
├── README.md           # English documentation (default)
├── README.zh-CN.md     # Chinese documentation
├── SECURITY.md
├── LICENSE
├── .gitignore
└── .nojekyll           # GitHub Pages static-site marker
```

Inside `index.html`:

- **Data layer**: `fetchGithubPage()`, `CHANNEL_QUERY`
- **Network layer**: `NetBoost` cache, request coalescing, RTT-adaptive timeouts, rate-limit backoff, and prefetch
- **Ranking layer**: `buildProfile()`, `scoreRepo()`, `gemScore()`, `rankRepos()`
- **Feed layer**: `renderFeed()`, `fetchNextBatch()`, `paintFeed()`, `IntersectionObserver`
- **Interaction layer**: repository detail, follow, like, search, settings, dark mode

## Privacy & Security

- No backend, database, or analytics scripts; all user data stays in the browser.
- GitHub tokens are stored only in the current tab's `sessionStorage`, expire when the tab closes, and are sent only to `api.github.com`.
- Use a **least-privilege, read-only** fine-grained token. Do not use a classic token with repository write scopes.
- Nickname, follows, likes, dark mode, and repository metadata are stored in `localStorage`. Use **Settings → Clear storage** to remove the cache.
- To report a security issue, use GitHub Security Advisories rather than a public issue containing a token.

## Known Limitations

- The unauthenticated GitHub Search API allows about **10 requests/minute**; authenticated requests allow about **30/minute**. The hidden-gems channel adds one extra request on the first load of each channel. When rate-limited, the app falls back to local sample data.
- The shop, orders, and some settings entries are product-form demos; no real transactions or account system are connected.
- Data is stored locally and does not sync across devices.
- The app targets modern browsers and relies on `IntersectionObserver`, `color-mix`, `backdrop-filter`, and similar features.
- Desktop uses a centered mobile layout; the primary target is phones and narrow screens.

## Roadmap

- [ ] GitHub OAuth Device Flow instead of manual tokens
- [ ] Recommendation profile visualization and manual reset
- [ ] More channels and multi-query candidate fusion
- [ ] Optional PWA offline cache
- [ ] Automated accessibility and regression tests

## Acknowledgements

- **Bilibili Android app**: The mobile feed layout, bottom navigation interaction, grouped settings page, and repository detail information structure are inspired by the Bilibili Android app. This is for interaction and visual study only. The project does not use Bilibili's logos, icons, fonts, or other official assets and is not affiliated with Bilibili.
- **GitHub REST API**: Repository search, repository details, and user information come from GitHub's public API. The GitHub name and data belong to GitHub, Inc. This project is not an official GitHub product.
- **Open-source community**: Thanks to the authors and maintainers of every repository shown here, and to everyone who has helped through issues, suggestions, and testing feedback.
- **Icons**: All interface icons are hand-written inline SVGs; no third-party icon library is used.

## Contributing

Issues and pull requests are welcome.

- Search existing issues before opening a new one, and include browser, device, reproduction steps, and screenshots when possible.
- For feature changes, open an issue first to discuss the approach.
- Fork the repository and create a feature branch from `main`; keep commit messages clear.
- The project intentionally stays single-file, build-free, and dependency-free. Reuse the existing native implementation and design tokens where possible.
- Never commit real GitHub tokens in code, screenshots, or logs.
- Before opening a PR, start a local static server and verify at least: home load, channel switching, feed pagination, dark mode, and returning from settings.
- UI pull requests should include before/after screenshots or recordings.

## Disclaimer

This is a personal practice project for learning and technical demonstration only.

- It is not affiliated with Bilibili, and it does not use Bilibili trademarks, logos, or official assets.
- It is not an official GitHub product and is not affiliated with GitHub. The GitHub name and data belong to GitHub, Inc.
- Repository data comes from the public GitHub API and remains the property of the respective repository authors.

## License

[MIT](LICENSE) © 2026 OpenSwipe Contributors

# AGENTS.md

Instructions for AI coding agents working on `LukeSchlangen/LukeSchlangen`.

## Purpose & Visibility

This special repository powers the GitHub profile README rendered at [`https://github.com/LukeSchlangen`](https://github.com/LukeSchlangen).

- It **must remain public** for GitHub to display `README.md` on the profile page.
- It is designed as an **engaging, GitHub-native interactive experience** that always refers visitors back to [`https://www.luke.mn`](https://www.luke.mn).

## Connected Repository Contract (`LukeSchlangen/luke.mn` is Source of Truth)

[`LukeSchlangen/luke.mn`](https://github.com/LukeSchlangen/luke.mn) ([`https://www.luke.mn`](https://www.luke.mn)) is the **single source of truth** for Luke Schlangen's bio, role, links, headshots, and core public profile information. Read its companion instructions at [`LukeSchlangen/luke.mn/AGENTS.md`](https://github.com/LukeSchlangen/luke.mn/blob/main/AGENTS.md) (check `../luke.mn/AGENTS.md` first if mounted locally; otherwise inspect via `gh`).

**Mandatory reverse-direction rule:** If asked to update Luke's bio, role, employer, focus areas, core tools, featured talks/series, Code Championship details, social links, headshot, or disclaimer while working in this repo, **NEVER edit this repo in isolation**. Update `LukeSchlangen/luke.mn` **first** as the single source of truth, and update `LukeSchlangen/LukeSchlangen` in the same workflow so both stay aligned.

- **No silent skips:** If `LukeSchlangen/luke.mn` is neither locally mounted nor writable via `gh`, warn the user explicitly, provide the exact proposed changes for `LukeSchlangen/luke.mn`, and ask them to attach or update that repository so the source of truth does not fall behind.
- **Paired delivery:** Open linked companion PRs across both repos so they merge together without drift, **or** commit and push both repos in the same task when direct pushes to `main` are explicitly requested.
- **GitHub sidebar bio:** Whenever Luke's role, employer, or core tagline changes materially, remind the user to update the 160-character GitHub profile sidebar bio at `https://github.com/settings/profile` and confirm the Website field points to `https://www.luke.mn`.

## Content Ownership Boundaries

### Synced From `LukeSchlangen/luke.mn`

| Source in `LukeSchlangen/luke.mn` | What stays synced | Target here |
| --- | --- | --- |
| `src/components/Bio.ts` | Role, employer, focus (`builders`), core tools (`Google AI Studio`, `Firebase`, `Cloud Run`), philosophy (`learning follows excitement`), flagship content (*The Agent Factory*, hands-on labs, conference talks), background, Code Championship | `README.md` intro bio & "Pick Your Path" links; plus `assets/banner-light.svg` & `assets/banner-dark.svg` when the tagline changes |
| `src/pages/HomePage.ts` | Display name, title (`Lead AI Builder Advocate`), description | `assets/banner-light.svg` & `assets/banner-dark.svg` subtitle, and `README.md` hero copy / `alt` text |
| `src/components/ProfileImage.ts` & `public/headshots/` | Default transparent PNG headshot (`HEADSHOTS.standard.src`) | `README.md` headshot `src` URL (`https://www.luke.mn/headshots/...`) |
| `src/components/SocialIconBar.ts` | Canonical external social URLs (`YouTube`, `LinkedIn`) | `README.md` primary link badges |
| `src/components/Footer.ts` | Ownership disclaimer | `README.md` footer disclaimer |
| `src/routes.ts` & `src/utils/path-builder.ts` | Linked top-level routes (`/faq`, `/deploy`, `/qr`, `/quiz`, `/trending`, `/links`) and URL-driven theme segments (`/fun`, `/professional`, `/dark`, `/third-person`, `/short`, `/long`) | `README.md` "Explore the Full Site on `luke.mn`" links and quiz Easter egg |
| `src/pages/FaqPage.ts` | Linked anchor IDs (`#learning-to-code`, `#software-career`, `#communication-preferences`) | `README.md` "Pick Your Path" FAQ anchor links |
| `src/utils/short-links.ts` | Explicitly referenced short links (currently `luke.mn/strudel`) | `README.md` project table link |

### Owned Exclusively by `LukeSchlangen/LukeSchlangen` (Do NOT Duplicate Into `luke.mn`)

- GitHub-native project showcase (`luke.mn`, `derby-day`, `strudel-shaper`, etc.)
- Interactive "Pick Your Path" `<details>` explorer
- Interactive "60-Second Builder Challenge" mini-quiz
- `luke.mn` URL-mode launcher
- Lightweight vector hero banners (`assets/banner-light.svg`, `assets/banner-dark.svg`)

### Do NOT Duplicate From `luke.mn`

- No fake `luke.mn` emoji navbar chrome
- No static `1st Person | 3rd Person · Short | Medium | Long` switcher bars
- No overlapping short/medium/long bio copies
- No raw `short-links.ts` redirect dumps
- No full FAQ prose — link visitors to `https://www.luke.mn` instead

## GitHub Flavored Markdown & Asset Constraints

- GitHub strips `<script>`, `<style>`, `<iframe>`, `class`, and inline `style` attributes from `README.md`; stick to standard GFM and GitHub-supported HTML tags.
- Always keep a **blank line after `</summary>`** inside `<details>` blocks so GitHub parses Markdown inside collapsible sections.
- Use `<picture>` with `<source media="(prefers-color-scheme: dark)">` and `<source media="(prefers-color-scheme: light)">` so visuals track GitHub's own light/dark theme toggle.
- Keep repo-hosted SVGs in `assets/` lightweight pure-vector XML using system/web-safe font stacks only (no external font `@import`s or external `<image>` URLs, which browsers block inside SVG-in-`<img>`).
- Reference the transparent PNG headshot hosted on `https://www.luke.mn/headshots/luke-schlangen-headshot-grey-sweater-no-background.png` (or current `HEADSHOTS.standard.src` from `luke.mn`'s `src/components/ProfileImage.ts`) instead of copying large raster binaries into this repo. Do **not** use the `12000x1000` `*-banner.jpg` images.

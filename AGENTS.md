# AGENTS.md

Instructions for AI coding agents working on `LukeSchlangen/LukeSchlangen`.

## Purpose & Visibility

This special repository powers the GitHub profile README rendered at [`https://github.com/LukeSchlangen`](https://github.com/LukeSchlangen).

- It **must remain public** for GitHub to display `README.md` on the profile page.
- It is intentionally **minimal** — just Luke's verbatim first-person long bio and primary link badges (`luke.mn`, YouTube, LinkedIn), referring visitors to [`https://www.luke.mn`](https://www.luke.mn) for everything else.

## Connected Repository Contract (`LukeSchlangen/luke.mn` is Source of Truth)

[`LukeSchlangen/luke.mn`](https://github.com/LukeSchlangen/luke.mn) ([`https://www.luke.mn`](https://www.luke.mn)) is the **single source of truth** for Luke Schlangen's bio and social links. `README.md` here is generated from `LukeSchlangen/luke.mn`'s `src/data/profile.ts` by running `pnpm profile:sync` in that repo.

- **Local-only rule:** Do **not** fetch, clone, or run `gh api` calls against `LukeSchlangen/luke.mn` automatically. Check `../luke.mn/AGENTS.md` when both repos are mounted locally.
- **Mandatory reverse-direction rule:** If asked to update Luke's bio, role, employer, focus areas, core tools, featured talks/series, Code Championship details, or social links while working in this repo, **NEVER edit `README.md` in isolation**.
  - If `../luke.mn` **is** mounted locally: edit `../luke.mn/src/data/profile.ts` first, run `pnpm profile:sync`, `pnpm profile:check`, `pnpm typecheck`, `pnpm lint`, and `pnpm test` in `../luke.mn`, and deliver changes together across both repos.
  - If `../luke.mn` is **not** mounted locally: refuse to edit `README.md` in isolation; warn the user explicitly, provide the exact proposed patch for `LukeSchlangen/luke.mn` (`src/data/profile.ts`), and ask them to apply it in `luke.mn` and run `pnpm profile:sync`.
- **Paired delivery:** Open linked companion PRs across both repos so they merge together without drift, **or** commit and push both repos in the same task when direct pushes to `main` are explicitly requested.
- **GitHub sidebar bio:** Whenever Luke's role, employer, or core tagline changes materially, remind the user to update the 160-character GitHub profile sidebar bio at `https://github.com/settings/profile` and confirm the Website field points to `https://www.luke.mn`.

## Content Ownership Boundaries

### Generated From `LukeSchlangen/luke.mn`

| Source in `LukeSchlangen/luke.mn` | What stays synced | Target here |
| --- | --- | --- |
| `src/data/profile.ts` (rendered by `src/components/Bio.ts` & `src/components/SocialIconBar.ts`) | Verbatim first-person long bio (role, employer, focus, core tools, philosophy, flagship content, background, Code Championship) and canonical link badges (`luke.mn`, `YouTube`, `LinkedIn`) | Generated `README.md` via `pnpm profile:sync` |

### Keep `README.md` Minimal (Do NOT Add Extra Sections)

- Do **not** add hero banners/SVGs, duplicate headshots, project tables, collapsible `<details>` explorers, quizzes, site-route directories, or footer chrome.
- Do **not** duplicate fake `luke.mn` emoji navbars, bio-mode switchers (`1st Person | 3rd Person · Short | Medium | Long`), overlapping bio copies, raw `short-links.ts` dumps, or full FAQ prose — link visitors to `https://www.luke.mn` instead.

## GitHub Flavored Markdown Constraints

- GitHub strips `<script>`, `<style>`, `<iframe>`, `class`, and inline `style` attributes from `README.md`; stick to standard GFM and GitHub-supported HTML tags.

# AGENTS.md

Instructions for AI coding agents working on `LukeSchlangen/LukeSchlangen`.

## Purpose & Visibility

This special repository powers the GitHub profile README rendered at [`https://github.com/LukeSchlangen`](https://github.com/LukeSchlangen).

- It **must remain public** for GitHub to display `README.md` on the profile page.
- It is intentionally **minimal** — just Luke's short intro bio and primary link badges (`luke.mn`, YouTube, LinkedIn), referring visitors to [`https://www.luke.mn`](https://www.luke.mn) for everything else.

## Connected Repository Contract (`LukeSchlangen/luke.mn` is Source of Truth)

[`LukeSchlangen/luke.mn`](https://github.com/LukeSchlangen/luke.mn) ([`https://www.luke.mn`](https://www.luke.mn)) is the **single source of truth** for Luke Schlangen's bio and social links. Read its companion instructions at [`LukeSchlangen/luke.mn/AGENTS.md`](https://github.com/LukeSchlangen/luke.mn/blob/main/AGENTS.md) (check `../luke.mn/AGENTS.md` first if mounted locally; otherwise inspect via `gh`).

**Mandatory reverse-direction rule:** If asked to update Luke's bio, role, employer, focus areas, core tools, featured talks/series, Code Championship details, or social links while working in this repo, **NEVER edit this repo in isolation**. Update `LukeSchlangen/luke.mn` **first** as the single source of truth, and update `LukeSchlangen/LukeSchlangen` in the same workflow so both stay aligned.

- **No silent skips:** If `LukeSchlangen/luke.mn` is neither locally mounted nor writable via `gh`, warn the user explicitly, provide the exact proposed changes for `LukeSchlangen/luke.mn`, and ask them to attach or update that repository so the source of truth does not fall behind.
- **Paired delivery:** Open linked companion PRs across both repos so they merge together without drift, **or** commit and push both repos in the same task when direct pushes to `main` are explicitly requested.
- **GitHub sidebar bio:** Whenever Luke's role, employer, or core tagline changes materially, remind the user to update the 160-character GitHub profile sidebar bio at `https://github.com/settings/profile` and confirm the Website field points to `https://www.luke.mn`.

## Content Ownership Boundaries

### Synced From `LukeSchlangen/luke.mn`

| Source in `LukeSchlangen/luke.mn` | What stays synced | Target here |
| --- | --- | --- |
| `src/components/Bio.ts` | Role, employer, focus (`builders`), core tools (`Google AI Studio`, `Firebase`, `Cloud Run`), philosophy (`learning follows excitement`), flagship content (*The Agent Factory*, hands-on labs, conference talks), background, Code Championship | `README.md` intro bio paragraphs |
| `src/components/SocialIconBar.ts` | Canonical external social URLs (`YouTube`, `LinkedIn`) | `README.md` primary link badges (`YouTube`, `LinkedIn`) |

### Keep `README.md` Minimal (Do NOT Add Extra Sections)

- Do **not** add hero banners/SVGs, duplicate headshots, project tables, collapsible `<details>` explorers, quizzes, site-route directories, or footer chrome.
- Do **not** duplicate fake `luke.mn` emoji navbars, bio-mode switchers (`1st Person | 3rd Person · Short | Medium | Long`), overlapping bio copies, raw `short-links.ts` dumps, or full FAQ prose — link visitors to `https://www.luke.mn` instead.

## GitHub Flavored Markdown Constraints

- GitHub strips `<script>`, `<style>`, `<iframe>`, `class`, and inline `style` attributes from `README.md`; stick to standard GFM and GitHub-supported HTML tags.

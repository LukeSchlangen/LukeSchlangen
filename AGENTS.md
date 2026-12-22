# AGENTS.md

Instructions for AI coding agents working on `LukeSchlangen/LukeSchlangen`.

## Purpose & Visibility

This special repository powers the profile README rendered at `https://github.com/LukeSchlangen`. It **must remain public** for GitHub to display `README.md` on the profile page.

## Source of Truth

[`LukeSchlangen/luke.mn`](https://github.com/LukeSchlangen/luke.mn) (`https://www.luke.mn`) is the single source of truth for all bio text, links, headshots, navigation deep links, and disclaimer copy.

- Do **not** update profile copy here without keeping `LukeSchlangen/luke.mn` in sync.
- See `AGENTS.md` in `LukeSchlangen/luke.mn` for the exact file-to-section mapping rules and PR workflow (always open matching PRs across both repos when syncing changes so they merge together without drift).
- If Luke's role, employer, or core tagline changes materially, remind the user to also update the 160-character GitHub profile sidebar bio at `https://github.com/settings/profile`.

## GitHub Flavored Markdown Constraints

- GitHub strips `<script>`, `<style>`, and `<iframe>` from profile READMEs; stick to standard GFM and GitHub-supported HTML tags.
- Always keep a **blank line after `</summary>`** inside `<details>` blocks so GitHub parses Markdown inside collapsible sections.
- Reference the transparent PNG headshot hosted on `https://www.luke.mn/headshots/luke-schlangen-headshot-grey-sweater-no-background.png` (or the current `HEADSHOTS.standard.src` from `luke.mn`'s `src/components/ProfileImage.ts`) so it works in both light and dark mode without duplicating large binaries in this repo. Do **not** use the `12000x1000` `*-banner.jpg` images.

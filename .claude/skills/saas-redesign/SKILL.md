---
name: saas-redesign
description: Redesign this app's Vue 3 client into a modern SaaS interface with a left vertical sidebar instead of the top nav bar, shared design tokens, consistent spacing and a responsive layout. Use this skill when asked to restyle the app shell, move navigation to a sidebar, or give the UI a polished professional look.
---

# SaaS Redesign (Sidebar Layout + Design Tokens)

Redesign the shell of the client in `client/` and introduce shared design tokens. This skill changes layout and styling only. Never touch `server/`, `client/src/api.js`, data files, or view logic.

## Rules to Honor

- **Delegate every `.vue` create/modify to the `vue-expert` subagent** (mandatory rule in root `CLAUDE.md`). Give it the relevant section of this skill as its brief.
- **No emojis in the UI.** Use inline SVG icons only. Do not add an icon library or any other dependency.
- **Palette stays slate/gray**: `#0f172a`, `#64748b`, `#e2e8f0`, with green/blue/yellow/red for status.
- Use CSS Grid for layouts, spacing on a 4px/8px grid, semantic HTML.
- Comment any non-obvious logic change (project rule).
- The repo is public: no credentials, internal hostnames or registry URLs in any file.

## Current State (verify before editing)

- `client/src/App.vue`: `<header class="top-nav">` (sticky, 70px) contains `.logo`, `.nav-tabs` (six `router-link`s: `/`, `/inventory`, `/orders`, `/spending`, `/demand`, `/reports`), `LanguageSwitcher`, `ProfileMenu`. `FilterBar` and `<main class="main-content">` follow it. One non-scoped `<style>` block holds all global styles with hardcoded hex values and no CSS variables.
- `FilterBar.vue` is `position: sticky; top: 70px` and has its own `max-width: 1600px` container.
- `LanguageSwitcher.vue` and `ProfileMenu.vue` dropdowns open downward, right-aligned.
- No `@media` queries exist anywhere in `client/src`.
- The Reports nav label is hardcoded instead of using `t('nav.reports')`.

Re-read these files first; line numbers may have drifted.

## Step 1: Design Tokens

In the global `<style>` of `App.vue`, add a `:root` block with CSS custom properties, then replace hardcoded values in the shared classes (`.card`, `.stat-card`, `.table-container`, `table`, `.badge*`, `.page-header`, `.loading`, `.error`).

Token groups:
- **Colors**: page background `#f8fafc`, surface `#ffffff`, text `#1e293b`, heading `#0f172a`, muted `#64748b`, border `#e2e8f0`, primary `#2563eb`, primary-soft `#eff6ff`, hover `#f1f5f9`, plus status colors.
- **Spacing**: `--space-1` 4px, `--space-2` 8px, `--space-3` 12px, `--space-4` 16px, `--space-6` 24px, `--space-8` 32px.
- **Radius**: 6px (controls, badges), 10px (cards).
- **Shadows**: one subtle card shadow, one raised shadow for dropdowns.
- **Layout**: `--sidebar-width: 240px`, content gutter, font stack (keep Inter first).

Keep existing visual values; the goal is naming and consistency, not a new palette.

## Step 2: Sidebar Shell (`App.vue`)

1. Replace `<header class="top-nav">` with `<aside class="sidebar">`:
   - Top: logo title and subtitle (`t('nav.companyName')`, `t('nav.subtitle')`).
   - Middle: `<nav>` with the same six `router-link`s as a vertical list, each with a small inline SVG icon and the translated label.
   - Bottom: `LanguageSwitcher` and `ProfileMenu`, keeping their `@show-profile-details` and `@show-tasks` handlers.
2. Make `.app` a two-column CSS Grid: `var(--sidebar-width) 1fr`. The sidebar is `position: sticky; top: 0; height: 100vh` with its own scroll if needed. The content column scrolls normally.
3. Place `FilterBar` and `<main class="main-content">` inside the content column. Drop the centered `max-width: 1600px; margin: 0 auto` pattern or keep a max-width inside the column, but use one consistent gutter from the tokens.
4. Active link style: filled `--primary-soft` background, primary text, and a left accent bar. Remove the horizontal `::after` underline and the `.nav-container > ...` child selectors.
5. Replace the hardcoded "Reports" label with `t('nav.reports')` and add `nav.reports` to `client/src/locales/en.js` and `client/src/locales/ja.js`.
6. Leave the `ProfileDetailsModal` and `TasksModal` mounts and the task logic in `setup()` unchanged.

## Step 3: Coupled Components

- `FilterBar.vue`: change sticky offset from `top: 70px` to `top: 0`, and remove its own `max-width` / horizontal padding so it aligns with the content gutter. Keep `z-index` below modals (1000+).
- `LanguageSwitcher.vue` and `ProfileMenu.vue`: reposition dropdowns so they are fully visible from the sidebar footer. Open upward (`bottom: calc(100% + 0.5rem); left: 0`) and cap width to the viewport (ProfileMenu uses `min-width: 280px`; it must not overflow on small screens).

## Step 4: Responsive Behavior

Add the app's first media queries:
- At `max-width: 768px`: sidebar becomes an off-canvas drawer (fixed, translated off-screen), opened by a menu button in a slim top bar, with a backdrop and close on route change. Content column takes the full width.
- Stat grids and tables must still work: tables keep horizontal scroll inside `.table-container`.
- Respect `prefers-reduced-motion` for the drawer transition.

Drawer open state is a local `ref` in `App.vue`; comment why route changes close it.

## Step 5: Consistency Pass (Shared Styles Only)

Normalize page padding, `.page-header`, card padding and grid gaps through the tokens. Do **not** rewrite the per-view scoped styles. Instead, list in the final report the known duplicates as follow-ups:
- `Inventory.vue`: `.page-header`, `.card-header`, `.card-title`
- `Reports.vue`: `.card`, `.card-header`, `.card-title`, `.stat-card`, `.badge*`
- `Dashboard.vue`: `.page-header`

## Step 6: Verify (required)

1. Start servers with the `/start` command.
2. Use the Playwright MCP tools (`mcp__playwright__*`) against `http://localhost:3000`.
3. Visit all six routes at desktop width (1440px) and mobile width (about 400px).
4. Check: sidebar renders, active link highlights on each route, language and profile dropdowns are fully visible, filter bar stays sticky and aligned, drawer opens/closes on mobile, modals still cover the whole screen, no console errors.
5. Take before/after screenshots of Dashboard and one table view.
6. Run `git status` and confirm only intended files changed, with no new dependencies.

## Final Report

Summarize files changed, what was verified, and the follow-up list from Step 5.

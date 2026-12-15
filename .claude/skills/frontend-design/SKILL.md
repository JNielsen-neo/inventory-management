---
name: frontend-design
description: Redesign a Vue 3 app's layout into a modern SaaS interface with a left vertical sidebar instead of a top nav bar, consistent spacing tokens and clean card layouts. Use when asked to redesign, restyle or modernize a Vue UI, or to move navigation from a top bar to a sidebar.
---

# Frontend Design: SaaS Sidebar Redesign

This skill restructures a Vue 3 app's layout. It moves navigation into a left sidebar, sets one spacing and style system, and fixes everything that depended on the old top bar. It does not invent a new brand identity. Keep the app's existing colors and fonts unless the user asks otherwise.

## When to use

- "Redesign this into a modern SaaS interface"
- "Move the navigation to a sidebar"
- "Make the spacing and cards consistent"

Do not use it for a new product with no existing UI. That needs a design brief, not a restructure.

## Process

Work in this order. Report after each step so the user can follow.

1. **Survey.** Read the layout shell (usually `App.vue`), the router file, and the global styles. Search for things tied to the old top bar (see the coupling checklist below).
2. **Ask.** Use AskUserQuestion for anything the user has not decided: sidebar color (light or dark), small-screen behavior (slide-out or collapsible icons), and where the top bar's extra items go (language switcher, profile menu, filters). Do not assume.
3. **Tokens.** Add one block of CSS custom properties to the root stylesheet.
4. **Shell.** Build the sidebar and the two-column layout.
5. **Pages.** Move shared styles (cards, tables, badges) onto the tokens, then check every page and fix only what breaks or clashes.
6. **Verify.** Screenshot every route at desktop and phone width. See Verification.

## Design tokens

Define these once in the root stylesheet. Pages use `var(--space-4)`, never raw numbers.

```css
:root {
  /* Spacing scale: 4, 8, 12, 16, 24, 32 px */
  --space-1: 0.25rem;
  --space-2: 0.5rem;
  --space-3: 0.75rem;
  --space-4: 1rem;
  --space-6: 1.5rem;
  --space-8: 2rem;

  /* Two radii only */
  --radius-control: 6px;
  --radius-card: 10px;

  /* One resting shadow, one raised shadow */
  --shadow-card: 0 1px 2px rgba(15, 23, 42, 0.06);
  --shadow-raised: 0 4px 12px rgba(15, 23, 42, 0.08);

  /* Reuse the app's existing palette. These values are the slate set. */
  --color-ink: #0f172a;
  --color-text: #334155;
  --color-muted: #64748b;
  --color-border: #e2e8f0;
  --color-surface: #ffffff;
  --color-bg: #f8fafc;
  --color-accent: #2563eb;
  --color-accent-soft: #eff6ff;

  --sidebar-width: 240px;
}
```

Rules:
- Read the app's existing colors first and copy them into the tokens. Do not replace a palette the app already has.
- Cards use `--radius-card`, a 1px `--color-border` border and `--shadow-card`. Buttons and inputs use `--radius-control`.
- Padding inside a card is `--space-6`. Gaps between cards are `--space-4` or `--space-6`. Pick one per layout and keep it.
- Keep class names. Changing values on `.card`, `.stat-card` and `table` updates every page at once.

## Shell recipe

Layout: a two-column grid, sidebar on the left, content on the right.

```css
.app {
  display: grid;
  grid-template-columns: var(--sidebar-width) 1fr;
  min-height: 100vh;
}
.sidebar {
  position: sticky;
  top: 0;
  height: 100vh;
  display: flex;
  flex-direction: column;
  background: var(--color-surface);
  border-right: 1px solid var(--color-border);
}
```

Sidebar contents, top to bottom:
- **Brand** (company name and subtitle) with `--space-6` padding.
- **Nav list**, one `router-link` per page, each with an inline SVG icon and its label. Give the list `flex: 1` and `overflow-y: auto`.
- **Footer** pinned to the bottom, holding the items that lived in the top bar (language switcher, profile menu).

Nav item states:
- Default: `--color-muted` text, `--radius-control` corners.
- Hover: light gray background and `--color-ink` text.
- Active: `--color-accent-soft` background, `--color-accent` text and a 3px left bar. Replace any old underline.

Content column: keeps the page header and filters. A filter strip stays sticky at `top: 0` in the content column.

Small screens (under 768px):
- Hide the sidebar. Show a slim bar with a hamburger button and the brand name. This bar exists only at this width.
- The button toggles a slide-out drawer with a backdrop. A tap on the backdrop or on a nav link closes it.
- Give the drawer and backdrop a z-index above sticky elements and below modals.

Dropdowns in the footer must open upward and align left (`bottom: calc(100% + 0.5rem); left: 0`). A downward menu runs off the screen.

## Top-bar coupling checklist

Search for these before and after the change. Each one breaks silently when the top bar goes away.

- Sticky elements with a `top:` offset equal to the old nav height (for example `top: 70px`). They become `top: 0`.
- Rules for the old header: `.top-nav`, `.nav-container`, `.nav-tabs`, and any `::after` underline on the active link.
- Fixed heights such as `height: 70px` and the `.app` flex column.
- `max-width` on the content area and filter bar. The sidebar takes width, so check large and small screens again.
- Dropdowns written to open downward from the top-right corner.
- Modals with `position: fixed`. Check their z-index against the sidebar.
- Nav labels. If the app has translations, keep them going through the translation function. Add a key for any label that is hard-coded.
- Active-link logic. Keep the existing router check so the right item stays highlighted.

## Hard rules

- Icons are inline SVG. Do not add an icon package. Every new package needs the user's approval and a vetting check first.
- No emojis in the UI.
- Do not change the backend, the API client or shared data logic. This is a visual change.
- Follow the project's own CLAUDE.md. If it says Vue files must go to a specific agent, delegate to that agent.
- Do not commit unless the user asks.

## Verification

Run the app and check every route. Use the project's browser testing tool.

1. Screenshot each route at 1440px and 390px wide.
2. If the app has two or more languages, repeat in the longest one. Check that sidebar labels do not wrap badly.
3. Click every sidebar link. Confirm the correct item is highlighted.
4. Open each footer menu. Confirm it opens upward and stays on screen.
5. At 390px, open and close the drawer with the button, the backdrop and a nav link.
6. Scroll pages that have sticky elements. Confirm no gap or overlap at the top.
7. Open a modal. Confirm it sits above the sidebar.
8. Check the console for new errors, and check there is no horizontal scroll at any width.

## Worked example: inventory management app

The app this skill was written against (Vue 3, Vite, Vue Router, no UI library):
- Shell: `client/src/App.vue` holds the layout and the global styles for cards, tables and badges.
- Old top bar: `.top-nav`, `.nav-container` (70px high), `.nav-tabs`.
- Coupled items: `FilterBar.vue` sticky at `top: 70px`, `max-width: 1600px` in three places, a sticky element in `Spending.vue`, and two footer menus (`LanguageSwitcher.vue`, `ProfileMenu.vue`) that open downward.
- Labels: six pages (Overview, Inventory, Orders, Finance, Demand Forecast, Reports) through `t('nav.*')`. Reports was hard-coded and needed a key in `en.js` and `ja.js`.
- Result chosen: light sidebar, slide-out menu on phones, language switcher and profile menu in the sidebar footer, filter bar kept as a sticky strip over the content.

## Collapsible sidebar (optional follow-up)

Add this only when the user asks for it.

- **Toggle:** a chevron button at the top of the sidebar switches between full width (240px) and an icons-only strip (64px) by changing `--sidebar-width`. Add a short width transition and turn it off under `prefers-reduced-motion`.
- **Icons-only mode:** hide labels visually but keep them for screen readers. Show each label as a tooltip on hover and on keyboard focus, and set `aria-label`. Shrink the brand to a short mark and the footer items to an icon or avatar.
- **Automatic:** start collapsed on mid-size screens (768px to 1100px). Phones keep the slide-out drawer, which always shows full labels.
- **Remember:** save the choice in `localStorage` and let a saved choice win over the automatic rule. Guard against `localStorage` being unavailable.
- **Accessibility:** the toggle has `aria-expanded`, a label that changes with the state ("Collapse sidebar", "Expand sidebar") and visible keyboard focus. The active link stays clearly highlighted when collapsed.
- **Footer menus:** in the collapsed strip, open them to the right of the sidebar so the 64px width does not clip them.
- **Verify:** toggle, reload and confirm the choice sticks. Check every route collapsed, a width near 1000px, the phone drawer unchanged, tooltips on focus, and the longest language in the footer.

# Project instructions

## Project context

- This is the official website of the World of Warcraft Forever guild Misfit Company.
- The site is a static website hosted with GitHub Pages.
- The repository is `Misfit-Company/misfit-company.github.io`.
- The guild is a Dutch-speaking Belgian/Dutch WoW Forever Alliance guild with two progression teams.
- The site contains guild information, progression and raid structure, and raid tactics.
- The guild has two fixed 20-player progression teams (Team A and Team B), each organized into two 10-player subgroups.
- The guild has a casual raid group alongside the progression teams.
- Raid leaders manage their respective progression teams. The GM and officers retain overall responsibility for guild organization and decisions.

## Repository structure and implementation

- Pages are standalone `.html` files in the repository root. The current pages are `index.html`, `guild-information.html`, `progression.html`, `progression-structure.html`, `roster-composition.html`, `team-a.html`, `team-b.html`, `casual.html`, `raid-tactics.html`, `hyjal-summit.html`, `barrow-deeps.html`, and `onyxia.html`.
- Shared assets live in `assets/`: `assets/style.css` provides site styling, `assets/site.js` provides the small shared navigation behavior, and `assets/favicon.svg` is the favicon.
- Each existing HTML page links directly to `assets/style.css` and `assets/site.js`. `style.css`, `site.js`, and `favicon.svg` also exist in the root, but the current pages do not reference those root copies. Treat `assets/` as the live shared asset location and avoid creating more duplicate assets.
- There is no component or template system in the current HTML. Header, navigation, and footer markup are repeated in each page rather than generated from shared includes. Preserve that implementation unless a change is explicitly requested.
- The shared header has the MC brand link, a navigation menu for Home, Guild, Progression, Tactics, and Casual, and a mobile Menu button. `assets/site.js` toggles `.navlinks.open` and updates the button's `aria-expanded` value. It also marks the navigation link active by matching its filename with the current path.
- The shared footer is page-specific repeated HTML. It contains the guild name, a short page or site label, and a return link.
- `assets/style.css` defines the dark blue and charcoal surfaces, gold accents, Cinzel and Inter typography, shared layout patterns, and responsive breakpoints. It also includes styles for the raid boss guides.
- `_config.yml` contains the GitHub Pages/Jekyll site title and description. The README describes a static GitHub Pages deployment from the repository root; no build tooling is present in the current project files.

## Adding a page

- Add a standalone HTML file in the root, following the existing document structure and Dutch language declaration (`lang="nl"`). Include the viewport and description metadata, title, favicon, stylesheet, shared header/navigation, main content, footer, and `assets/site.js` reference.
- Use the existing page classes and shared styles before introducing new CSS. Add a page to the navigation consistently across existing pages only when the requested change calls for it; the navigation is currently repeated in every HTML file, with no central navigation component.
- Use relative links to the existing root-level HTML pages and the `assets/` directory. Check that the new page's filename is used consistently in links and that its current navigation item can be identified by `assets/site.js`.

## Design and responsive behavior

- Keep the established dark fantasy/guild look: dark blue and charcoal backgrounds and panels, restrained gold accents, and Cinzel/Inter typography.
- Reuse the current layout, cards, tables, callouts, page hero, article, and navigation styles where they fit. Keep navigation and content readable on desktop and mobile, consistent with the existing CSS breakpoints at 850px and 560px.
- Preserve the existing visual hierarchy and interaction patterns when adding or changing content.

## Raid tactics

- Hyjal Summit is a 13-boss, 20-player raid.
- Barrow Deeps is a 9-boss, 10-player raid.
- Onyxia's Lair is a 1-boss, 40-player raid.
- The existing tactics pages (`hyjal-summit.html`, `barrow-deeps.html`, and `onyxia.html`) are considered finished for now. Do not change their tactics or other existing page content without an explicit request.
- WoWF Guides (`https://wowfguides.com/`) is the primary source for tactical information. Preserve the existing source links and distinguish raid sizes when adding explicitly requested tactics material.

## Development agreements

- Reuse the existing CSS and JavaScript where possible; avoid unnecessary duplication.
- Preserve existing functionality, including the responsive menu and active navigation state.
- Do not modify existing pages unless asked. This includes the existing tactics pages, which are considered finished.
- For requested changes, check relevant local links, navigation consistency, and responsive behavior. Keep the scope to the requested work.
- Write website content primarily in Dutch unless explicitly requested otherwise.
- Keep content concise, clear, and consistent with the guild's communication style.
- Do not invent guild policies, player information, raid strategies, or progression details.
- When using external sources, preserve source links and summarize information in original wording.
- Do not commit or push changes unless explicitly requested.
- Prefer small, focused changes over broad rewrites.
- Explain which files were changed and why.
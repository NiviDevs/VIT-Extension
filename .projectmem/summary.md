# projectmem - VIT-Extension

_Last updated: 2026-10-29_

## Project purpose
VTop+ is a powerful, open-source browser extension designed to enhance the VTOP experience for VIT students. It revamps the interface, adds missing features, and provides a customizable, modern, and dark-mode-ready environment.

## Recent issues
- [DONE] #0004 Navbar mega-menu entries remain cramped, square, and clipped in screenshot. Identify VTOP menu markup before adding scoped spacing, rounding, wrapping, and theme-aware hover styles. [html/content.css:1] -> Navbar and dropdown styles now add spacing, rounded menus/entries, wrapped navigation labels, column gutters, and warm Gruvbox hover/focus states. Original data-url links, handlers, and Bootstrap positioning remain intact. node --check js/navbar.js, both browser builds, and git diff --check pass. Authenticated menu appearance remains unverified; public VTOP HTML returns 403. [html/content.css:67] (fixed)
  - Partial attempt: Style existing data-url navigation anchors and Bootstrap dropdowns with wrapped labels, 8px rounded entries, 12px rounded menus, column gutters, and Gruvbox hover/focus colors. Add navbar breathing room without replacing handlers or menu positioning. [html/content.css:67]
- [DONE] #0003 VTOP boxes, navigation buttons, and dense tables need consistent padding and rounded corners; user screenshot shows cramped dashboard and square controls. [js/dashboard.js:29] -> Added html/content.css to both browser manifests: 14px card/panel corners, padded headers/bodies/table cells, 8px rounded buttons/form controls, and compact mobile spacing. Preserves Gruvbox colors and reserves space for select arrows and alert close controls. Both builds and git diff --check pass; live browser appearance unverified. [html/content.css:1] (fixed)
  - Partial attempt: Add shared manifest-loaded html/content.css with padded/rounded cards, panels, controls, dashboard table cells, and smaller mobile spacing. Use specific selectors to override existing dashboard rules without changing Gruvbox colors. [html/content.css:1]
- [DONE] #0002 Dark mode feels electric; replace shared neutral/cool dark palette with warm Gruvbox Soft colors while keeping light mode unchanged. [js/navbar.js:11] -> Shared dark mode now uses Gruvbox Soft: #32302f page, #3c3836/#504945 surfaces, #ebdbb2/#d5c4a1 text, warm borders, amber accents, and muted timetable badges. Only js/navbar.js changed; light mode unchanged. Both builds, JavaScript syntax, and git diff --check pass. No browser tests run. [js/navbar.js:11] (fixed)
  - Partial attempt: Replace shared DarkReader dark palette with Gruvbox Soft (#32302f background, #ebdbb2 text), warm raised surfaces, muted amber links/focus, and muted timetable badges. Limit edits to applyDarkMode in js/navbar.js. [js/navbar.js:11]
- [DONE] #0001 Investigate Firefox portability, dark mode palette, and upstream issue PDGamerSG/VIT-Extension#2. -> Both browser builds and changed-JavaScript syntax checks pass; git diff --check passes. Removed missing weights.json resource, retained page navigation handlers, fixed source-tab message routing, shared neutral dark mode, and added semester/year filtering for upstream #2. Live VTOP and Firefox interaction remain unverified; user requested no testing work. [js/course_page.js:188] (fixed)
  - Partial attempt: Reuse Firefox background support; route webRequest messages to their source tab with callback-compatible messaging. Preserve original sidebar handlers, share neutral DarkReader CSS, and add semester/year course groups. [service_worker/background.js:23]
- [DONE] #legacy_ed03 Legacy issue: fix: More Pins dropdown items losing onclick due to vtop-navbar target search -> fix: More Pins dropdown items losing onclick due to vtop-navbar target search (fixed)
- [DONE] #legacy_cd8f Legacy issue: bug fixes and new version 1.1 -> bug fixes and new version 1.1 (fixed)
- [DONE] #legacy_c393 Legacy issue: Everything is fixed but more featurs will be added soon -> Everything is fixed but more featurs will be added soon (fixed)
- [DONE] #legacy_ad41 Legacy issue: refactor(course): remove pin teacher, add hide details toggle, fix download naming -> refactor(course): remove pin teacher, add hide details toggle, fix download naming (fixed)
- [DONE] #legacy_8f17 Legacy issue: fix: add type=button to tab buttons to prevent form submission -> fix: add type=button to tab buttons to prevent form submission (fixed)
- [DONE] #legacy_8ab5 Legacy issue: fix: remove duplicate 'Exam Schedule' title, fix grey overflow outside rounded border -> fix: remove duplicate 'Exam Schedule' title, fix grey overflow outside rounded border (fixed)
- ...and 9 older fixed issues not shown (`pjm search`, or `get_issue(issue_id)` via MCP)

## Decisions
- Reuse existing browser manifests and build.js. Keep Chrome support, share a neutral dark palette across campuses, and derive semester/year filters from course metadata for issue #2.

## Notes
- Added the readme file
- UX: table exam schedule, neutral dark mode, remove logo, filter tabs
- feat: VIT logo click navigates to home page
- Added new features
- Added support for firefox
- gotcha: Firefox uses manifest.firefox.json and a background script. Captcha weights live in js/captcha/bitmaps.js; js/captcha/weights.json does not exist. Install temporary builds from dist/firefox/manifest.json via about:debugging. [manifest.firefox.json:1]
- Committed the seven reviewed files as a498a577d0b419be393c1101f6fd04ff2f82bc59, pushed feat/firefox-dark-mode-issue-2 to NiviDevs/VIT-Extension, and opened https://github.com/PDGamerSG/VIT-Extension/pull/3 against main with Fixes #2. Verified PR contains exactly seven planned files. Left .gitignore, .codegraph/, and .projectmem/ uncommitted. Reused prior successful build/syntax/diff checks; ran no additional tests. Live VTOP and Firefox interaction remain unverified.
- Committed UI changes as 450f9aa (Gruvbox Soft, shared spacing, navbar/dropdown styling) and pushed feat/firefox-dark-mode-issue-2 to origin, updating upstream PR #3. Local HEAD matches upstream tracking ref. Left .gitignore, .codegraph/, and .projectmem/ uncommitted.

## Key files
- `html/options.html`
- `html/popup_old.html`
- `js/attendance copy.js`
- `js/captcha/captchaparser.js`
- `js/course_page.js`
- `js/exam_schedule.js`
- `js/navbar copy.js`
- `js/navbarcc.js`
- `service_worker/0background.js`
- `service_worker/background.js`
- `README.md`
- `assets/img/logo.png`
- `assets/img/logo_transparent.png`
- `assets/img/logo_transparent_enlarge.png`
- `html/popup.html`
- `js/dashboard.js`
- `js/navbar.js`
- `js/popup.js`
- `manifest.json`
- `CHANGELOG.md`

## Open questions
- None logged yet.

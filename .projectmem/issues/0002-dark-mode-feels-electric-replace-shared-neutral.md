# #0002 Dark mode feels electric; replace shared neutral/cool dark palette with warm Gruvbox Soft colors while keeping light mode unchanged.

- 2026-10-29T17:01:03Z `issue`: Dark mode feels electric; replace shared neutral/cool dark palette with warm Gruvbox Soft colors while keeping light mode unchanged. [js/navbar.js:11]
- 2026-10-29T17:01:48Z `attempt`: Replace shared DarkReader dark palette with Gruvbox Soft (#32302f background, #ebdbb2 text), warm raised surfaces, muted amber links/focus, and muted timetable badges. Limit edits to applyDarkMode in js/navbar.js. [js/navbar.js:11] (partial)
- 2026-10-29T17:02:15Z `fix`: Shared dark mode now uses Gruvbox Soft: #32302f page, #3c3836/#504945 surfaces, #ebdbb2/#d5c4a1 text, warm borders, amber accents, and muted timetable badges. Only js/navbar.js changed; light mode unchanged. Both builds, JavaScript syntax, and git diff --check pass. No browser tests run. [js/navbar.js:11]

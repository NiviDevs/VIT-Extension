# #0001 Investigate Firefox portability, dark mode palette, and upstream issue PDGamerSG/VIT-Extension#2.

- 2026-10-29T16:39:38Z `issue`: Investigate Firefox portability, dark mode palette, and upstream issue PDGamerSG/VIT-Extension#2.
- 2026-10-29T16:44:27Z `attempt`: Reuse Firefox background support; route webRequest messages to their source tab with callback-compatible messaging. Preserve original sidebar handlers, share neutral DarkReader CSS, and add semester/year course groups. [service_worker/background.js:23] (partial)
- 2026-10-29T16:45:45Z `fix`: Both browser builds and changed-JavaScript syntax checks pass; git diff --check passes. Removed missing weights.json resource, retained page navigation handlers, fixed source-tab message routing, shared neutral dark mode, and added semester/year filtering for upstream #2. Live VTOP and Firefox interaction remain unverified; user requested no testing work. [js/course_page.js:188]

# Portal Art Room one-page site kit v1 (English, 2026-12-16)

Students type their project introduction into Excel → convert it to content.md → have pi build a one-page site → publish it to GitHub Pages with GitHub Desktop.

| File | For | Use |
|---|---|---|
| `one-page-form_EN.xlsx` | Students | The page content; the Example sheet shows how to fill it in |
| `xlsx-to-md_converter_EN.html` | Students | Double-click to open in a browser, drop in the xlsx, download content.md (needs internet) |
| `site-starter/` | Students | Copy into their own repository: `AGENTS.md` (rules for pi), `prompts.md`, `assets/` |
| `teacher-example/` | Teacher | Sample content.md and an index.html built by hand to the AGENTS.md rules, showing roughly what a result looks like |

Student guide (online): https://claude.ai/artifact/8A7E5oBj4d6dBus7hZBe8D
Converter (online): https://claude.ai/artifact/Ese8Ezr3wMBvi3FmKavCRa

## For the teacher

- Students sign in to a model provider in pi (`/login`, a subscription or an API key). Decide which account they use beforehand, and remind them never to put a key in the folder: the whole repository is public.
- The page is public. The form suggests showing only the last four digits of the student ID; adjust to your course rules.
- On a free GitHub account, only public repositories can use GitHub Pages.
- The sample index.html was written by hand to the AGENTS.md rules, not produced by pi; pi's design will differ each time.
- The QR code uses `qrcode-generator@1.4.4` (jsDelivr); fonts come from Google Fonts.
- The Chinese kit (`任意門藝廊_個人網頁教材_v1`) has the same structure; its converter also reads this English form, and vice versa.

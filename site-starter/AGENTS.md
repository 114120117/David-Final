# Instructions for the coding agent (AGENTS.md)

This folder holds one student's web page about their "Portal Art Room" project. The student will publish it to GitHub Pages with GitHub Desktop. Follow these rules.

## The task

Read `content.md` and build a one-page website, `index.html`, at the top level of this folder.

## Content rules

1. **Use only the text in `content.md`.** Do not invent projects, praise, numbers, awards, experience or anything else that is not in `content.md`. You may adjust layout and heading levels; do not change the meaning. If you spot a typo or something missing, tell the student instead of fixing it yourself.
2. The page must include:
   - The project title and the one-line pitch, at the top
   - Department, name and student ID
   - About my Portal Art Room: about the gallery, featured paintings (only if given), how to use (numbered, in order), recommended device (only if given)
   - The experience link: a prominent button (opens in a new tab), the full URL shown as text beside it, and a QR code for the same URL so others can scan it with a phone
   - A footer with the credits text exactly as written (URLs included)
3. The "Page settings" block at the end of `content.md` is **not shown on the page**. It only decides:
   - The page language (`<html lang>` and interface words)
   - The theme colour (use it as the main colour; keep all text easy to read)
   - The cover image (use it only if that file really exists in `assets/`, with alt text)

## Technical rules

- Build exactly one file, `index.html`, with its CSS and JavaScript inside. No frameworks, no build step, no `npm install`.
- Only these outside resources are allowed:
  - Fonts: Google Fonts (Inter for English; Noto Sans TC for Chinese)
  - QR code: `https://cdn.jsdelivr.net/npm/qrcode-generator@1.4.4/qrcode.js`
  - If the QR code fails to load, the button and URL text must still work.
- Mobile first: no sideways scrolling on a 360px-wide phone; buttons at least 44px tall.
- Text must contrast well with its background; every image needs alt text; the page needs a `<title>` (the project title) and a `<meta name="description">` (the one-line pitch).
- Links are relative paths or full https URLs; images go in `assets/`.

## Do not

- Delete or rename any file; edit `content.md` or `AGENTS.md`.
- Run `git` commands, push or publish. The student publishes with GitHub Desktop.
- Create files other than `index.html` and files in `assets/`, unless the student asks.

## When you finish

Tell the student in three to five sentences what you built, how to preview it (double-click `index.html` in Finder or File Explorer to open it in a browser), and whether anything in `content.md` looks missing or wrong.

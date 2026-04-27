# kavlar.

A vibe-coded React site built for Cursor / VS Code with Vite.

---

## Quick Start

```bash
# 1. Install dependencies
npm install

# 2. Start the dev server
npm run dev
```

Then open http://localhost:5173 in your browser.

---

## Project Structure

```
kavlar/
├── index.html                  # Entry HTML
├── vite.config.js              # Vite config
├── package.json
└── src/
    ├── main.jsx                # React root mount
    ├── App.jsx                 # Page router
    ├── global.css              # All animations, fonts, shared classes
    ├── components/
    │   └── PageShell.jsx       # Shared inner-page layout (header, corners, footer)
    └── pages/
        ├── HomePage.jsx        # Hero + Quotes + Nav sections
        ├── AboutPage.jsx       # Kavz & Lyra profiles
        └── ServicesPage.jsx    # 4 service cards
```

---

## TAN Gardenia Font

This project uses **TAN Gardenia** (by Tan Type), a commercial font.
It will fall back to Georgia until you activate it.

**Option A — Self-host:**
1. Purchase a license at https://tantype.com
2. Place `tan-gardenia.woff2` inside `/public/fonts/`
3. The `@font-face` in `src/global.css` already points there.

**Option B — Adobe Fonts / Typekit:**
1. Activate TAN Gardenia in your Creative Cloud account
2. Copy your Typekit `<link>` tag
3. Paste it into `index.html` inside `<head>`
4. Delete the `@font-face` block from `src/global.css`

---

## Build for Production

```bash
npm run build
```

Output goes to `/dist` — deploy to Vercel, Netlify, or any static host.

---

## Deploy to Vercel (fastest)

```bash
npm install -g vercel
vercel
```

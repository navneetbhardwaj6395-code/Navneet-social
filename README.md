# Echo — Social Studio 📣

> A team social media management dashboard with post ideation, kanban pipeline, publishing calendar, analytics, and a built-in customer feedback system.

---

## 🚀 Deploy in 3 steps (GitHub Pages)

1. **Create a new repository** on GitHub — name it anything, e.g. `echo-social-dashboard`
2. **Upload `index.html`** to the root of the repo
3. Go to **Settings → Pages → Source → Deploy from branch → `main` / `root`** → Save

Your dashboard will be live at:
```
https://<your-username>.github.io/<repo-name>/
```

---

## ⚡ Other free hosting options

| Platform | Instructions |
|----------|--------------|
| **Netlify Drop** | Go to [netlify.com/drop](https://netlify.com/drop) and drag `index.html` |
| **Vercel** | `npx vercel` in the folder, or import via the Vercel dashboard |
| **Surge.sh** | `npx surge` in the folder |

All options give you a permanent public HTTPS URL that works in every browser.

---

## 🖥 Open locally (optional)

Since the file uses CDN scripts, you need a simple local server — not `file://`:

```bash
# Python (built in — no install needed)
python3 -m http.server 3000
# then open http://localhost:3000

# Node (npx — no install needed)
npx serve .
# then open http://localhost:3000
```

---

## ✨ Features

### Dashboard views
| View | What it does |
|------|--------------|
| **Overview** | Today's context, scheduled posts, posts needing attention, recently published with metrics |
| **Pipeline** | Kanban board — move posts across Idea → Draft → Review → Scheduled → Published |
| **Calendar** | Month-view calendar with colour-coded posts by status |
| **Analytics** | Impressions trend, platform reach breakdown, best day to post, top performers |
| **Feedback** | Full customer feedback dashboard (see below) |

### Feedback system
- Floating "Give feedback" button always visible across all views
- "Feedback" button in the header
- Feedback form — star rating (1–5), what's working well, what could be better, free-text comment
- Feedback dashboard — summary stats, progress bar charts, filterable feed of all responses
- Feedback stored in localStorage

---

## 📦 Tech stack

- **React 18** (UMD via unpkg — no build step)
- **Recharts 2** (UMD via unpkg)
- **Babel Standalone** (JSX in-browser)
- **Google Fonts** — Fraunces, DM Sans, JetBrains Mono
- **localStorage** — feedback persistence

> No npm, no bundler, no config. Just one file.

---

## 📄 License

MIT — use it, fork it, ship it.

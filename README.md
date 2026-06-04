# Aita Deepthi — Portfolio

A sleek, dark-themed personal portfolio built with pure HTML, CSS, and JavaScript. No frameworks, no build tools — just upload and deploy.

## 🚀 Deploy on GitHub Pages (Step-by-Step)

### Step 1: Create a GitHub Repository
1. Go to [github.com](https://github.com) and log in.
2. Click the **+** icon → **New repository**.
3. Name it: `portfolio` (or `your-username.github.io` for a root domain).
4. Set it to **Public**.
5. Click **Create repository**.

### Step 2: Upload Files
**Option A — via GitHub Web UI (easiest):**
1. Open your new repo.
2. Click **Add file → Upload files**.
3. Drag & drop all 3 files: `index.html`, `style.css`, `script.js`.
4. Click **Commit changes**.

**Option B — via Git CLI:**
```bash
git init
git add .
git commit -m "Initial portfolio commit"
git branch -M main
git remote add origin https://github.com/YOUR_USERNAME/portfolio.git
git push -u origin main
```

### Step 3: Enable GitHub Pages
1. In your repo, go to **Settings → Pages**.
2. Under **Source**, select **Deploy from a branch**.
3. Choose **main** branch, **/ (root)** folder.
4. Click **Save**.

### Step 4: Access Your Live Site
Your portfolio will be live at:
```
https://YOUR_USERNAME.github.io/portfolio/
```
*(Takes ~1 minute to deploy after saving)*

---

## 📁 Project Structure
```
portfolio/
├── index.html    ← Main HTML structure
├── style.css     ← All styles & animations
├── script.js     ← Interactivity (cursor, scroll reveal, etc.)
└── README.md     ← This file
```

## ✏️ Customizing

| What to change | Where |
|---|---|
| Social links (GitHub, LinkedIn) | `index.html` — contact section `href=""` values |
| Project GitHub links | `index.html` — add `href` to project cards |
| Color accent (`#c8ff00`) | `style.css` — change `--accent` in `:root` |
| Profile photo | Add `<img>` tag in the about section |

## ✅ Features
- Custom animated cursor
- Scroll-triggered reveal animations
- Animated counters
- Floating tech tags
- Fully responsive (mobile-friendly)
- Zero dependencies — no npm, no build step
- Loads instantly

---

*Built with HTML · CSS · JavaScript*

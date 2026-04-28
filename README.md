# Solomon Galinski — Cybersecurity Portfolio

Personal portfolio site for Solomon Galinski, cybersecurity pathway student at the Cyber Academy of Excellence, Augusta GA.

🌐 **Live site:** `https://YOUR-USERNAME.github.io/portfolio`

---

## 🚀 How to publish on GitHub Pages

1. **Create a new GitHub repo** — go to [github.com/new](https://github.com/new), name it `portfolio`, set it to **Public**
2. **Upload your files** — drag and drop `index.html` and the `assets/` folder into the repo
3. **Enable GitHub Pages** — go to **Settings → Pages → Source → Deploy from branch → main / root**
4. Your site will be live at `https://YOUR-USERNAME.github.io/portfolio` within a minute or two

---

## 📁 Project structure

```
portfolio/
├── index.html          ← Main site (edit this file)
├── assets/
│   └── profile.jpg     ← Your profile photo (add this!)
└── README.md
```

---

## 🖼️ Adding your profile photo

1. Save a photo of yourself as **`assets/profile.jpg`** (square crop works best)
2. Open `index.html` and find this comment block near line 115:

```html
<!-- REPLACE THIS BLOCK with: <img src="assets/profile.jpg" alt="Solomon Galinski" /> -->
<div class="profile-photo-placeholder" ...>
  ...
</div>
```

3. Replace that entire `<div class="profile-photo-placeholder">` block with:

```html
<img src="assets/profile.jpg" alt="Solomon Galinski" />
```

4. Save and push to GitHub — your photo will appear in the hero section.

---

## ✏️ Common edits

| What to change | Where in `index.html` |
|---|---|
| Name / headline | `<h1>` tag, hero section |
| Bio paragraphs | `<div class="about-text">` |
| Certifications | `<div class="cert-row">` |
| Skills | `<div class="skills-grid">` |
| Projects | `<div class="projects-grid">` |
| Email / phone | Contact section links |
| Status bar text | `<div class="status-bar">` |

---

## 🎨 Colors

| Variable | Value | Used for |
|---|---|---|
| `--accent` | `#00d4aa` | Green highlight color |
| `--bg` | `#0a0c0f` | Page background |
| `--text` | `#e8eaf0` | Main text |
| `--muted` | `#6b7280` | Secondary text |

To change the accent color, find `:root` near the top of the `<style>` block and update `--accent`.

---

Built with plain HTML/CSS — no frameworks, no build tools needed.

<div align="center">

<img src="assets/vantomxdev-banner.png" alt="VANTOMxDev — Software Engineer and Product Builder" width="100%" />

<br/>

[![GitHub](https://img.shields.io/badge/GitHub-VANTOMxDev-111827?style=for-the-badge&logo=github)](https://github.com/VANTOMxDev)
[![Focus](https://img.shields.io/badge/Focus-Software%20Engineering-7c3aed?style=for-the-badge)](https://github.com/VANTOMxDev?tab=repositories)
[![Collaboration](https://img.shields.io/badge/Open%20to-Meaningful%20Collaboration-0891b2?style=for-the-badge)](https://github.com/VANTOMxDev)

<picture>
  <source media="(prefers-color-scheme: dark)" srcset="assets/vantom-dev-frame-dark.svg" />
  <source media="(prefers-color-scheme: light)" srcset="assets/vantom-dev-frame-light.svg" />
  <img src="assets/vantom-dev-frame-dark.svg" alt="𝚅𝙰𝙽𝚃𝙾𝙼-𝙳𝚎𝚟 — Building Ideas Into Software" width="72%" />
</picture>

### 🛠️ Profile Setup Guide · دليل إعداد صفحة البروفايل

**Building ideas into software.** · **أحوّل الأفكار إلى منتجات برمجية عملية.**

[Overview](#-overview--نظرة-عامة) · [Structure](#️-repository-structure--بنية-المستودع) · [Setup Steps](#-setup-steps--خطوات-الإعداد) · [Checklist](#-accuracy-checklist--قائمة-التحقق) · [Troubleshooting](#-troubleshooting--حل-المشاكل)

</div>

---

## 📖 Overview / نظرة عامة

This guide explains how the **VANTOMxDev** GitHub profile is structured, which
files it depends on, and how to update it safely.

يوضّح هذا الدليل بنية بروفايل **VANTOMxDev** على GitHub، والملفات التي يعتمد
عليها، وطريقة تحديثه بأمان من غير كسر الروابط أو الصور.

> **Note:** GitHub renders a profile README automatically only when the
> repository name exactly matches the account username. The profile content
> currently lives in the public repository
> [`VANTOM-Dev`](https://github.com/VANTOMxDev/VANTOM-Dev). To enable automatic
> rendering on the profile page, create a public repository named exactly
> `VANTOMxDev` and move `README.md` plus the `assets/` folder into it.

---

## 🗂️ Repository structure / بنية المستودع

```text
VANTOM-Dev/
├── README.md                          # Bilingual profile page
├── SETUP.md                           # This guide
└── assets/
    ├── vantomxdev-banner.png           # Profile banner
    ├── vantom-mark.svg                # Editable brand mark
    ├── vantom-dev-frame-dark.svg      # Name frame (dark theme)
    └── vantom-dev-frame-light.svg     # Name frame (light theme)
```

Keep the `assets/` folder beside `README.md`: every image path in the README
is relative, so moving a file without its assets breaks the rendering.

---

## 🚀 Setup steps / خطوات الإعداد

### 1. Sign in and open the repository

1. Sign in to GitHub as [`VANTOMxDev`](https://github.com/VANTOMxDev).
2. Open the [`VANTOM-Dev`](https://github.com/VANTOMxDev/VANTOM-Dev) repository.
3. Work on the default branch (`main`) unless you are testing a redesign —
   use a separate branch for experiments and merge only after previewing.

### 2. Update the profile files

Upload or edit the files while preserving their exact paths:

- `README.md`
- `SETUP.md`
- `assets/vantomxdev-banner.png`
- `assets/vantom-mark.svg`
- `assets/vantom-dev-frame-dark.svg`
- `assets/vantom-dev-frame-light.svg`

Commit with a clear message, for example:
`docs(profile): refresh featured projects`.

### 3. Set the avatar / brand mark

Use `assets/vantom-mark.svg` as the source artwork. GitHub avatars work best
as a square PNG/JPG, so export the SVG to a **512×512 PNG** before uploading
if GitHub does not accept the SVG directly.

### 4. Pin the featured projects

Open the profile page → **Customize your pins**, then pin the projects in the
same order they appear in the README:

| # | Project | Status |
|---|---------|--------|
| 1 | [Vidoza Web](https://github.com/VANTOMxDev/Vidoza-Web) | 🌐 Live — [vidoza-web.pages.dev](https://vidoza-web.pages.dev) |
| 2 | [StickerHub](https://github.com/VANTOMxDev/StickerHub) | 🗄️ Archived — source preserved, live site retired |
| 3 | [VocalTune](https://github.com/VANTOMxDev/VocalTune) | 🎙️ Android vocal processing |
| 4 | [MicDroid](https://github.com/VANTOMxDev/MicDroid) | 🎤 Android audio recorder |

Prefer pinning the projects that are currently most complete and demonstrable.

### 5. Preview before publishing

- Open the rendered `README.md` on GitHub and check both **dark** and
  **light** themes — the name frame switches automatically per theme.
- Verify every badge, image, and project link loads and points to
  `VANTOMxDev` (not an old username).
- Check the layout on mobile width: tables and the banner should not overflow.

---

## ✅ Accuracy checklist / قائمة التحقق

- [ ] Project descriptions and technology badges match the current source code.
- [ ] No manually typed follower, star, commit, or contribution counts —
      the stats cards are dynamic.
- [ ] Social, website, or email links are added only after confirming the
      exact public URLs.
- [ ] Archived projects are labelled as archived, with no dead live-site links.
- [ ] The MicDroid README describes MicDroid's actual implementation and
      status (it previously reused VocalTune copy).
- [ ] The Alhakea README contains verified setup, features, screenshots, and
      deployment details instead of a generic starter template.
- [ ] No secrets, tokens, passwords, or private keys anywhere in the repo.

---

## 📊 Dynamic stats / الإحصائيات الديناميكية

The README uses **GitHub Readme Stats** and **Streak Stats** public endpoints
with `username=VANTOMxDev`. These are third-party services, not GitHub-hosted
guarantees: if they rate-limit or go down, the cards may appear blank. Removing
those image lines does not affect the rest of the profile.

---

## 🔧 Troubleshooting / حل المشاكل

| Problem | Likely cause | Fix |
|---------|--------------|-----|
| Banner or frame image is broken | `assets/` moved or renamed | Restore the exact relative paths beside `README.md` |
| Stats cards are blank | Third-party endpoint rate-limited or down | Wait and recheck, or remove the card lines |
| Old username in a link | Link predates the rename to `VANTOMxDev` | Update it to `github.com/VANTOMxDev/...` |
| Profile README not shown on profile page | Repo name ≠ username | Create a public repo named exactly `VANTOMxDev` and move the files |
| Frame looks wrong in one theme | Only one frame SVG updated | Update both `vantom-dev-frame-dark.svg` and `vantom-dev-frame-light.svg` |

---

## 🔄 Maintenance / الصيانة

- Update the featured projects whenever a project ships, archives, or retires.
- Refresh the tech stack when tools change — keep it honest and current.
- Re-check external badges and stats endpoints every few months.
- Keep this guide in sync with the README structure it describes.

---

<div align="center">

**BUILD · ENGINEER · INNOVATE**

VANTOMxDev · Building Ideas Into Software 🐍

</div>

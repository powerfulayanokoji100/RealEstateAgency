# Expert Emark Residences – GitHub + Vercel deployment guide

Everything below is in the zip. It is a **static website** (HTML, CSS, JavaScript, one video, three photos).
There is nothing to install and no build step.

---

## 0. What you need

- A free GitHub account – https://github.com/signup
- A Vercel account – https://vercel.com/signup (choose **Continue with GitHub**)
- A computer with the unzipped project folder (a browser is enough; Git is optional)

> **Important – Vercel plans:** Vercel's free **Hobby** plan is restricted to personal, non-commercial use
> (see vercel.com/docs/limits/fair-use-guidelines). This is a real-estate business website, so the
> **Pro** plan is the correct plan for the client's live site. You can use Hobby to preview and test.
> If you want a free option for a business site, check the terms of other static hosts first.

---

## 1. Files in the project (check nothing is missing)

```
index.html
css/styles.css
js/hero.js
js/site.js
js/footer.js
assets/hero.mp4
assets/first-frame.jpg
assets/last-frame.jpg
assets/footer-balcony.jpg
favicon.svg
vercel.json
.gitignore            (optional – hidden on Mac; you can skip it)
README.md
DEPLOY-GUIDE.md       (this file – optional)
```

`index.html` must be at the **top level** of the repository, not inside another folder.

---

## 2. Create the GitHub repository

1. Sign in at github.com → click the **+** (top right) → **New repository**.
2. Repository name: `expert-emark` (any name works, lowercase, no spaces).
3. Choose **Private** (recommended for a client project) or Public.
4. Leave "Add a README", ".gitignore" and "license" **unchecked** (the project already has them).
5. Click **Create repository**.

---

## 3A. Add the files – easiest way (no Git needed)

1. Unzip `expert-emark-website.zip` on your computer.
2. On the new empty repository page click **uploading an existing file**.
3. Open the unzipped folder and select **everything inside it** (`index.html`, the `css`, `js`
   and `assets` folders, and the other files). Drag them all into the GitHub page.
   Use Chrome or Edge so folders can be dragged in.
4. Wait until every file shows as uploaded (the video is about 9 MB; GitHub's browser limit is 25 MB per file).
5. Scroll down, write a message such as `Initial website`, keep **Commit directly to the main branch**,
   click **Commit changes**.
6. Open the repository and confirm you can see `index.html` in the list at the top level.

## 3B. Add the files – with Git (command line)

Install Git from git-scm.com, then open a terminal **inside the unzipped folder**:

```bash
git init
git add .
git commit -m "Initial website"
git branch -M main
git remote add origin https://github.com/YOUR-USERNAME/expert-emark.git
git push -u origin main
```

Replace `YOUR-USERNAME` with your GitHub username. GitHub will ask you to sign in the first time.

---

## 4. Deploy on Vercel

1. Go to https://vercel.com/new (sign in with GitHub).
2. Click **Import** next to the `expert-emark` repository.
   If you don't see it: **Adjust GitHub App Permissions** → allow Vercel to access that repository.
3. Project settings screen:
   - **Framework Preset:** `Other`
   - **Root Directory:** `./` (leave as is)
   - **Build Command:** leave empty
   - **Output Directory:** leave empty
   - **Install Command:** leave empty
4. Click **Deploy**. After about 30 seconds you get a live link like `https://expert-emark.vercel.app`.
5. Open the link and test: scroll the hero (the video should follow your scroll), open the menu on a phone,
   try the budget slider, scroll to the footer.

From now on, **every change you commit to GitHub deploys automatically.**

---

## 5. Use your own domain (optional)

1. Vercel project → **Settings → Domains** → enter your domain (for example `expertemark.com`) → **Add**.
2. Vercel shows the exact DNS records to create. Add them at your domain registrar
   (typically an **A** record for the root domain and a **CNAME** record for `www`).
   Always copy the values Vercel shows on screen.
3. Wait a few minutes to a few hours. Vercel issues the HTTPS certificate automatically.

---

## 6. Update the website later

- **Change text or details:** on GitHub open the file (for example `index.html`) → pencil icon → edit → **Commit changes**.
- **Replace the video or photos:** open the `assets` folder → **Add file → Upload files** → upload a file with the
  **same name** → commit. Hard-refresh the site (Ctrl+Shift+R) to see it, because browsers cache assets for a week.
- Vercel rebuilds automatically within a minute.

---

## 7. Before you show it to the client

These are placeholders – search `index.html` for each and replace:

| Placeholder | Where |
|---|---|
| Prices ($1.2M, $2.6M, $4.9M), sizes, floors, completion year | Residences, stats, footer project card |
| Address "1 Harbour Street", phone "+1 (555) 010-0480", email "sales@expertemark.com", hours | Contact section, footer, mobile menu |
| Social links (`href="#"`) | Footer |
| Developer name "Expert Emark Group", tagline "residences" | Logo, footer |

**The viewing form does not send leads anywhere yet** – it only shows a thank-you message.
Connect it to a form service (Formspree, Web3Forms, or the client's CRM) before launch.

---

## 8. Troubleshooting

| Problem | Fix |
|---|---|
| Vercel shows **404: NOT_FOUND** | `index.html` is inside a sub-folder. Move it (and `css`, `js`, `assets`) to the repository root, or set **Settings → General → Root Directory** to that folder. |
| Page has no styling / video missing | The `css`, `js` or `assets` folders were not uploaded. Upload them again on GitHub, keeping the same folder names (case-sensitive). |
| Video does not follow the scroll | Hard-refresh. Check `assets/hero.mp4` exists and is about 9 MB. The video must be served over http(s), not opened by double-clicking `index.html`. |
| Fonts look different | Fonts load from Google Fonts; they need internet access and are not blocked by an ad-blocker. |
| Upload to GitHub fails for a file | Browser uploads allow files up to 25 MB and 100 files at a time. Upload folders in separate batches, or use method 3B. |
| Changes don't appear | Wait for the Vercel deployment to finish (Deployments tab), then hard-refresh (Ctrl+Shift+R). |
| Vercel warns about Hobby plan | Hobby is for non-commercial use only. Move the project to a Pro team for the client's live site. |

---

## 9. Run it on your own computer (optional)

```bash
python3 -m http.server 8000
```

Then open http://localhost:8000 (the hero video needs http, not `file://`).

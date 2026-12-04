# Expert Emark Residences – website

A static, scroll-driven real-estate landing page (no build step, no dependencies).

## Folder structure

```
index.html          ← page markup
css/styles.css      ← all styles
js/hero.js          ← scroll-scrubbed hero video, chapters, floor counter
js/site.js          ← header, menu, section reveal, budget slider, form message
js/footer.js        ← footer reveal + photo parallax
assets/hero.mp4     ← hero video (every frame is a keyframe so scrubbing is smooth)
assets/first-frame.jpg, last-frame.jpg  ← sharp stills shown at the start / end of the hero
assets/footer-balcony.jpg               ← footer background photo
favicon.svg
vercel.json         ← Vercel settings (clean URLs + asset caching)
```

## Upload to GitHub

1. Unzip the download.
2. Create a new repository on github.com (e.g. `expert-emark`).
3. Click **uploading an existing file**, drag **everything inside the unzipped folder**
   (so `index.html` sits at the repo root, not inside another folder), and commit.
   The video is about 9 MB, well under GitHub's 25 MB per-file limit for web uploads.

## Deploy on Vercel

1. Go to vercel.com → **Add New… → Project** → import the GitHub repository.
2. **Framework Preset:** `Other`. Leave Build Command and Output Directory empty. Root Directory: `./`.
3. Click **Deploy**. Every future commit to the repository redeploys automatically.

## Things to replace before launch

The brand name is "Expert Emark". These details are placeholders:
prices, sizes, floor details, address (1 Harbour Street), phone (+1 555 010 0480),
email (sales@expertemark.com), opening hours, and the social links (`href="#"` in the footer).
Search `index.html` for them.

**The viewing form does not send anywhere yet.** It only shows a thank-you message.
To receive leads, connect it to a form service (Formspree, Web3Forms, Netlify-style endpoint)
or a Vercel serverless function – send me the service you use and I will wire it up.

## Run locally

Open `index.html` through any local server (the hero video needs http, not file://):

```
python3 -m http.server 8000     # then open http://localhost:8000
```

Fonts (Bricolage Grotesque, Instrument Serif) load from Google Fonts, so the page needs internet access.

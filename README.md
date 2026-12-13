# Mahir Jawad — portfolio

Personal site for Md Mahir Jawad (Machine Learning Engineer, NLP researcher).
Live: https://mahirjawad.tech

Plain HTML, CSS and JavaScript — no framework and no build step. Vercel serves the folder as-is.

```
index.html               all page content
assets/css/styles.css    layout + light/dark theme tokens
assets/js/main.js        theme toggle, mobile menu, active nav, scroll reveal, copy email
assets/img/              portrait, social preview image, favicon
assets/Mahir_Jawad_CV.pdf  local copy of the CV (the buttons link to the Google Drive copy)
```

## Updating content

- Text lives directly in `index.html`, one `<section>` per nav item.
- The "View CV" buttons point to the Google Drive file. To change it, search `index.html` for `drive.google.com` and swap the link; also replace `assets/Mahir_Jawad_CV.pdf` so the local copy stays current.
- A new publication is a copy of an existing `<article class="card pub">` block inside the right year.

## Preview locally

```
python -m http.server 8000
```

then open http://localhost:8000.

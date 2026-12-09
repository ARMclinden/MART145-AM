# MART 145 Final Portfolio Checklist

Due **Friday, December 12 at 5:00 p.m.** Submit the GitHub Pages link.

Search the repo for `TODO` and `YOUR NAME` to find everything that still needs filling in.

## Structure

```
docs/                      <- GitHub Pages serves this folder
├── index.html             Portfolio home (req. 1)
├── projects.html          Projects + explanations (req. 2, 4c)
├── about.html             Optional About/Contact page (req. 3)
├── css/portfolio.css      Portfolio's external stylesheet (req. 4e)
├── images/                Portfolio's own images
├── five-page-site/        2a: 5-page website (fly fishing)
├── bootstrap-site/        2b: Bootstrap website
├── imagery/               2c: Imagery examples
└── something-new/         2d: New feature
```

## Requirements

- [ ] **1.** Home page welcomes visitors, is easy to navigate, and looks different from the project sites
- [ ] **2a.** 5-page website in its own folder, linked and explained
- [ ] **2b.** Bootstrap website in its own folder, linked and explained
- [ ] **2c.** Imagery examples, linked and explained
- [ ] **2d.** Something new, with the Projects page saying *what* is new
- [ ] **3.** Any extra pages (about, contact, resume) use the portfolio header/footer/stylesheet
- [ ] **4a.** Files and folders organized as shown in the slides
- [ ] **4b.** Hosted on GitHub in a public repo, with Pages turned on (Settings → Pages → `main` / `/docs`)
- [ ] **4c.** Each project explains what was required, how you met it, and what you learned
- [ ] **4d.** All images resized before upload. No `width`/`height` HTML sizing
- [ ] **4e.** All CSS in external stylesheets. No `style="..."` attributes
- [ ] **4f.** Pages pass https://validator.w3.org/
- [ ] **4g.** Link submitted by Dec 12, 5:00 p.m.

## Known issues in `five-page-site/` to fix

- [x] No `<!DOCTYPE html>`, `lang`, or `<meta charset>`, so it won't validate (4f). Added to all five pages, plus a viewport meta
- [x] The `<a href="index.html">Home</a>` links sit inside `<head>`; move them into `<body>` (4f). Now a `<nav>` at the top of `<body>`
- [ ] `images.html` uses `width="500"` on both images. Resize the files instead and remove the attribute (4d)
  - [x] `width="500"` removed from both `<img>` tags
  - [ ] **Still to do:** resize `images/fly_fisher.jpg` (1068×710) and `images/fly_tying.jpg` (709×595) to about 500px wide in an image editor. The stylesheet caps them at the page width until then
- [x] No external stylesheet yet. If you add styles, use `five-page-site/css/` (4e). Added `five-page-site/css/style.css` and linked it from every page
- [ ] Re-run all five pages through https://validator.w3.org/ to confirm (4f)

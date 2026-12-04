# Santosh Sav | Portfolio

Professional portfolio for Santosh Sav, Senior Software Developer.

## Website

https://santosh-sav.github.io/Portfolio/

## Design and content

A focused adaptation of Krish Sav’s portfolio, with a typed name introduction, responsive experience timeline, expandable role details, subtle scroll reveals, and reduced motion support. Experience is presented newest first without employment or graduation dates. Education and contact information follow the timeline.

The page uses semantic HTML, CSS, and JavaScript. Company logos are embedded so there are no missing asset paths on GitHub Pages. Fonts load from Google Fonts, with system fallbacks. The site does not use analytics, cookies, account sign-in, or a build process.

## Local preview

```sh
python3 -m http.server 4174
```

Open http://localhost:4174.

## Deployment

In repository Settings > Pages, select **Deploy from a branch**, then **main** and **/(root)**. Save. GitHub Pages publishes `index.html` directly.

## Editing

Update the semantic content, inline stylesheet, and final script in `index.html`. Role details use native `details` and `summary` elements and remain usable without JavaScript.

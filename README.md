# lovethislife — software engineering portfolio

A static portfolio site: full stack web & SaaS, mobile, ecommerce, AI automation, server & data, IoT.

## Run locally

```bash
python3 -m http.server 3000
```

Open http://localhost:3000

## Build

CSS and JS are written in parts and concatenated (no npm needed):

```bash
./build.sh   # css/parts/*.css → css/styles.css, js/parts/*.js → js/main.js
```

## Deploy

Any static host works (Vercel, Netlify, GitHub Pages). On Vercel, import the repo with no build command.

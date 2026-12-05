# Ladybird Lab

A mobile-first, dependency-free static website: HTML, CSS and JavaScript. Eleven lessons, interactive experiments, a 14-question quiz, glossary and local progress.

## Run locally
Open `index.html` directly (all learning content works without a server). For PWA support, serve the folder:

```bash
python -m http.server 8000
```

Open http://localhost:8000. On a phone, use a hosted HTTPS site for the install/offline features.

## Deploy
Upload this entire folder (not the ZIP itself) to a static host such as Vercel, Netlify or GitHub Pages. On Vercel, choose **Other** as the framework preset, no build command and use the project root as the output directory (or leave the default if static detection works). The site uses hash routing and has no backend or environment variables.

## Commute mode
Visit the hosted HTTPS page while connected, then use your browser's Add to Home Screen / Install option where supported. A service worker caches the course after its first successful load. Reopen while offline to test before your commute. External source links require internet. Local progress is stored per browser/device; private mode or clearing site data can remove it.

## Content notes
Real values are taken from the CocMag–CocTran workflow. The earlier genome preparation details were not independently verified from the user's Notion page. The simulated sequences, gene arrangements, coverage and fusion experiments are simplified teaching examples, not scientific implementations or measured data. The X chromosome assignment is a candidate inference; published annotation substitution and methodological differences should be disclosed for publication. The ladybirds are stylized illustrations, not identification guides.

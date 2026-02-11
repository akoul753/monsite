# akoulmem-site

This folder contains a deploy-ready static site for `AKOULMEM NDOBAN GLORIA`.

Quick steps to deploy:

## GitHub Pages (recommended)
1. Rename this folder to your project root or initialize a git repo inside it:

```bash
cd "d:\Gloria Akoulmem\akoulmem-site"
git init
git add .
git commit -m "Initial site"
# create a repo on GitHub (via web or gh CLI), then push
git remote add origin https://github.com/<your-username>/<repo>.git
git branch -M main
git push -u origin main
```
2. In the repository Settings → Pages, set Source to `main` branch and root (`/`). GitHub Pages will serve `index.html`.

## Netlify
- Drag-and-drop the folder to the Netlify Sites dashboard, or connect your Git repo and deploy.

## Local testing
Run a simple local server:

```bash
# Python 3
python -m http.server 8000
# then open http://localhost:8000 in your browser
```

Notes:
- The contact form currently posts to `#`. Replace `action` with your form endpoint or integrate with a form service.
- Add your `image/gloria.jpg` into `image/` next to this `index.html`.
- Consider adding HTTPS hosting and a Content Security Policy on the server.
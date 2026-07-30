# Quinriver — Pablo Quintero

Static rebuild of [quinriver.es](https://quinriver.es) (originally a Canva site), ready to host **free** on GitHub Pages. Plain HTML/CSS/JS — no build step.

```
index.html            page markup + content
styles.css            all styling (dark theme, #ff5775 accent, Poppins)
assets/media/         portrait, company logos, work photos
.nojekyll             lets GitHub Pages serve the assets folder untouched
```

## Deploy to GitHub Pages

1. Create a repo and push these files:
   ```bash
   git add -A
   git commit -m "Quinriver landing page"
   git branch -M main
   git remote add origin https://github.com/<you>/<repo>.git
   git push -u origin main
   ```
2. Repo **Settings → Pages → Build and deployment**
   - Source: **Deploy from a branch**
   - Branch: **main** / **/ (root)** → Save
3. Live in ~1 min at `https://<you>.github.io/<repo>/`.

### Custom domain (quinriver.es)
Settings → Pages → Custom domain → `quinriver.es`. Then at your DNS provider add
4 `A` records for the apex → `185.199.108.153`, `185.199.109.153`, `185.199.110.153`,
`185.199.111.153`, and a `CNAME` for `www` → `<you>.github.io`.

## Edit content
All copy lives in `index.html`. Swap images in `assets/media/` (keep filenames or
update the `src`). Colors/fonts are CSS variables at the top of `styles.css`.

## Preview locally
```bash
python3 -m http.server 8000   # then open http://localhost:8000
```

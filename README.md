# Documentation site

Markdown in `docs/`, navigation in `mkdocs.yml`, [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) for the site.

## Local preview

```bash
cd /path/to/this/repo
python3 -m venv .venv
source .venv/bin/activate          # Windows: .venv\Scripts\activate
pip install -r requirements.txt
mkdocs serve
```

Open http://127.0.0.1:8000

Next time:

```bash
source .venv/bin/activate
mkdocs serve
```

## Publish on Netlify (free)

Config is in `netlify.toml` — Netlify runs `mkdocs build` and serves the `site/` folder.

### One-time setup

1. Push this repo to GitHub: `https://github.com/rahul-aggarwal000005/Documentations`
2. Go to [https://app.netlify.com](https://app.netlify.com) → **Add new site** → **Import an existing project**
3. Connect **GitHub** → choose the **Documentations** repo
4. Netlify should auto-detect settings from `netlify.toml`:
   - **Build command:** `pip install -r requirements.txt && mkdocs build`
   - **Publish directory:** `site`
5. Click **Deploy site**

Your site will be live at something like `https://documentations.netlify.app` (Netlify shows the exact URL after deploy).

### After first deploy

1. Copy your Netlify URL from the dashboard.
2. Set the same value as `site_url` in `mkdocs.yml`, commit, and push (fixes search and canonical links).

### Optional

- **Private repo:** Netlify free tier can deploy from a private GitHub repo; the built site is still public unless you add Netlify password protection (paid feature).
- **Custom domain:** Netlify → **Domain management** → add your domain, then update `site_url` in `mkdocs.yml`.

## Layout

```text
├── mkdocs.yml
├── netlify.toml
├── requirements.txt
├── docs/
│   ├── index.md
│   └── Screen Recording Client/
```

## Add another project

1. Add a folder under `docs/`.
2. Add entries under `nav:` in `mkdocs.yml`.

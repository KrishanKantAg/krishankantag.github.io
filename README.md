# Personal profile site

Built with [MkDocs Material](https://squidfunk.github.io/mkdocs-material/) and hosted on GitHub Pages.

## Local development

```bash
# One-time setup
python3 -m venv .venv
source .venv/bin/activate
pip install -r requirements.txt

# Live preview at http://127.0.0.1:8000 (auto-reloads on save)
mkdocs serve
```

## Editing

- Pages live in `docs/` as Markdown files.
- Navigation and site config live in `mkdocs.yml`.

## Deploying

Push to `main` and GitHub Actions builds + deploys automatically (see `.github/workflows/deploy.yml`).

To deploy manually instead:

```bash
mkdocs gh-deploy --force
```

Then set **Settings → Pages → Source** to the `gh-pages` branch.

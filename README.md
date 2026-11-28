# Kazi – legal pages

Static site (no build step) with Kazi's Terms of use, Privacy policy and account-deletion instructions, in French and English.

- `index.html` – landing page
- `fr/`, `en/` – `terms.html`, `privacy.html`
- `delete-account.html` – deletion instructions (FR + EN)

All links are relative, so it works under `https://<user>.github.io/kazi-privacy-policy/`.

## Deploy (GitHub Pages)
Settings → Pages → Source: **Deploy from a branch** → `main` / `(root)`.

## Before publishing
Replace `{{STORAGE_REGION}}` in `en/privacy.html` and `fr/privacy.html` with the production Storage bucket region.

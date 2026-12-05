# Repair handoff

This is a repaired copy of the uploaded repository, not a live change to GitHub. Extract it and review the diff before replacing your repository contents.

## Main files changed

- `_data/cv.yml` — Professional Summary represented as a RenderCV-supported bullet entry.
- `_includes/cv/skills.liquid` — supports `label/details` and `name/keywords`.
- `_includes/cv/interests.liquid`, `_includes/cv/publications.liquid`, `_includes/cv/references.liquid` — Prettier formatting retained from the supplied CI diff; these remain compatibility overrides.
- `_pages/cv.md` — points the CV download link to the RenderCV-generated PDF and removes the summary list decoration.
- `.github/workflows/*.yml` — Ruby patch-version selectors normalized to `3.3`.
- `.github/workflows/prettier.yml` — deterministic `npm ci` installation.
- `.github/workflows/render-cv.yml` — preserves Typst output and skips no-op commits.
- `test/style_contract.js` — permits only the intentionally customized `_includes/cv` namespace.

## First local verification

```bash
npm ci
npx prettier . --write
npm run lint:prettier
npm run lint:style-contract
```

Then run the Jekyll build using the Ruby/Bundler and Python prerequisites in the repository's README.

Do not delete `assets/rendercv/rendercv_output/Jaskirat_Singh_CV.pdf` before the new RenderCV workflow has generated and committed its replacement.

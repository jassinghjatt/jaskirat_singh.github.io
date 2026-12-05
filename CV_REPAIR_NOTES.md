# Website audit and repair notes

This repository snapshot was audited on 2026-12-05. The repairs preserve the existing al-folio v1.x architecture and the RenderCV source of truth.

## Root causes confirmed

1. **Professional Summary was stored as a RenderCV section containing a plain text entry.** The installed `al_folio_cv` renderer does not render plain text entries in its generic section branch. It supports `bullet` and `label`/`details` entries there. The summary is now a valid RenderCV `BulletEntry`, and page-scoped CSS removes the list decoration so it reads as a paragraph.
2. **Skills used RenderCV `label`/`details`, but the upstream web renderer only reads `name`/`keywords`.** A local `_includes/cv/skills.liquid` compatibility override now supports both formats.
3. **The CV download button pointed to `assets/pdf/CV_Jaskirat_Singh.pdf`, an older PDF.** It now points to the PDF produced by the RenderCV workflow at `assets/rendercv/rendercv_output/Jaskirat_Singh_CV.pdf`.
4. **Ruby versions were pinned to old patch releases in multiple workflows.** `ubuntu-latest` now resolves to Ubuntu 26.04, where only the latest patch release in each Ruby series is available. All workflow Ruby selectors are now `3.3`, allowing `ruby/setup-ruby` to select the latest available 3.3.x patch.
5. **The Prettier workflow installed packages with `npm install --save-dev` during CI.** It now uses `npm ci` and the repository's lockfile, with Node 20 selected explicitly.
6. **The style-contract test prohibited every `_includes` directory even though this site intentionally needs narrowly scoped CV template overrides.** The contract now permits `_includes/cv` only and continues to reject unrelated theme-level overrides.

## Additional maintenance

- The RenderCV workflow no longer deletes generated `.typ` source files.
- The RenderCV workflow now skips empty commits.
- The JSONResume mirror's CGPA was corrected to match the canonical RenderCV data (8.8/10).
- The unused `_data/cv_test.yml` duplicate was removed.
- The original site structure, projects, teaching pages, research notes, and theme were retained.

## Checks performed on this repaired copy

- `_data/cv.yml` parses as YAML.
- Workflow YAML files touched by the repair parse as YAML.
- `assets/json/resume.json` parses as JSON.
- `node test/style_contract.js` passes.
- The RenderCV output PDF exists in the snapshot, and its extracted text contains the Professional Summary and all six Skills entries.
- The 14 files named by the supplied Prettier diff were reconstructed using the formatted side of the uploaded GitHub Actions diff artifact.

## Checks not performed

A full Jekyll build, RenderCV regeneration, browser visual test, live link check, and GitHub Actions run were not performed in this environment because the complete Ruby/Python/Node dependency sets and GitHub runner are not available here. The generated PDF in the snapshot predates the final YAML adjustment; pushing the repaired `_data/cv.yml` will trigger the RenderCV workflow to regenerate it.

## Deploy procedure

1. Review the changed files.
2. Run `npm ci`.
3. Run `npx prettier . --write` once, then `npm run lint:prettier`.
4. Run `npm run lint:style-contract`.
5. Run the site locally with the repository's documented Jekyll setup.
6. Push to `main` and inspect the RenderCV and Deploy site workflows first. Once Deploy site succeeds, the separate broken-links workflow will run.

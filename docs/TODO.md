# TODO

Content gaps found during the Zensical migration (2026-12-01) that were
flagged rather than fabricated. This file is excluded from the built site
(`**/TODO.md` in `mkdocs.yml`'s `exclude_docs:`).

- **`sims/index-screen-image.png` is missing.** `docs/sims/index.md`'s
  `image:`/`og:image:` frontmatter points at this file, but it was never
  added to the repo. Social-preview cards for the MicroSims list page will
  have no image until a real screenshot is generated and committed.
- **`learning-graph/diagram-details.md` and `learning-graph/diagram-table.md`
  were never generated.** The old `mkdocs.yml` nav referenced both, but
  neither file exists on disk (sibling books like `digital-electronics` and
  `biology` have book-specific versions produced by the diagram/MicroSim
  coverage report tooling). The nav entries were removed rather than
  fabricating this book's own diagram/MicroSim counts. Re-run that report
  generator for this book and re-add the two nav entries once the files
  exist.
- **`stories/mip/index.md` ("MiP: The Robot That Wouldn't Fall") has no
  illustrations.** The story text references `./image-01.jpg`, but that
  (and any other panel image) was never generated or committed. The story
  was added to `nav:` as real, readable content, but it currently renders
  with a broken image on panel 1.
- **`chapters/11-root-locus-analysis-design/index.md` links a missing
  image.** `![Standard Feedback Configuration](../../img/standard-feedback.png)`
  — `docs/img/standard-feedback.png` does not exist anywhere in the repo.
  Flagged, not fabricated; this is one of the two warnings `mkdocs build
  --strict` reports (the other is the MiP story image above), so strict
  mode does not pass clean for this book — both warnings are this
  documented, pre-existing content, not anything introduced by the
  Zensical migration.
- **The large majority of MicroSims referenced from chapter content were
  never built.** The 16 chapters embed 90 distinct `<iframe
  src="../../sims/<id>/main.html">` MicroSims, but only 4 of those ids
  (`control-system-examples`, `feedback-loop-block-diagram`,
  `feedback-loop-simulator`, `open-vs-closed-loop`) actually exist under
  `docs/sims/`. The other 86 — e.g. `pole-zero-plot`,
  `root-locus-constructor`, `nyquist-contour`, `pid-gain-effects` — point
  at directories that were never created, so most chapter pages render
  broken iframes today, under both MkDocs and Zensical, independent of
  this migration. Neither builder's strict/lint check catches this because
  the broken references are raw HTML `<iframe>` tags, not Markdown links
  or images. This is by far the largest content gap in this book and was
  left untouched — generating ~86 interactive MicroSims is content
  authoring, not a Zensical migration task. Re-run the
  `microsim-generator` skill for each missing id (or scale back the
  chapter text's embedded-sim claims) to close this gap.

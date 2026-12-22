# Maintaining the manuscript archive

These instructions apply throughout `spectral-retrieval-ranking`. Start with the
[paper index](README.md#papers) and the README in the date folder you are editing.
Use English for repository documentation.

## Manuscripts and supplements

- Keep each paper's letter stable across the index, folder and filenames. For
  example, [paper D](20261222/D_Partial_linkage/) pairs `D_Manuscript.pdf` with
  `D_Supplement.pdf`.
- Use the version the author selected. Check both title pages before pairing
  files. If versions conflict, identify the discrepancy before replacing a PDF.
- Preserve existing paths and earlier editions unless the task calls for a
  change. When adding an edition, use a `YYYYMMDD` folder and identify the
  edition in the index. A folder date alone does not establish publication.

## Editing the reading guides

- In the root README, keep the paper table, full abstracts and PDF links in
  sync. Link each title to its abstract and each page count to the correct PDF.
- Transcribe the title and abstract from the indexed manuscript. Remove line
  numbers and layout artifacts. Check mathematical symbols, exponents, units,
  percentages and qualifications against the rendered page.
- In the dated README, give each paper a short research question and relative
  links to its full abstract, manuscript and supplement. If a heading changes,
  update its links in both guides.
- Cite a DOI or describe a release as published only after verifying the
  public record. Keep credentials, private draft links and local paths out of
  the repository.

## Checks before delivery

1. Review the changed files with `git status --short` and `git diff --cached --stat`.
   Run `git diff --cached --check` for staged Markdown.
2. Preview changed Markdown. Follow the affected abstract links and PDF links
   from both guides, checking filename case and page counts. For a PDF update,
   compare the staged file with the supplied original.
3. Report what changed, which checks ran and any unresolved issues. Distinguish
   file and link checks from reproducing a paper's results.

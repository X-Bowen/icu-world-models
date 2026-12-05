# Auditing ICU World Models: project page

Source of https://x-bowen.github.io/icu-world-models/ (GitHub Pages, branch
`main`, folder `/`).

**The WMHS @ NeurIPS 2026 poster prints a QR code for this URL.** Never rename,
delete or make private this repository, and keep Pages enabled. The page
content can change freely.

## Files

| File | What |
|---|---|
| `index.html` | the whole page: no build step, no framework |
| `poster.pdf` | the poster, copied from the paper repo's `poster/poster.pdf` |
| `poster.png` | 1200 px preview of the poster, shown on the page |
| `.nojekyll` | serve the files as they are |

## Updating

- Paper, code or a feedback form: set the URL in the `LINKS` object near the
  end of `index.html`; its button appears.
- New poster: copy `poster.pdf`, then regenerate the preview, e.g.
  `gs -q -dNOPAUSE -dBATCH -sDEVICE=png16m -r100 -sOutputFile=big.png poster.pdf`
  and `convert big.png -resize 1200x1672! -strip poster.png`.
- News: add an item to the "Updates" list.

The page text follows the paper (abstract verbatim) and the poster. It
singles out no model, and it estimates no treatment effect.

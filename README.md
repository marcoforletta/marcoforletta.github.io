# marcoforletta.github.io

Personal website of Marco Forletta, published at https://marcoforletta.github.io/.

The site is a single static page. GitHub Pages serves it from the `dev` branch. Any push to `dev` triggers a new deployment, usually live within a minute or two.

## Files

| File | Role |
|---|---|
| `index.html` | The whole page: layout, styles, SEO metadata, and the About, Research, Publications, Policy and Code sections. |
| `publications.bib` | Every paper shown on the site, in BibTeX format. |
| `cv_sep26.pdf` | The CV linked in the page header. |
| `CV.docx` | Source document of the CV. |
| `pic.jpg` | Profile photo. |
| `logo.png`, `apple-touch-icon.png` | Browser and phone icons. |
| `_config.yml` | Site title and description for GitHub Pages. |
| `js/` | Local copies of bibtex-js 1.0.0, jQuery 3.2.1 and moment.js 2.22.2, which build the paper lists. |

## How the paper lists work

The page loads the bibtex-js library (version 1.0.0) and the two libraries it needs, jQuery and moment.js, from the `js/` folder. In the visitor's browser, bibtex-js reads `publications.bib` and fills the three paper sections. Nothing is generated in advance.

The page loads no script from other sites. bibtex-js fetches jQuery and moment.js from public CDNs only when the page has not loaded them already, so keep the three `<script>` tags in `index.html` in their current order: jQuery, moment.js, then bibtex-js.

Two parts of `index.html` control the output:

- The `bibtex_template` div defines how one entry looks: title with link, co-authors, year, then the outlet.
- Each section holds a `bibtex_display` div with a `pubtype` attribute. The library shows only the entries whose `pubtype` field matches that value.

| `pubtype` | Section | BibTeX type | Fields shown as the outlet |
|---|---|---|---|
| `wp` | Research | `@techreport` | `type` (series name, e.g. ECB Working Paper Series) |
| `journal` | Publications | `@article` | `journal`, preceded by `status` when present |
| `policy` | Policy | `@techreport` | `type` (e.g. ECB Macroprudential Bulletin) |

## Adding or changing a paper

1. Open `publications.bib` and copy an existing entry of the same kind.
2. Change the key, title, authors, year, number and url.
3. Keep the `pubtype` field. An entry without `pubtype` appears in every section.
4. For a paper under review, add `status = {Revise and resubmit}` to the `@article` entry. The page then reads "Revise and resubmit at *Journal*". Remove `status` once the paper is published.

Authors are listed as co-authors after "with", so leave Marco Forletta out of the `author` field. Entries display in file order, so put new papers at the top of their group.

## Routine updates

- **CV**: upload the new PDF, then change `cv_sep26.pdf` in the header link of `index.html` to the new file name.
- **Photo**: replace `pic.jpg`, and update the `width` and `height` attributes of `profile-pic` in `index.html`.
- **Footer**: update "Last updated" and the copyright year in the `footer` div of `index.html`.

## Preview locally

From the repository folder:

```bash
python3 -m http.server
```

Then open http://localhost:8000. Opening `index.html` directly from disk does not work, because the browser blocks the page from reading `publications.bib` without a server.

## Branches

`dev` is the published branch. `main` holds only the repository's initial commit.

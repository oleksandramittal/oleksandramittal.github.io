# oleksandramittal.com

Personal website of Oleksandra Mittal, built with [Quarto](https://quarto.org) and published with GitHub Pages.
Every change on the `main` branch rebuilds the site automatically (see the Actions tab), which takes about two minutes.

## Where things are

| What | File |
|---|---|
| Homepage | `index.qmd` |
| Research | `research.qmd` |
| Publications | `publications.qmd` |
| CV | `cv.qmd` |
| Journey stories | `journey/ukraine.qmd`, `journey/india.qmd`, … |
| Blog posts | `blog/posts/<date-and-name>/index.qmd` |
| Menu, footer, site settings | `_quarto.yml` |
| Colours and fonts | `styles.scss` |

## Replacing the placeholder photos

Upload your photos with **exactly the same file names** to replace the placeholders:

- `images/portrait.jpg` (portrait format, about 800 × 1000 px)
- `images/journey/01-ukraine.jpg` … `images/journey/06-sweden-again.jpg` (landscape, about 1200 × 900 px)

Keep each photo under about 500 KB so the site stays fast.

## Writing a blog post

1. Copy the folder `blog/posts/2027-01-01-first-post`, rename it (for example `2027-02-14-kota-memories`).
2. Edit `index.qmd` in the new folder: title, date, description, one category (`Research notes`, `Reflections` or `Travel`).
3. Change `draft: true` to `draft: false`. Drafts are never published.
4. Put photos for the post in the same folder.

You can do all of this on github.com (Add file → Create new file / Upload files) or in RStudio.

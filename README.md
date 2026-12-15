# Alexandre Amice

Source for [alexandreamice.github.io](https://alexandreamice.github.io/), a personal site covering robotics, optimization, software, publications, and teaching. Hugo builds the site with Hugo Blox and Tailwind CSS. Pagefind indexes the generated pages.

## Preview and build

Use Hugo Extended 0.154.3, Go, Node.js, and pnpm 10.14.0. The Hugo version is pinned in `hugoblox.yaml` and the pnpm version in `package.json`. The preview and build scripts also look in `tools/bin` for local executables.

```sh
pnpm install --frozen-lockfile
pnpm dev
```

Open [localhost:1313](http://localhost:1313/). Check the homepage on desktop and mobile, follow the CV and project links, and test a publication's Cite button. Stop the server with Ctrl+C and run `pnpm build` for the production site and search index.

## Update the site

| Change | Files |
| --- | --- |
| Biography, contact links, experience, education | `data/authors/me.yaml` |
| Search and sharing description | `config/_default/params.yaml` |
| Navigation | `config/_default/menus.yaml` |
| Homepage sections and number of featured projects | `content/_index.md` |
| Featured project order | `homepage_order` rules in `content/project/_index.md` |
| Project pages and images | `content/project/<slug>/index.md` and the adjacent `featured.*` file |
| Course material | `content/teaching/` |

Use YAML front matter and dates in `YYYY-MM-DD` format. Keep existing URLs stable when updating titles or publication years.

### Publications

1. Add the BibTeX record to `data/publications.bib`. Keep its citation key stable.
2. Create or update `content/publication/<slug>/index.md` and `cite.bib`. Check author order, venue, date, DOI, and paper links. Commit both files.
3. Make any corresponding CV bibliography changes in the separate `Amice-CV` repository.

The [publication import workflow](.github/workflows/import-publications.yml) runs when the bibliography changes on `main` and can propose new pages in a pull request. To import missing entries locally, use a temporary Python environment.

```sh
python3 -m venv /tmp/academic-venv
source /tmp/academic-venv/bin/activate
python -m pip install "academic>=0.10.0"
academic import data/publications.bib content/publication/ --compact --verbose
```

Review the imported pages for duplicate works and preserve hand-edited metadata. The import skips existing directories by default. [Publication audit notes](data/publication-audit.yaml) explain the choices for duplicate records and publication dates.

### Public CV

Edit and build the public CV only in the separate `Amice-CV` repository. After reviewing its public `cv.pdf`, run `pnpm run sync:cv` from this repository. This copies the PDF unchanged from `../Amice-CV/cv.pdf` to `static/uploads/Amice_CV.pdf`. Commit the updated PDF here. The site build and deployment use the checked-in PDF and require no access to the CV repository.

## Deployment

Pushing to `main` starts the [GitHub Pages workflow](.github/workflows/deploy.yml). It builds Hugo, indexes the site, and deploys the result. After deployment, verify the live homepage, publications, and CV. Hugo generates `public/`, `resources/`, and `hugo_stats.json` locally. Leave those files out of commits.

This site uses the [Hugo Blox Academic CV theme](https://github.com/HugoBlox/theme-academic-cv). See [LICENSE.md](LICENSE.md) for the template license.

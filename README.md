# TDA — AIRINA Labs

A Quarto-based course site for **Topological Data Analysis**, hosted by [AIRINA Labs](https://airina-labs.github.io/AIRINA-Labs/).

- **Live site**: <https://airina-labs.github.io/tda/>
- **Catalogue entry**: <https://airina-labs.github.io/courses/applied/tda/>
- **Repo**: this one

## Structure

```
.
├── index.qmd                # Overview + lecture/lab listings
├── about.qmd                # Audience, prereqs, licence, citation
├── lectures/                # Lecture notes (Quarto .qmd, LaTeX math)
│   ├── 01-intro.qmd
│   ├── 02-simplicial-complexes.qmd
│   ├── 03-persistent-homology.qmd
│   └── 04-mapper.qmd
├── labs/                    # Runnable Python labs (GUDHI, Ripser, Mapper)
│   └── 01-gudhi-intro.qmd
├── resources.qmd            # Software, textbooks, datasets, exercises
├── assets/styles.css        # Light AIRINA brand touches on cosmo theme
├── _quarto.yml              # Site config
└── .github/workflows/
    └── publish.yml          # Renders Quarto → gh-pages on every push
```

## Local development

```bash
# One-time setup
pip install quarto-cli numpy matplotlib gudhi
# or: conda install -c conda-forge quarto gudhi numpy matplotlib

# Preview with live reload
quarto preview

# Full render (writes to _site/)
quarto render
```

## Deployment

Every push to `main` triggers the GitHub Action in `.github/workflows/publish.yml`:

1. Install Python + Quarto
2. Render all `.qmd` files
3. Publish `_site/` to the `gh-pages` branch

GitHub Pages serves from `gh-pages`. First-push setup: Settings → Pages → Branch: `gh-pages`, Folder: `/` (root).

## Licence

- **Content** (lectures + labs): [CC BY 4.0](https://creativecommons.org/licenses/by/4.0/)
- **Code**: MIT

## Citation

```bibtex
@misc{airina2026tda,
  title        = {Topological Data Analysis},
  author       = {{AIRINA Labs}},
  year         = {2026},
  howpublished = {\url{https://airina-labs.github.io/tda/}}
}
```

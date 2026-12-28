# CLAUDE.md

Course website for **SDS320 Spatial Data Analytics** (GeoAI / deep learning for remote sensing), Geography Department, University of Zurich. It is a Jupyter Book 2 (MyST) site published to GitHub Pages at `https://hendrikwulf.github.io/sds320-jb/`. Content is CC-BY-SA-4.0. Sister course: SDS210 (`hendrikwulf.github.io/sds210-jb`).

## Build and preview

- Tooling is **Jupyter Book 2 / mystmd** (Node), not the old Sphinx-based Jupyter Book 1. There is no `_config.yml` or `_toc.yml`. Everything lives in `myst.yml`.
- Local preview: `jupyter-book start` (or `myst start`). Full build: `jupyter-book build --html`, which writes to `_build/html` (gitignored).
- PDF export (Typst, `plain_typst_book` template): `jupyter-book build --typst` writes to `book/exports/`.
- Deploy: pushing to `main` triggers `.github/workflows/deploy.yml`, which installs `jupyter-book@2.1.7` on Node 22 and publishes to Pages with `BASE_URL=/sds320-jb`. You can also run it manually (`workflow_dispatch`).
- **Notebooks are not executed during the build.** The site shows whatever outputs are saved in each `.ipynb`. When you change code, re-run the notebook locally and commit it with its outputs.
- Python environment: `requirements.txt` (conda is the preferred manager, per `.vscode/settings.json`). Core lesson stack: `geoai-py`, `torch`/`torchvision`/`torchgeo`, `segment-geospatial`, `leafmap`, `rasterio`/`rioxarray`, `geopandas`, `pystac-client`/`planetary-computer`.

## Layout

```text
myst.yml                 # project config, explicit TOC, site nav, exports, Binder
index.md                 # landing page
_static/custom.css       # site CSS (Thebe output styling, caption helper)
book/
  01_course/ …           # course info, schedule, assessment, AI integrity, syllabus
  02_setup/              # software, Python refresher, git, troubleshooting
  03_project/            # student project guidance (milestones → report → presentation)
  04_lessons/
    NN_<topic>.md        # lesson landing page (L01–L13)
    LNN/                 # lesson subpages, notebooks, images/, data/
  05_gallery/            # student project gallery (assets/<year>/)
  06_reference/          # glossary, cheatsheets, evaluation, errors, datasets, reading
  _archive/              # retired material, not in the TOC
  exports/               # generated PDFs
```

Lessons: L01 Intro to GeoAI, L02 Data acquisition, L03 Interactive maps, L04 Training data, L05 Image recognition, L06 Object detection, L07 Semantic segmentation, L08 Instance segmentation, L09 Image translation (super-resolution), L10 Change detection, L11 Pixel regression, L12 Segment Anything, L13 Satellite embeddings. L12 and L13 are still Markdown-only (no notebooks yet).

## Adding or renaming pages

- The TOC in `myst.yml` is **explicit**. A new page does not appear until you add it under `project.toc`. Renaming a file means updating both `myst.yml` and every link to the file, including the lesson landing page's "Lesson roadmap".
- Hands-on pages exist twice: `NN_name.ipynb` (rendered, listed in the TOC) and `NN_name.md` (a MyST-Markdown mirror with `{code-cell} ipython3` blocks, commented out in the TOC as `# - file: …md`). The notebook is the source of truth. When you edit a notebook's prose or code, update the `.md` mirror to match. The mirror is not jupytext-paired automatically.
- Internal links use relative file paths (`[text](L11/04_regression-data-and-tiles.ipynb)`), not URLs.

## Page conventions

Every page follows the same skeleton. Copy an existing sibling page when you create a new one:

```markdown
---
site:
  outline_maxdepth: 2
---

# Page title

<!-- markdownlint-disable MD033-->
<div class="page-subtitle">
One-line subtitle
</div>
<!-- markdownlint-enable MD033 -->

---

Short bridging paragraph linking to the previous page.

---

## 1. Motivation
…
---

## 2. Core idea
…
```

- Sections are numbered H2s separated by `---`. Concept pages continue with `## 3. Points to consider` (subsections `### A.`, `### B.`). Notebook pages continue with `## 3. Workflow`.
- **Lesson landing pages** (`04_lessons/NN_*.md`) use: Context, Motivation, Learning objectives, Lesson roadmap (numbered links with one-line descriptions), Project framing, Before class, After this lesson.
- Each lesson ends with a **Project transfer** page: what the lesson showed, a project checklist (`- [ ]`), decision points, common pitfalls, reflection questions, and a "Companion notebook" section.
- Notebooks keep tunable parameters in one clearly marked `EXPERIMENT SETTINGS` cell near the top. Notebooks in L02–L06 start with an "Open in Colab" badge pointing to `github/HendrikWulf/sds320-jb/blob/main/<path>`.
- Use MyST features: `{term}` roles, `{abbr}`, `{admonition}` with `:class: note|tip|warning`, Mermaid diagrams, and tables.
- **Glossary terms**: link technical terms with `` {term}`NDVI <Normalized Difference Vegetation Index>` `` or `` {term}`Regression` ``. The target must exist in the `{glossary}` block in `book/06_reference/01_glossary.md`. Add new entries there in alphabetical order, as `Term` or `[Term](wikipedia-url)` followed by a `: definition` line.
- **British English** (visualisation, colour, metres, licence, organise). Add new technical words to `cSpell.words` in `.vscode/settings.json`.
- Writing style: direct and student-facing ("you"), explains the why behind each step, reports measured results from actual runs (e.g. "3–7 minutes on an Apple M3"), and states limitations openly.

## Data and large files

- The repo `.git` is already about 1.4 GB. Do not commit downloaded imagery, generated tiles or model weights. `*.ckpt` and `*.pth` are ignored, as are `book/04_lessons/L09/data/`, `L10/data/`, `L10/changestar_results/`, `L10/oscd_runs/`, `L11/data/`, `L11/regression_tiles/` and `L11/regression_runs/`. The notebooks re-create these files.
- **L10 VEXCEL imagery is licensed: never commit or redistribute it.**
- Earlier lessons (L02–L04, L08) do have small sample data committed under `LNN/data/`. Keep any additions small, and prefer download-in-notebook.

## Gotchas

- `.DS_Store` files are present in the tree. Do not add new ones to commits.
- `allowDangerousHtml: true` is set, so raw HTML (such as the subtitle `<div>`) renders.

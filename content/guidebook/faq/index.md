---
title: "3. Frequently Asked Questions & Troubleshooting"
summary: "When Questions & Problems arise-fear not!"
layout: single # changed from mod-single
showSummary: true
weight: -30
series: ["Documentation"]
series_order: 3
---

## Frequently Asked Questions (FAQ)

### Why do we commit `_freeze/` to Git instead of letting GitHub Actions run R?

Bioinformatics workflows often depend on Linux/macOS command-line binaries (like `samtools` or `BLAST`), large reference genomes, and hours of compute time. GitHub Actions runners have limited disk space and reset on every run. Committing `_freeze/` preserves the exact computational outputs from your workstation so GitHub Actions only needs to assemble HTML pages.

### Is `targets` strictly required for this setup?

No. For lighter analyses that run quickly directly inside `.qmd` code chunks, you can skip `_targets.R` completely and rely on Quarto's `freeze: auto` alone to cache outputs in `_freeze/`.

### What if two people need to edit the same `.qmd` file?

Coordinate via GitHub Issues first. Because `_freeze/` stores execution snapshots tied to specific `.qmd` files, simultaneous edits to the same `.qmd` file on different branches will cause merge conflicts inside `_freeze/`. Keep each bioinformatic analysis in its own separate `.qmd` file whenever possible.

### How do I share `_targets/` objects with a teammate without using Git?

Normally, teammates simply run `targets::tar_make()` locally, which downloads the Figshare inputs via `R/fetch_data.R` and reproduces `_targets/` automatically. For multi-hour pipelines, you can optionally share a compressed archive of `_targets/` directly or configure `targets` cloud storage (e.g., AWS S3 or Google Cloud Storage).

### I updated a function in `R/`, why didn't `quarto render` update my page?

Because `freeze: auto` only watches for edits inside the `.qmd` file itself! If you modified an external script in `R/` or updated a target in `_targets.R`, first run `targets::tar_make()` in R (if using `targets`), then force Quarto to re-execute that specific page with:

```bash
quarto render workflows/your-file.qmd --execute
```

### How do I install a new R package mid-project?

Always use `renv::install("package_name")` inside the project's R console rather than `install.packages()`, reference the package via `library()` or `pkg::` in your `.R` or `.qmd` code, and then run `renv::snapshot()` so `renv.lock` updates for the rest of the team.

---

## Troubleshooting Common Issues

### 1. Git & GitHub Issues

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| **`rejected: failed to push some refs`** | Someone merged changes to `main` (or pushed to your branch) that you don't have locally. | Run `git pull origin main` (or `git pull origin your-branch`), resolve any conflicts, and push again. |
| **Merge conflict in `_freeze/`** | Two teammates rendered the same `.qmd` file on different branches. | Accept incoming changes (`git checkout --theirs _freeze/`), delete the conflicted `_freeze/<file>` subfolder, re-run `quarto render workflows/your-file.qmd`, and commit. |
| **Accidentally committed a huge FASTA/BAM file** | File was placed outside `data/` or didn't match `.gitignore` rules before committing. | **Before pushing:** run `git reset --soft HEAD~1`, move the file into `data/`, add its extension to `.gitignore`, and re-commit. |
| **Accidentally started coding on `main`** | Forgot to run `git checkout -b` before making edits. | Before committing, run `git checkout -b workflow/new-branch`. Your uncommitted changes will move safely onto the new branch. |
| **GitHub rejects `git push` on `main`** | Branch ruleset protection is working as intended—direct pushes to `main` are blocked. | Create a feature branch (`git checkout -b workflow/my-changes`), push that branch (`git push -u origin workflow/my-changes`), and open a Pull Request. |

### 2. R & `renv` Issues

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| **`Error in library(pkg): there is no package called '...'`** | Either a teammate added a package to `renv.lock` that you haven't synced yet, or you installed a package globally outside `renv`. | Run `renv::restore()` in R to sync with `renv.lock`. If it is a brand-new package you need, run `renv::install("pkg")` followed by `renv::snapshot()`. |
| **`renv::restore()` fails on a Bioconductor/compiled package** | System-level C/C++ libraries (e.g., `libcurl`, `zlib`, `htslib`) are missing on Linux/macOS. | Check the R error message for the missing OS library and install it via `brew install` (macOS) or `sudo apt-get install` (Ubuntu), then re-run `renv::restore()`. |

### 3. Quarto & `targets` Issues

| Problem | Cause | Solution |
| :--- | :--- | :--- |
| **`Error: targets data store _targets not found`** | Either `targets::tar_make()` hasn't been run locally yet, or `execute-dir: project` is missing from `_quarto.yml`. | First ensure `execute-dir: project` is set under `project:` in `_quarto.yml`, then run `targets::tar_make()` in R before running `quarto render`. |
| **PR Preview link never appears in GitHub PR** | Workflow permissions are set to read-only, or the YAML syntax in `.github/workflows/` has an error. | Check the **Actions** tab on GitHub, click the failed workflow run, and read the error log. Ensure **Read and write permissions** is enabled under **Settings > Actions > General**. |
| **Broken links or missing plots on live site, but works locally** | A `.qmd` file was edited without re-rendering locally, or a static image wasn't committed to Git. | Run `quarto render` locally, check `git status` to ensure all `_freeze/` and image files are tracked, and push via a PR. |

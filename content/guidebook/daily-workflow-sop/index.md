---
title: "Team Standard Operating Procedure (SOP)"
summary: "Daily Git, R, targets, and Quarto workflow for collaborators"
layout: single # changed from mod-single
showSummary: true
weight: -20
---

## How The Collaborative Workflow Works

To prevent teammates from overwriting each other's code or breaking the live website, **nobody pushes directly to the `main` branch**. Instead, all work happens on isolated **feature branches** and is reviewed through **Pull Requests (PRs)**.

### Key Tools You Will Use

* **[`renv`](https://rstudio.github.io/renv/articles/renv.html) (`renv.lock`):** Isolates this project's R packages from your global R library so everyone runs *identical package versions*.
* **[`targets`](https://books.ropensci.org/targets/) (`_targets.R`):** Orchestrates heavy bioinformatics steps and external command-line tools locally, saving intermediate R objects in your local `_targets/` folder (ignored by Git).
* **Quarto Freeze (`_freeze/`):** When you render a `.qmd` page locally, Quarto saves its plots and tables inside `_freeze/`. You commit `_freeze/` to Git so GitHub Actions can publish your page in seconds without needing to re-run heavy bioinformatics software in the cloud.
* **Pull Request (PR) Previews:** When you open a PR on GitHub, an automated bot builds a temporary live preview of your changes and posts a link in the PR comments so teammates can visually inspect your rendered figures before merging.

---

## Prerequisites & One-Time Onboarding

Every teammate must complete these onboarding steps **once** before contributing to the repository.

### 1. Software Prerequisites

* **Git** installed and configured with your name and email in your terminal:

  ```bash
  git config --global user.name "Your Name"
  git config --global user.email "you@institution.edu"
  ```

* **GitHub Authentication:** Ensure you have accepted the repository collaborator invitation (sent to your email) and configured SSH keys or HTTPS credential caching on your machine so you can `git push` without errors.

* **R (v4.3+)** and **Quarto CLI (v1.4+)** installed.

* **Global `renv` Package:** Open R once and run `install.packages("renv")` so the `renv` bootstrapper is available on your computer.

* **External Bioinformatics CLI Tools** required by the project (e.g., `mothur`, `dada2`, `cutadapt`) installed locally or activated via your team's Conda/Docker environment.


If you actually want to test this yourself, do this first.

```bash
# in CLI
cd ~/Desktop
git clone https://github.com/username/sandbox.git sandbox-teammate
cd sandbox-teammate
```

### 2. Clone the Repository & Restore Project R Packages

1. Open your terminal, navigate to the folder where you store coding projects, and clone the repository (replace `username/sandbox` with your actual repository URL):

```bash
# in CLI
git clone https://github.com/username/sandbox.git
cd sandbox
```

2. **Open R inside the cloned repository root** (do not use `setwd()`, as `renv` needs R to start directly inside the project root so `.Rprofile` activates automatically):

   * **Option A — RStudio (Recommended):** Open RStudio, click **File > New Project... > Existing Directory**, select your cloned `sandbox` folder, and click **Create Project**. *(RStudio will create a local `.Rproj` file that Git safely ignores. In the future, simply double-click that `.Rproj` file to open the project.)*
   * **Option B — Positron or VS Code:** Select **File > Open Folder...** to open `sandbox`, then open an R terminal inside the editor.
   * **Option C — Command-Line Terminal:** Ensure your terminal prompt is inside `sandbox` (`pwd` to verify), then type `R` and press **Enter**.

3. When R starts inside the project folder, `renv` will activate automatically. You should see something like this in the console:

```text
# Bootstrapping renv 1.3.1 ---------------------------------------------------
- Downloading renv ... OK
- Installing renv  ... OK

- Project '~/Desktop/sandbox-teammate' loaded. [renv 1.3.1]
- One or more packages recorded in the lockfile are not installed.
- Use `renv::status()` for more details.
```

Run the following command in the **R Console** to install the exact R package versions recorded in `renv.lock`:

```r
# in R
renv::restore()
```

Type `Y` and press **Enter** when prompted. *(Note: On macOS and Windows, `renv` usually downloads fast pre-compiled binaries. If you have already installed any of these package versions in another `renv` project, `renv` will link them instantaneously from your local cache.)*

## Daily Step-by-Step Workflow

Follow these five phases every time you add a new bioinformatic workflow, fix a bug, or update website text.

---

### Phase 1: Claim a Task & Sync `main`

#### 1. On GitHub: Open or Claim an Issue

Before writing any code, check the **Issues** tab on GitHub so teammates know what you are working on and nobody edits the exact same `.qmd` file simultaneously.

* **If an issue already exists for your task:** Click on it, then click **Assignees** on the right sidebar and select your username.

* **If you are starting a brand-new task:**
  1. Go to your repository on GitHub and click the **Issues** tab (near the top left).
  2. Click the green **New issue** button.
  3. Fill in a clear title and brief description—for example:
     * **Title:** `Add GC content summary workflow`
     * **Description:** `Create R/gc_analysis.R helper function, add annotated_stats target to _targets.R, and build workflows/gc-content.qmd.`
  4. Click **Assignees** on the right sidebar and select your username.
  5. Click **Create** (or **Submit new issue**). Note the issue number (e.g., `#2`) so you can link it when you open your Pull Request later.

#### 2. On Your Computer (Terminal): Sync `main` & Create a Branch

Now return to your local terminal (or the **Terminal** tab in RStudio) inside your project folder.

1. **Switch to your local `main` branch and download any updates** merged by teammates since you last worked:
   ```bash
   # in CLI
   git checkout main
   git pull origin main
   ```

2. **Create and switch to a new feature branch** for your task. Always use a short, descriptive branch name with a prefix like `workflow/`, `fix/`, or `docs/` (and no spaces):
   ```bash
   # in CLI
   git checkout -b workflow/gc-content-analysis
   ```
   the output should say something like `Switched to a new branch 'workflow/gc-content-analysis'`. *(Verify you are on the new branch by running `git branch`—the active branch will have an asterisk `*` next to it.)*

---

### Phase 2: Develop Your Bioinformatics Pipeline (`targets`)

Keep slow computations, data downloads, and external command-line calls inside `R/` scripts and `_targets.R`, **not** inside `.qmd` code chunks.

1. **Create a modular helper function in `R/`:**
   Create a new R script for your analysis (for example, `R/gc_analysis.R`):

```bash
# in CLI
cat << 'EOF' > R/gc_analysis.R
calculate_gc_summary <- function(stats_df) {
  stats_df$notes <- ifelse(stats_df$value > 100, "High count/length", "Percentage metric")
  return(stats_df)
}
EOF
```

2. **Register the new function and target in `_targets.R`:**
   Open `_targets.R` in RStudio (or your text editor). **Do not overwrite existing targets** added by your teammates—instead:
   * Add `source("R/gc_analysis.R")` near the top with the other `source()` calls.
   * Add a comma after the last existing `tar_target(...)` inside `list(...)`, and append your new `tar_target(...)` entry.

   For example, after appending the new target, `_targets.R` looks like this:

   ```r
   library(targets)
   source("R/fetch_data.R")
   source("R/gc_analysis.R") # <-- Added

   list(
     tar_target(
       name = summary_stats,
       command = {
         data.frame(
           metric = c("Total Reads", "GC Content (%)", "Contigs > 1kb"),
           value = c(1250000, 48.2, 342)
         )
       }
     ), # <-- Comma added after previous target
     tar_target(
       name = annotated_stats,
       command = calculate_gc_summary(summary_stats)
     ) # <-- New target appended
   )
   ```


*(Tip: If your analysis needs a dataset from Figshare, use `fetch_figshare_file(url = "...", dest_filename = "...")` with `format = "file"` inside `tar_target()` so it downloads automatically into `data/`.)*

3. **Run the pipeline locally in your R Console:**

```r
# in R
targets::tar_make()
```

Notice that `targets` skips any unchanged upstream targets and runs only your new `annotated_stats` target, saving the result locally inside `_targets/` (which stays ignored by Git).

4. **Inspect your target output in the R Console** to confirm it worked as expected before writing your Quarto page:

```r
# in R
targets::tar_read(annotated_stats)
```
---

### Phase 3: Write & Render Your Quarto Page (`.qmd`)

1. **Create your new workflow file** inside `workflows/` (for example, `workflows/gc-content.qmd`) and load your pre-computed `targets` object using `targets::tar_read()`. In the RStudio **Files** pane from your root directory, navigate to `workflows/` and hit the **New File** button and select **Quarto Document**. Overwrite the existing text with the block below and Save the document.  

````bash
---
title: "GC Content Summary Workflow"
---

## Overview

This workflow annotates basic sequence metrics using `calculate_gc_summary()` and displays the pre-computed `targets` output.

```{r}
library(targets)
annotated_table <- tar_read(annotated_stats)
knitr::kable(annotated_table)
```
````

2. **Add your new page to `_quarto.yml`:**

   Open `_quarto.yml` in RStudio (or your text editor) and add `- workflows/gc-content.qmd` under the **Workflows** menu:

```yaml
      - text: "Workflows"
        menu:
          - workflows/example-workflow.qmd
          - workflows/gc-content.qmd
```

3. **Render your new page locally** in your terminal so Quarto generates its cached outputs in `_freeze/`:

```bash
# in CLI
quarto render workflows/gc-content.qmd
```

4. *(Optional)* Preview the full website locally to verify that the navigation bar, links, and tables render properly:

```bash
# in CLI
quarto preview
```
Press `Ctrl + C` in the terminal when you are done previewing.

---

### Phase 4: Snapshot R Packages (If You Installed Anything New)

If you installed any new R packages via `renv::install()` while developing your workflow:

1. Ensure the package is referenced via `library(...)` or `pkg::` inside your `.R` or `.qmd` files.
2. Run `renv::snapshot()` in your **R Console**:

```r
# in R
renv::snapshot()
```

Type `Y` if prompted so `renv.lock` stays up to date for your teammates. *(If you didn't install any new packages, skip this step.)*

---

### Phase 5: Commit, Push & Open a Pull Request

1. **Inspect your modified files in the terminal:**

```bash
# in CLI
git status
```
```text
On branch workflow/gc-content-analysis
Changes not staged for commit:
  (use "git add <file>..." to update what will be committed)
  (use "git restore <file>..." to discard changes in working directory)
        modified:   _quarto.yml
        modified:   _targets.R

Untracked files:
  (use "git add <file>..." to include in what will be committed)
        R/gc_analysis.R
        _freeze/workflows/gc-content/
        workflows/gc-content.qmd

no changes added to commit (use "git add" and/or "git commit -a")
```

**Sanity Check:** Verify that you see `R/gc_analysis.R`, `_targets.R`, `_quarto.yml`, `workflows/gc-content.qmd`, and `_freeze/workflows/gc-content/`—and **never** `_site/`, `_targets/`, or large files in `data/`.

2. **Stage and commit your changes:**

```bash
# in CLI
git add .
git commit -m "Add GC content summary workflow and frozen outputs"
```

```text
[workflow/gc-content-analysis e95d5ef] Add GC content summary workflow and frozen outputs
 5 files changed, 39 insertions(+), 1 deletion(-)
 create mode 100644 R/gc_analysis.R
 create mode 100644 _freeze/workflows/gc-content/execute-results/html.json
 create mode 100644 workflows/gc-content.qmd
 ```

3. **Push your feature branch to GitHub:**

```bash
# in CLI
git push -u origin workflow/gc-content-analysis
```

```text
Enumerating objects: 20, done.
Counting objects: 100% (20/20), done.
Delta compression using up to 4 threads
Compressing objects: 100% (11/11), done.
Writing objects: 100% (13/13), 3.04 KiB | 623.00 KiB/s, done.
Total 13 (delta 4), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (4/4), completed with 3 local objects.
remote: 
remote: Create a pull request for 'workflow/gc-content-analysis' on GitHub by visiting:
remote:      https://github.com/jarrodscott/sandbox/pull/new/workflow/gc-content-analysis
remote: 
To https://github.com/jarrodscott/sandbox.git
 * [new branch]      workflow/gc-content-analysis -> workflow/gc-content-analysis
branch 'workflow/gc-content-analysis' set up to track 'origin/workflow/gc-content-analysis'.
```

4. **On GitHub: Open a Pull Request (PR):**
   * Go to your repository on GitHub and click the yellow **Compare & pull request** banner.
   * Write a brief summary of your changes and include `Closes #2` (replacing `2` with your actual Issue number) in the description so GitHub automatically closes the issue upon merge.
   ```markdown
   ## Summary
   - Added `calculate_gc_summary()` helper function in `R/gc_analysis.R`
   - Added `annotated_stats` target to `_targets.R`
   - Created `workflows/gc-content.qmd` and registered it in `_quarto.yml`
   - Rendered updated `_freeze/` outputs locally

   Closes #2
   ```
   * Click **Create pull request**.

5. **Inspect the Automated PR Preview:**
   * Wait ~1–2 minutes for the **Deploy PR Preview** check to finish.
   * Click the live preview link posted in the PR comments by `github-actions[bot]` and verify that your new page appears under the **Workflows** menu and renders properly.

6. **Review, Merge & Clean Up Locally:**
   * Assign a teammate under **Reviewers** on the right sidebar.
   * Once approved, click **Merge pull request > Confirm merge**, then click **Delete branch** on GitHub.
   * Back in your local terminal, switch to `main`, pull the newly merged changes, and delete your local feature branch:

```bash
# in CLI
git checkout main
git pull origin main
git branch -d workflow/gc-content-analysis
```

```text
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 939 bytes | 469.00 KiB/s, done.
From https://github.com/jarrodscott/sandbox
 * branch            main       -> FETCH_HEAD
   dbcf8f2..53683c0  main       -> origin/main
Updating dbcf8f2..53683c0
Fast-forward
 R/gc_analysis.R                                        |  4 ++++
 _freeze/workflows/gc-content/execute-results/html.json | 15 +++++++++++++++
 _quarto.yml                                            |  1 +
 _targets.R                                             |  7 ++++++-
 workflows/gc-content.qmd                               | 13 +++++++++++++
 5 files changed, 39 insertions(+), 1 deletion(-)
 create mode 100644 R/gc_analysis.R
 create mode 100644 _freeze/workflows/gc-content/execute-results/html.json
 create mode 100644 workflows/gc-content.qmd
(base) sandbox-teammate: rad$ git branch -d workflow/gc-content-analysis
Deleted branch workflow/gc-content-analysis (was e95d5ef).
```

## Frequently Asked Questions (FAQ)

### Why do we commit `_freeze/` to Git instead of letting GitHub Actions run R?
Bioinformatics workflows often depend on Linux/macOS command-line binaries (like `samtools` or `BLAST`), large reference genomes, and hours of compute time. GitHub Actions runners have limited disk space and reset on every run. Committing `_freeze/` preserves the exact computational outputs from your workstation so GitHub Actions only needs to assemble HTML pages.

### What if two people need to edit the same `.qmd` file?
Coordinate via GitHub Issues first. Because `_freeze/` stores execution snapshots tied to specific `.qmd` files, simultaneous edits to the same `.qmd` file on different branches will cause merge conflicts inside `_freeze/`. Keep each bioinformatic analysis in its own separate `.qmd` file whenever possible.

### How do I share `_targets/` objects with a teammate without using Git?
Normally, teammates simply run `targets::tar_make()` locally, which downloads the Figshare inputs via `R/fetch_data.R` and reproduces `_targets/` automatically. For multi-hour pipelines, you can optionally share a compressed archive of `_targets/` directly or configure `targets` cloud storage (e.g., AWS S3 or Google Cloud Storage).

### I updated a function in `R/`, why didn't `quarto render` update my page?
Because `freeze: auto` only watches for edits inside the `.qmd` file itself! If you modified an external script in `R/` or updated a target in `_targets.R`, first run `targets::tar_make()` in R, then force Quarto to re-execute that specific page with:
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

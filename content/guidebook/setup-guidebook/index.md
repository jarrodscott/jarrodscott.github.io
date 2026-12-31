---
title: "1. Project Architecture & One-Time Setup"
summary: "Initializing a reproducible Quarto, R, targets, and GitHub Pages bioinformatics repository"
layout: single # changed from mod-single
showSummary: true
weight: -10
series: ["Documentation"]
series_order: 1
---


{{< alert >}}
For the purposes of this tutorial, the dummy **user/orgaization** name is **`username`** and the **dummy project** name is **`sandbox`**. 
Be sure to modify the code below to reflect your user/orgaization name & the name of your project!
{{< /alert >}}


## Overview & System Architecture

This guidebook covers the **one-time initialization** performed by the project lead to establish a reproducible bioinformatic website suitable as an *addendum* for a peer-reviewed publication's *Code and Data Availability* section.

Running heavy bioinformatics software (e.g., `BLAST`, `mothur`, `MED`) and processing gigabytes of sequencing data inside GitHub's cloud servers (GitHub Actions) is slow, expensive, and prone to crashes. Instead, our repository separates **heavy computation** from **website publishing**:

1. **[`renv`](https://rstudio.github.io/renv/articles/renv.html) (R Environment Isolation):** Records the exact version of every R package used in the project inside a `renv.lock` file so every collaborator runs identical code.

2. **[`targets`](https://books.ropensci.org/targets/) (`_targets/`, *Optional for heavy pipelines*):** A pipeline tool for R that orchestrates long bioinformatics steps, tracks dependencies, and caches intermediate R objects locally. `_targets/` stays on your local computer and is ignored by Git. *(For lightweight projects, you can skip `targets` and run R code directly inside `.qmd` chunks.)*


3. **External Storage (e.g., Figshare):** Raw data (e.g., FASTA, FASTQ, BAM files) live on Figshare for example with permanent DOIs. An R script downloads them locally into `data/` on demand.

4. **Quarto Freeze (`_freeze/`):** When you render a Quarto (`.qmd`) document locally, Quarto saves the computational outputs (tables, plots, summary numbers) inside the `_freeze/` folder. We commit `_freeze/` to `git` so GitHub Actions can build the HTML website in seconds without needing R or bioinformatic CLI (Command-line interface) tools installed.

5. **Pull Request (PR) Previews:** Whenever a teammate proposes changes via a Pull Request, GitHub Actions builds a temporary, live preview of the modified website at a unique URL and posts it as a comment on the PR. Reviewers can visually inspect figures and formatting before approving changes.

A note about `renv`. 

- Global R vs. Project `renv` Library: When you open plain R outside of your project folder, R looks at your global system library (where you have packages installed). When you open RStudio inside your `renv` enabled project folder (e.g., `sandbox`), `.Rprofile `activates `renv` and isolates the project from your global R library so your project doesn't silently rely on packages that aren't recorded in `renv.lock`. `renv::install()` is smarter than `install.packages()` because it checks your local global library/cache first and symlinks/copies packages instantly instead of re-downloading them from CRAN. 


Whenever you or a teammate need a new package mid-project, you follow a simple two-step habit inside the project's R console:

```r
renv::install("dplyr")   # Installs into your local project library (and links from cache if available)
renv::snapshot()         # Records the exact version into renv.lock for the rest of the team
```
---

We will revist this many times so you do not need to worry about it now. Just know that we will be installing packages using this approach. 

---

## Prerequisites

Before beginning, ensure the project lead has the following installed on their computer:

* **git:** Version 2.30 or higher ([Download & Install git](https://git-scm.com/downloads)).
* **GitHub Account:** A free account on [GitHub](https://github.com/) with SSH keys or a Personal Access Token configured.
* **R:** R version 4.3+ recommended ([Download & Install R](https://r-project.org)).
* **RStudio:** ([Download & Install RStudio](https://posit.co/downloads)). You can also use [Positron](https://positron.posit.co/) or [VS Code](https://code.visualstudio.com/) if you prefer a differnt IDE (Integrated Development Environment). 
* **Quarto CLI:** Version 1.4 or higher ([Download & Install Quarto](https://quarto.org)).
* **Global `renv` Package:** Open R once and install `renv` globally so it can bootstrap your project environment:

```r
install.packages("renv")
```
---

## Step 1: Create the GitHub Repo & Clone Locally

1. Log into [GitHub](https://github.com/) and click **New** to create a new repository.
2. Name your repository (e.g., `sandbox`). Whether you host at a root domain (`<user-or-org>.github.io`) or a project subpath (`<user-or-org>.github.io/<project>/`), the setup is identical.
3. Under **Configuration**:
- Set visibility to **Public** (required for free GitHub Pages and public peer-review access).
- Select **Add a README file**. 
- Choose a **License** (e.g., `MIT` or `CC-BY-4.0` for academic code/docs).
4.  Click **Create repository**.
5. Copy the repository URL (e.g., `https://github.com/username/sandbox.git`) or click the `< > Code` dropdown and copy the URL. 

{{< alert >}}
Remember to swap in your  **user/orgaization** name where the project is hosted & the correct **repo name**. 
{{< /alert >}}

Then clone it to your local machine via your terminal:

```bash
git clone https://github.com/username/sandbox.git
cd sandbox
```

---

## Step 2: Initialize Directory Structure

Once inside your cloned repository run the following commands to create all required starter folders and empty files:

```bash
mkdir -p R workflows data guides .github/workflows
touch .gitignore _quarto.yml _targets.R index.qmd R/fetch_data.R workflows/example-workflow.qmd .github/workflows/deploy.yml .github/workflows/pr-preview.yml
```

*(Note: Files and folders starting with a dot—like `.gitignore` and `.github`—are hidden by default in macOS Finder and Windows File Explorer. Creating them via the terminal commands above ensures they are named accurately without a hidden `.txt` extension.)*

Or you can type `ls -la` to see the files (including the hidden files). *Note*, this will only display the files and directories in the root directory. To see contents of a subdirectory, like `.github/` you would type `ls -al .github/`.

Verify your starter folder structure by running `ls -la` (or `tree -a` if `tree` is installed). *Note*, `ls -la` will only display the files and directories in the root directory. To see contents of a subdirectory, like `.github/` you would type `ls -al .github/`/

At this stage, your directory should look like this:

```text
├── .git # contents of .git directory omitted for brevity
├── .github
│   └── workflows
│       ├── deploy.yml
│       └── pr-preview.yml
├── .gitignore
├── LICENSE
├── R
│   └── fetch_data.R
├── README.md
├── _quarto.yml
├── _targets.R
├── data
├── guides
├── index.qmd
└── workflows
    └── example-workflow.qmd
```

*(Note: The remaining folders mentioned in the overview—`renv/`, `renv.lock`, `_targets/`, `_freeze/`, and `_site/`—will be generated automatically by R and Quarto in Steps 4–6)*.

---

## Step 3: Populate `.gitignore`

Because our project combines R, `targets`, Quarto, and large bioinformatics files, GitHub's default single-language `.gitignore` templates are not sufficient. Instead, we populate the `.gitignore` file in the root directory so `git` ignores local R package libraries, intermediate pipeline caches, compiled HTML folders, and massive sequencing files.

Run the following command in your terminal to write the complete `.gitignore` rules into the empty file created in Step 2. Simply copy the code (using the copy button) and paste it directly in your terminal. 

Alternatively, you can type `nano .gitignore`, which will open a terminal text editor, then paste the lines below (without the `cat << 'EOF' > .gitignore` at the top &  `EOF` at the bottom), save, and close the file.

```bash
cat << 'EOF' > .gitignore
# --- R & RStudio ---
.Rproj.user
.Rhistory
.RData
.Ruserdata
*.Rproj

# --- renv (Ignore installed packages, keep lockfile & activation scripts) ---
renv/library/
renv/local/
renv/cellar/
renv/lock/
renv/python/
renv/staging/

# --- targets Pipeline Cache ---
_targets/

# --- Quarto Build Output (Keep _freeze/ committed!) ---
/.quarto/
/_site/

# --- External Bioinformatics Data (Hosted on Figshare) ---
data/*
!data/README.md
# --- These are project specific files, modify as needed ---
*.fasta
*.fa
*.fastq
*.fq
*.fastq.gz
*.fq.gz
*.bam
*.sam
*.vcf
*.vcf.gz

# --- OS Junk ---
.DS_Store
Thumbs.db
EOF
```

Verify that `.gitignore` was populated properly by printing its contents in the terminal:

```bash
cat .gitignore
```
> if you want to add more lines to the `.gitignore` file, run:

```bash
cat << 'EOF' >> .gitignore
*.fna
*.gb
EOF
```

*Note the use of double `>>`, which ammends the file contents instead of single `>` which overwrites the entire file from scratch.*

If you need to modify or replace existing lines in the middle of a file rather than adding to the end, the `cat` command cannot do that directly. You would use a terminal text editor like `nano .gitignore` or a stream editor like `sed`.

*(Optional)* Create a short `data/README.md` file so Git tracks the `data/` directory itself while ignoring all data files placed inside it:

```bash
echo "Raw datasets are hosted on Figshare and downloaded automatically into this folder via R/fetch_data.R." > data/README.md
```
---

## Step 4: Initialize `renv` for R Package Reproducibility

`renv` creates a project-specific R library so every collaborator uses the exact same package versions without interfering with other projects on their computer.

1. **Open R inside your project root directory** using whichever tool you prefer (avoid using `setwd()`, as `renv` needs R to start directly inside the project root so `.Rprofile` loads automatically):
   * **Option A — RStudio (Recommended):**
     1. Open RStudio.
     2. Click **File > New Project... > Existing Directory**.
     3. Click **Browse...**, select your cloned `sandbox` folder, and click **Create Project**.
     4. RStudio will create a `.Rproj` file (which we already set `.gitignore` to safely ignore) and automatically restart R inside your project root directory. *(In the future, simply double-click that `.Rproj` file to open the project.)*
   * **Option B — Positron or VS Code:**
     1. Open Positron or VS Code and select **File > Open Folder...** to open `sandbox`.
     2. Open an R terminal/console inside the editor—it will automatically start in the project root.
   * **Option C — Command-Line Terminal:**
     1. Make sure your terminal prompt is inside `sandbox` (`pwd` to verify), then type `R` and press **Enter**.


2. Initialize `renv` by running the following command in the **R Console**:

```r
renv::init()
```

Hopefully you get a message like this:

```text
The following package(s) will be updated in the lockfile:

# CRAN -----------------------------------------------------------------------
- renv   [* -> 1.3.1]

The version of R recorded in the lockfile will be updated:
- R      [* -> 4.6.2]

- Lockfile written to "~/Desktop/sandbox/renv.lock".
Restarting R session...
- Project '~/Desktop/sandbox' loaded. [renv 1.3.1]
```

*(Note: Because the project scripts are still empty, `renv` will create a baseline `renv.lock` file containing only `renv` itself, create a `renv/` folder, and update `.Rprofile` so future R sessions automatically activate this environment.)*

3. **Install the core packages** required to render Quarto documents and run pipelines into your isolated project library using `renv::install()` (omit `"targets"` and `"tarchetypes"` if you are not using `targets`):

```r
renv::install(c("targets", "tarchetypes", "rmarkdown", "knitr"))
```

*(Optional: Add any other baseline packages your team will use across workflows, such as `"tidyverse"` or `"BiocManager"`.)*

Type `Y` and press **Enter** when prompted. *(Note: `renv::install()` checks your local R cache first and links pre-compiled binaries rapidly.)*

4. Record these installed package versions into `renv.lock`:

```r
renv::snapshot()
```

If prompted to confirm updating the lockfile, type `y` and press **Enter**. Otherwise it may say something like `The lockfile is already up to date`.

(Quick note on `renv` behavior: because your project scripts are still empty, `renv` uses "implicit" snapshot mode by default, meaning `renv::snapshot()` only records packages that are explicitly referenced via `library()` or `pkg::` in your project files. Once you write `_targets.R` and `workflows/example-workflow.qmd` in **Step 6**, running `renv::snapshot()` will automatically detect `targets` and any other packages you use and add them to `renv.lock`. I will include a `renv::snapshot()` reminder at the end of Step 6 so nothing gets missed.)

5. **Verify Git tracking:** 
   * **If using RStudio / Positron / VS Code:** Switch to the built-in **Terminal** tab (next to the Console tab) and run `git status`. Keep your IDE open for the remaining steps—you can edit files directly in the editor pane or run commands in the Terminal tab.
   * **If using a standalone terminal:** Type `q()` in the R console (and enter `n` when asked to save the workspace image) to return to your shell prompt, then run `git status`.

```bash
git status
```

If everything went ok you should see a message like this in the terminal window:

```
On branch main
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.Rprofile
	.github/
	.gitignore
	R/
	_quarto.yml
	_targets.R
	index.qmd
	renv.lock
	renv/
	workflows/

nothing added to commit but untracked files present (use "git add" to track)
```

Verify that Git is tracking the right files (`renv.lock`, `.Rprofile`, and `renv/activate.R`) while ignoring the heavy `renv/library/` folder.

---

## Step 5: Configure Quarto 

The `_quarto.yml` file controls your website's navigation bar, theme, and code execution behavior. Two settings here are critical:
* `execute-dir: project`: Ensures all `.qmd` code chunks run from the project root directory (so relative paths to `_targets/` and `data/` always resolve cleanly).
* `freeze: auto`: Tells Quarto to re-run code chunks **only** when the source `.qmd` file changes locally, and reuse stored `_freeze/` results everywhere else (including GitHub Actions).

1. Populate `_quarto.yml` with the following configuration (replace `username/sandbox` with your actual GitHub username/organization and repository name). If you are using RStudio you can edit the `_quarto.yml` directly in the IDE. 

{{< alert >}}
Under `repo-url` you must change `username` to the **user/orgaization** name where the project is hosted & `sandbox` to the correct **repo name**. 
{{< /alert >}}

*If you prefer modifing the file using `cat` like we did above for the `.gitignore` file, simply add `cat << 'EOF' > _quarto.yml` at the top of the code and `EOF` at the bottom.*

```yaml {filename="_quarto.yml"}
project:
  type: website
  output-dir: _site
  execute-dir: project

execute:
  freeze: auto

website:
  title: "Reproducible Bioinformatics Workflows"
  repo-url: https://github.com/username/sandbox # <-- your user/prganization name + repo name
  repo-actions: [edit, issue]
  navbar:
    left:
      - href: index.qmd
        text: Home
      - text: "Workflows"
        menu:
          - workflows/example-workflow.qmd
      - text: "Team SOPs"
        menu:
          - guides/setup-guidebook.qmd
          - guides/daily-workflow-sop.qmd

format:
  html:
    theme: cosmo
    toc: true
    code-fold: show
```

*(Note: Once you place these two guidebooks inside the `guides/` folder, the **Team SOPs** dropdown menu in `_quarto.yml` will automatically link to them.)*

2. Populate `index.qmd` so your website has a working home page:

```markdown {filename="index.qmd"}
---
title: "Project Overview"
---

Welcome to the reproducible bioinformatics companion website for our publication. Use the **Workflows** menu above to explore our analysis pipelines, or see **Team SOPs** for instructions on contributing to this repository.
```

---

## Step 6: Set Up External Data Fetching, `_targets.R`, & First Local Render

To keep the website fast and reproducible, heavy computations and file downloads live in `R/` and `_targets.R`, while `.qmd` files load pre-computed results. *(If your project does not require `targets`, skip 6B and run your R code directly inside `workflows/example-workflow.qmd`.)*

1. Create the Figshare Data Helper (`R/fetch_data.R`)

Populate `R/fetch_data.R` with a reusable function that checks whether a dataset already exists in `data/` and downloads it from Figshare only if missing:

```r {filename="R/fetch_data.R"}
fetch_figshare_file <- function(url, dest_filename) {
  dir.create("data", showWarnings = FALSE, recursive = TRUE)
  dest_path <- file.path("data", dest_filename)

  if (!file.exists(dest_path)) {
    message("Downloading ", dest_filename, " from Figshare...")
    download.file(url = url, destfile = dest_path, mode = "wb")
  }
  return(dest_path)
}
```

2. Define the Starter Pipeline (`_targets.R`)

Populate `_targets.R` with a working starter pipeline. *(Once we  upload datasets to Figshare, uncomment the `raw_fasta_file` target and replace `YOUR_FILE_ID` with your Figshare file ID.)*

```r
library(targets)
source("R/fetch_data.R")

list(
  # Uncomment and update URL when your Figshare dataset is ready:
  # tar_target(
  #   name = raw_fasta_file,
  #   command = fetch_figshare_file(
  #     url = "https://figshare.com",
  #     dest_filename = "sequences.fasta"
  #   ),
  #   format = "file"
  # ),
  tar_target(
    name = summary_stats,
    command = {
      data.frame(
        metric = c("Total Reads", "GC Content (%)", "Contigs > 1kb"),
        value = c(1250000, 48.2, 342)
      )
    }
  )
)
```

3. Create a Starter Workflow Page (`workflows/example-workflow.qmd`)

Quarto only creates the `_freeze/` folder once it renders a `.qmd` file containing at least one executable `{r}` code chunk. Populate `workflows/example-workflow.qmd` so it loads the pre-computed `summary_stats` object from `targets`:

````markdown {filename="workflows/example-workflow.qmd"}
---
title: "Example Bioinformatic Workflow"
---

## Overview

This page demonstrates loading pre-computed results from the `targets` pipeline without re-running heavy computations during website builds.

```{r}
library(targets)
summary_table <- tar_read(summary_stats)
knitr::kable(summary_table)
```
````

4. Update `renv.lock`, Run `targets`, & Render Locally

Now that `_targets.R` and `workflows/example-workflow.qmd` reference `targets` and `knitr`, run these three commands to record those packages in `renv.lock`, execute the pipeline, and generate `_freeze/`:

1. **In your R Console:** Snapshot your newly referenced packages into `renv.lock`, then run the `targets` pipeline:

```r
renv::snapshot()
```

*(Type `Y` if prompted by `renv::snapshot()`.)*

```r
targets::tar_make()
```

2. **In your Terminal:** Render the Quarto website locally:

```bash
quarto render
```

3. **Verify the generated folders:** Run `ls -la` in your terminal and confirm that:
   * `_targets/` exists locally (and is ignored by `git status`).
   * `_site/` exists locally (and is ignored by `git status`).
   * `_freeze/` exists locally (and **appears** as an untracked folder in `git status`—this is what GitHub Actions will use to build the site!).

```bash
git status
```

```text
Your branch is up to date with 'origin/main'.

Untracked files:
  (use "git add <file>..." to include in what will be committed)
	.Rprofile
	.github/
	.gitignore
	R/
	_freeze/ # <-- notice this now appears after running git status
	_quarto.yml
	_targets.R
	index.qmd
	renv.lock
	renv/
	workflows/

nothing added to commit but untracked files present (use "git add" to track)
```

---
## Step 7: GitHub Actions & Pull Request Previews

To support both the live website and temporary Pull Request (PR) previews on GitHub Pages, GitHub Actions will publish compiled HTML files to a dedicated `gh-pages` branch.

1. Create the `gh-pages` Branch
Run these commands in your terminal to create an empty `gh-pages` branch on GitHub and return to `main`:

```bash
git checkout --orphan gh-pages
git reset --hard
git commit --allow-empty -m "Initialize gh-pages branch"
git push origin gh-pages
git checkout main
```

{{< alert >}}
Whenever you copy and paste multiple commands into the terminal, ***make sure the last command runs***  by hitting `return` again or checking that the terminal prompt is empty, like there are no commands after the prompt`$`.
{{< /alert >}}

You should see some messages like this:

```text
[gh-pages (root-commit) 35896e1] Initialize gh-pages branch
(base) sandbox: rad$ git push origin gh-pages
Enumerating objects: 2, done.
Counting objects: 100% (2/2), done.
Writing objects: 100% (2/2), 1.36 KiB | 1.36 MiB/s, done.
Total 2 (delta 0), reused 0 (delta 0), pack-reused 0
remote:
remote: Create a pull request for 'gh-pages' on GitHub by visiting:
remote:      https://github.com/username/sandbox/pull/new/gh-pages
remote:
To https://github.com/username/sandbox.git
 * [new branch]      gh-pages -> gh-pages
(base) sandbox: rad$ git checkout main
Switched to branch 'main'
Your branch is up to date with 'origin/main'.
```

2. Configure Repository Permissions & GitHub Pages

     1. Open your repository on [GitHub](https://github.com) and go to **Settings > Actions > General**.
     2. Scroll down to **Workflow permissions**, select **Read and write permissions**, and click **Save**.
   *(Note: If you are using a GitHub Organization account and these options are greyed out, an organization owner must enable workflow permissions under **Organization Settings > Actions > General**.)*
     3. In your repository, go to **Settings > Pages**.
     4. Under **Build and deployment > Source**, select **Deploy from a branch**.
     5. Under **Branch**, select **`gh-pages`** and **`/ (root)`**, then click **Save**.

*Note*: GitHub often auto-selects `gh-pages` as soon as you `push` it, and the link you see will show a `404` until Step 8 triggers the first build.

3. Populate `.github/workflows/deploy.yml` (Live Production Site)

This workflow builds and publishes the live website whenever a Pull Request is merged into `main`. The `clean-exclude: pr-preview` line ensures live deployments do not delete active Pull Request previews.

Run this command in your terminal to populate `.github/workflows/deploy.yml`:

```bash
cat << 'EOF' > .github/workflows/deploy.yml
name: Deploy Production Site

on:
  push:
    branches: [main]
  workflow_dispatch:

permissions:
  contents: write

jobs:
  build-and-deploy:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Quarto
        uses: quarto-dev/quarto-actions/setup@v2

      - name: Render Quarto Website (using _freeze)
        run: quarto render

      - name: Deploy to gh-pages branch
        uses: JamesIves/github-pages-deploy-action@v4
        with:
          folder: _site
          branch: gh-pages
          clean-exclude: pr-preview
EOF
```

4. Populate `.github/workflows/pr-preview.yml` (Pull Request Previews)

This workflow builds a temporary live preview at `https://<user-or-org>.github.io/<repo-name>/pr-preview/pr-<number>/` whenever a teammate opens or updates a Pull Request, posts the preview link in the PR comments, and deletes the preview folder once the PR is merged or closed.

Run this command in your terminal to populate `.github/workflows/pr-preview.yml`:

```bash
cat << 'EOF' > .github/workflows/pr-preview.yml
name: Deploy PR Preview

concurrency:
  group: preview-\${{ github.ref }}
  cancel-in-progress: true

on:
  pull_request:
    types: [opened, reopened, synchronize, closed]

permissions:
  contents: write
  pull-requests: write

jobs:
  deploy-preview:
    runs-on: ubuntu-latest
    steps:
      - name: Check out repository
        uses: actions/checkout@v4

      - name: Set up Quarto
        uses: quarto-dev/quarto-actions/setup@v2
        if: github.event.action != 'closed'

      - name: Render Quarto Website
        run: quarto render
        if: github.event.action != 'closed'

      - name: Deploy or Clean Up PR Preview
        uses: rossjrw/pr-preview-action@v1
        with:
          source-dir: _site
          preview-branch: gh-pages
          umbrella-dir: pr-preview
          action: auto
          comment: true
EOF
```

## Step 8: Push Initial Setup & Enable Branch Protection

1. Commit and Push to `main`

Stage, commit, and push all of your setup files (including `_freeze/` and `renv.lock`) to `main`:

```bash
git add .
git commit -m "Initialize Quarto website, renv, targets, and GitHub Actions"
git push origin main

```

```text
Enumerating objects: 29, done.
Counting objects: 100% (29/29), done.
Delta compression using up to 4 threads
Compressing objects: 100% (19/19), done.
Writing objects: 100% (28/28), 48.79 KiB | 5.42 MiB/s, done.
Total 28 (delta 1), reused 0 (delta 0), pack-reused 0
remote: Resolving deltas: 100% (1/1), done.
To https://github.com/jarrodscott/sandbox.git
   64b1be5..2444ec5  main -> main
```

2. Verify Your First Live Deployment

   1. Go to your repository on GitHub and click the **Actions** tab.
   2. You should see the **Deploy Production Site** workflow running (yellow spinning icon). Wait ~1–2 minutes until it turns into a green checkmark.
   3. Return to **Settings > Pages** and click **Visit site** (or navigate to `https://username.github.io/sandbox/`). Your Quarto website is now live!

3. Protect `main` from Accidental Direct Pushes with a Branch Ruleset. To ensure all future changes go through Pull Requests and code review:

   1. Go to **Settings > Branches** and click **Add branch ruleset** (or **Settings > Rules > Rulesets**).
   2. In **Ruleset Name**: Type `Protect main`.
   3. **Enforcement status**: Change from *Disabled* to **Active**
   4. **Target branches**: Click **Add target > Include default branch** (this automatically targets main).
   5. **Branch rules**: Scroll down to **Rules** and check:
      - Under *Branch lifecycle*: **Restrict deletions** (prevents anyone from accidentally deleting `main`)
      - Under *Branch lifecycle*: **Block force pushes**  (prevents rewriting shared commit history)
      - Under *Peer review*: **Require a pull request before merging** (leave *Required approvals* at `1` for a team, or `0` while testing solo).
   6. Click **Create** at the bottom of the page

4. Invite Collaborators    

Go to **Settings > Collaborators** (or **Collaborators and teams** for an organization), click **Add people**, and invite your teammates with **Write** access.

## 9. Testing the Pull Request

1. Create a Test Feature Branch

In your terminal (making sure you are in your project root):

```bash
git checkout main
git pull origin main
git checkout -b test/pr-preview

```

```text
Already on 'main'
Your branch is up to date with 'origin/main'.
(base) sandbox: rad$ git pull origin main
From https://github.com/jarrodscott/sandbox
 * branch            main       -> FETCH_HEAD
Already up to date.
(base) sandbox: rad$ git checkout -b test/pr-preview
Switched to a new branch 'test/pr-preview'
```

2. Make a Small Edit & Render Locally

```bash
echo -e "\n## PR Preview Test\n\nThis section was added via a test Pull Request." >> workflows/example-workflow.qmd
quarto render workflows/example-workflow.qmd
```

3. Commit & Push Your Test Branch

```bash
git add .
git commit -m "Test PR preview workflow"
git push -u origin test/pr-preview

```

4. Open the Pull Request & Inspect the Preview

   1. Go to your repository on GitHub and click the yellow **Compare & pull request** button.
   2. Click **Create pull request**.
   3. Watch the **Checks** section at the bottom of the PR—you will see **Deploy PR Preview** run (~1 minute).
   4. Once it turns green, **github-actions[bot]** will post a comment directly on your PR with a live link (`https://username.github.io/sandbox/pr-preview/pr-1/`).
   5. Click that link and navigate to **Workflows > Example Bioinformatic Workflow** to confirm your new `## PR Preview Test` heading appears on the staging site while your live production site (`https://username.github.io/sandbox/`) remains unchanged.

5. Merge & Verify Cleanup
   1. Back on the GitHub PR page, click **Merge pull request > Confirm merge**, then click **Delete branch**.
   2. Notice two automatic actions kick off in the **Actions** tab:
      - **Deploy Production Site** updates your live site with the merged change.
      - **Deploy PR Preview** automatically removes the temporary `pr-preview/pr-1/` folder from gh-pages.

```bash
git checkout main
git pull origin main
git branch -d test/pr-preview

```

6. Clean up locally:

```bash
git checkout main
git pull origin main
git branch -d test/pr-preview


```


```text
remote: Enumerating objects: 1, done.
remote: Counting objects: 100% (1/1), done.
remote: Total 1 (delta 0), reused 0 (delta 0), pack-reused 0 (from 0)
Unpacking objects: 100% (1/1), 915 bytes | 915.00 KiB/s, done.
From https://github.com/jarrodscott/sandbox
 * branch            main       -> FETCH_HEAD
   2444ec5..dbcf8f2  main       -> origin/main
Updating 2444ec5..dbcf8f2
Fast-forward
 _freeze/workflows/example-workflow/execute-results/html.json | 4 ++--
 workflows/example-workflow.qmd                               | 5 ++++-
 2 files changed, 6 insertions(+), 3 deletions(-)

 Deleted branch test/pr-preview (was 685201f).
 ```


## 10. Archiving for Publication (Zenodo Integration)

When your manuscript is ready for submission:
1. Link your public GitHub repository to [Zenodo](https://zenodo.org/) (**GitHub > Settings > GitHub** inside Zenodo).
2. Create a **Release** on GitHub (e.g., `v1.0.0`).
3. Zenodo will automatically archive the exact repository state (including `_freeze/` and `renv.lock`) and mint a permanent **DOI** to cite alongside your Figshare data DOIs in your manuscript's *Code and Data Availability* section.


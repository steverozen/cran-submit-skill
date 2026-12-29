---
name: cran-submit
description: >
  Prepare an R package for CRAN submission. Runs local CRAN-style
  checks (devtools::check with incoming feasibility), spell_check,
  url_check, goodpractice, reverse-dep check, builds the source tarball and the
  reference manual PDF, commits and pushes to trigger the project's
  R-CMD-check GitHub Actions workflow, waits for the matrix to pass,
  fills in cran-comments.md with the real CI outcome, and offers
  to call the script submit_cran_unattended.R. Triggers on
  "submit to CRAN", "prepare CRAN submission", "CRAN resubmission",
  "R CMD check for CRAN", "build the CRAN tarball".
user_invocable: true
version: 0.1.1
---

# cran-submit

Skill for preparing an R package for submission or resubmission to
CRAN. Split into a deterministic Bash driver (`scripts/check_and_build.sh`)
that runs the build/check pipeline and emits a JSON status line, and a
model-driven orchestration (this file) that handles prose edits,
commits, and waiting on CI.

## When to invoke

- "prepare a CRAN submission for this package"
- "submit &lt;pkg&gt; to CRAN"
- "CRAN resubmission" (after a declined submission)
- "build the CRAN tarball"
- "run R CMD check for CRAN"

Assume the user is the package maintainer and that the repo is on a
release branch (e.g. `v1.3.0-branch`, `develop`, or `main` / `master`
if they release from trunk).

## Workflow

### 1. Pre-flight

Read and confirm with the user:

- `DESCRIPTION` — `Package` and `Version`. If this is a resubmission
  after CRAN declined, the `Version` should be bumped (patch-level for
  a fix, minor for a new feature set).
- `NEWS.md` — the topmost entry should match the current `Version` and
  describe what changed.
- `cran-comments.md` — the "Submission" section should state why this
  is being submitted (new release vs resubmission) and what's in it.

Run `git status`. If the tree is dirty with unrelated changes, ask the
user whether to proceed or pause. Do **not** silently commit files
that aren't part of the submission.

**Confirm the GitHub workflow runs CRAN incoming-feasibility checks.**
By default `r-lib/actions/check-r-package@v2` sets
`_R_CHECK_CRAN_INCOMING_=false`, so even with `--as-cran` the CI
matrix will **not** emit NOTEs about invalid file URIs, misspelled
words, or other incoming-feasibility checks that CRAN's pretest
catches. Open `.github/workflows/R-CMD-check.yaml` and ensure the
top-level `env:` block contains:

```yaml
env:
  _R_CHECK_CRAN_INCOMING_: true
  _R_CHECK_CRAN_INCOMING_REMOTE_: true
  _R_CHECK_CRAN_INCOMING_CHECK_FILE_URIS_: true
  _R_CHECK_CRAN_INCOMING_USE_ASPELL_: true
```

The `_CHECK_FILE_URIS_` flag in particular defaults to FALSE and is what
gates the "Possibly invalid file URIs" check that bit mSigPlot 2.0.36
in its CRAN pretest.

If those are missing, add them, commit, and push **before** the
submission commit so the matrix run that gates the submission has
parity with CRAN's pretest. Without this, §4's NOTE-grep will report
green even when CRAN won't.

If the workflow file itself is missing (no
`.github/workflows/R-CMD-check.yaml`), the driver script in §2 will
scaffold one via `usethis::use_github_action("check-standard")` and
inject the four `_R_CHECK_CRAN_INCOMING_*` env vars. Confirm the new
file looks right (the `usethis` template covers macOS / Windows /
Ubuntu × release / devel / oldrel-1) and stage it with the
submission commit in §3.

### 2. Run the driver script

```sh
~/.claude/skills/cran-submit/scripts/check_and_build.sh <pkg-dir>
```

The script runs **lint_docs.R** first (static CRAN policy checks that
`devtools::check()` does not catch: `\dontrun{}` in examples, single-quoted
acronyms in the Description field, malformed reference links, and live
debugging calls such as `browser()` — hard fails on any hit), then document,
spell_check, url_check, goodpractice,
`devtools::check(cran = TRUE, incoming = TRUE, remote = TRUE,
error_on = "note")`, reverse-dep detection (with opt-in `revdep_check`
if any downstream packages exist), builds the source tarball, and builds
the reference manual PDF.

Parse the **final line** of stdout — it is a JSON object with fields:

```json
{"pkg":"cosmicsig","version":"1.3.1",
 "tarball":"/home/steve/github/cosmicsig_1.3.1.tar.gz",
 "manual":"/home/steve/github/cosmicsig_1.3.1.pdf",
 "errors":0,"warnings":0,
 "notes_stable":1,"notes_devel":1,
 "revdeps":0,"spell_hits":0,"url_hits":0,
 "rdevel":"ran","goodpractice":"0"}
```

If errors or warnings > 0, the script already exited non-zero; surface
the last ~60 lines of the R check log and stop. Don't commit anything.

`notes_stable` / `notes_devel` count the NOTEs reported by each check.
Look at the actual NOTE text in the stderr log:

- A single "New submission" NOTE on a first-ever release is expected
  and unavoidable — proceed.
- Misspelled-words NOTEs for domain-specific terms can be silenced by
  adding the word to `.aspell/<pkg>.rds`; review whether each flagged
  word is actually a typo.
- Other NOTEs (invalid file URIs, license, package size, etc.) usually
  block CRAN acceptance — fix and re-run.

If you proceed with NOTEs, document them in `cran-comments.md` (see §5).

The `rdevel` field reports the R-devel pass:
- `"ran"` — R-devel was on `$PATH` and produced a clean check (good).
- `"failed"` — R-devel emitted a NOTE/WARNING/ERROR; the script already
  exited non-zero. The user must fix before continuing.
- `"missing"` — `Rscript-devel` is not installed. The local check is
  weaker than CRAN's pretest. Tell the user how to install it (the
  driver prints the exact `apt install` + `ln -sf` lines on stderr) and
  ask whether to proceed anyway. CRAN-blocking R-devel-only NOTEs (e.g.
  invalid file URIs in README) will then only be caught at §4's CI scan.

The `goodpractice` field reports `goodpractice::gp()`, which makes checks
R CMD check does not: test coverage, cyclomatic complexity, dependency
hygiene, and the lintr and rcmdcheck families. It does **not** check for
`browser()` or other debugging calls — verified against its 63 checks and by
running it on a package containing a live `browser()`, which it did not
mention. That gap is why `lint_docs.R` check 4 exists.

- `"0"` — nothing flagged.
- `"N"` — N checks flagged; the driver printed the report to stderr. These
  are style opinions, not CRAN policy, so they are **advisory and never
  fatal**. Show them to the user and let them decide. Test coverage and line
  length in particular are often deliberate.
- `"missing"` — not installed. Mention `install.packages("goodpractice")`
  and proceed. Nothing is lost for debugging calls, which `lint_docs.R`
  catches on its own.
- `"failed"` — `gp()` errored. Not a blocker; proceed.

**Why this is here.** `R CMD check --as-cran` never mentions `browser()`,
verified by running it on a minimal package containing one: codetools treats
it as an ordinary function call, so nothing in the standard checks looks for
it. mSigSpectra 0.1.3 shipped a live `browser()` to CRAN this way. Worse,
`browser()` does not stop a non-interactive run — it prints `Called from:`
and execution continues — so a guard written as `browser()` falls through and
returns whatever the function reaches next, which in that case silently
classified an insertion as a deletion. `lint_docs.R` check 4 now hard-fails
on `browser()`, `debug()`, `debugonce()`, `recover()` and `trace()`. It is
the only check in this skill, or in goodpractice, that looks for them.

If `spell_hits > 0` or `url_hits > 0`, show the reported hits to the
user. These are not auto-fatal but usually block CRAN acceptance —
let the user decide whether to fix them before continuing.

### 3. First commit + push (triggers CI)

Stage the package changes (**not** `cran-comments.md` yet):

```sh
git add DESCRIPTION NEWS.md R/ man/ <any other package files changed>
git commit -m "v<version>: <one-line summary>"
git push origin <current-branch>
```

The project's `R-CMD-check.yaml` will fire on the push.

### 4. Wait for CI to go green AND scan for NOTEs

Get the run ID of the just-triggered matrix:

```sh
gh run list --branch <current-branch> --limit 1 \
  --json databaseId -q '.[0].databaseId'
```

Then watch it:

```sh
gh run watch <run-id> --exit-status
```

On failure: surface the failing job's log (`gh run view <id> --log-failed`)
and stop.

On success, **do not proceed yet** — `r-lib/actions/check-r-package@v2`
defaults to `error-on: warning`, so NOTEs do **not** fail the matrix.
A green ✓ can still hide a CRAN-blocking NOTE (e.g. R-devel's "Possibly
invalid file URI" check, or "Possibly misspelled words"). Scan the log
explicitly:

```sh
LOG=/tmp/cran-submit-ci-<run-id>.log
gh run view <run-id> --log > "$LOG"
grep -nE \
  'Status: .*NOTE|^\* checking .*\.\.\. NOTE|Possibly misspelled|Possibly invalid file URI|Found the following \(possibly\) invalid' \
  "$LOG"
```

(GH Actions logs expire, so this must run while the run is recent — it
always is at this step.)

If the grep returns matches, the matrix produced NOTEs even though it
passed. The streamed log only shows the summary line ("Status: 1 NOTE /
See ...00check.log for details") — the NOTE body lives in
`00check.log`, which `r-lib/actions/check-r-package@v2` only uploads on
failure. So you have two options to surface the body:

1. **Print the per-job HTML URLs** for the user to click through:
   ```sh
   gh run view <run-id> --json jobs \
     -q '.jobs[] | select(.conclusion=="success") | "\(.name): \(.url)"'
   ```
   Each job page shows the full `00check.log` inline.
2. **Re-trigger the matrix with `upload-results: always`** (a one-line
   workflow tweak — see pre-flight) so the next run uploads artifacts
   that can be grepped locally:
   ```sh
   gh run download <run-id> -D /tmp/cran-ci-artifacts-<run-id>
   grep -rnE \
     'Possibly misspelled|Possibly invalid file URI|Found the following \(possibly\) invalid' \
     /tmp/cran-ci-artifacts-<run-id>/
   ```

Then ask the user via `AskUserQuestion` whether to (a) abort and fix, or
(b) document the NOTE(s) in `cran-comments.md` and submit anyway. **Do
not auto-continue.**

If the grep returns nothing, proceed to §5.

### 5. Fill in cran-comments.md

Edit the **R CMD check results** section of `cran-comments.md` to
reflect reality. Template:

```markdown
## R CMD check results

0 ERRORs, 0 WARNINGs, 0 NOTEs across all five environments listed
above (run <run-url>), and 0 ERRORs / 0 WARNINGs / 0 NOTEs on a local
`R CMD check --as-cran` run on the built tarball (with the CRAN
incoming-feasibility check enabled).
```

If `spell_hits` / `url_hits` were non-zero and the user chose to
submit anyway, mention them here explicitly so CRAN reviewers aren't
surprised.

If §4's CI-log scan surfaced any NOTEs the user chose to submit with,
add a "## Notes seen on CI" subsection to `cran-comments.md`,
quoting the matched lines verbatim and explaining why they're
acceptable (or why they cannot be eliminated). CRAN reviewers will see
the same NOTEs in their pretest, so acknowledging them up front avoids
a back-and-forth.

Commit and push with `[skip ci]` so the matrix doesn't re-run for a
comments-only change:

```sh
git add cran-comments.md
git commit -m "Record CI results in cran-comments

[skip ci]"
git push origin <current-branch>
```

(The tarball built in step 2 is unaffected by this edit — `cran-comments.md`
is in `.Rbuildignore` on any well-formed R package.)

### 6. Submit

Use `AskUserQuestion` to ask: "Run `submit_cran_unattended.R` now to
upload `<tarball>` to CRAN?" with options:

1. **Yes, submit now** (recommended)
2. **No, I'll submit manually**

Submitting is low-risk: CRAN sends a confirmation email to the
maintainer (`cre` role in `Authors@R`); the submission only proceeds
if the maintainer clicks the link within 7 days. Nothing on CRAN
changes before that click.

If the user picks **Yes**, run:

```sh
Rscript ~/.claude/skills/cran-submit/scripts/submit_cran_unattended.R <pkg-dir>
```

This wraps `devtools::submit_cran()` with `assignInNamespace("yesno",
function(...) FALSE, ns = "devtools")` to bypass all the
randomly-shuffled `yesno()` prompts (e.g. "Is your email address X?",
"Ready to submit ... to CRAN?", and any further confirmation
prompts). It rebuilds the tarball with manual into `tempdir()`,
uploads to CRAN's intake, writes `CRAN-SUBMISSION` (version + date +
SHA) to the package root on success, and prints a banner reminding
the maintainer to check email for the confirmation link.

After the script returns, surface its banner to the user verbatim and
remind them: **check the maintainer's inbox for the CRAN
confirmation email and click the link within 7 days, or the
submission is discarded.**

If the user picks **No** (or the unattended script fails — proxy,
TLS, devtools install issues), tell them they can either:

- Run `devtools::submit_cran()` interactively from the package root
  and answer each `yesno()` prompt manually. (Each call shuffles
  three "no" variants and one "yes" — read every option each time.)
- Or upload `<tarball path>` manually at
  https://cran.r-project.org/submit.html. The Name and Email fields
  on the form must match `Authors@R` (`cre` role) in `DESCRIPTION`
  exactly.
- **Manual PDF:** `<manual path>` — keep locally for your records;
  CRAN will build its own.
- **CRAN will email the maintainer** (the `cre` role in `Authors@R`)
  with the submission-confirmation link. Click it within 7 days.
- **After CRAN acceptance:**
  - `git tag v<version> && git push origin v<version>`
  - Merge the release branch into `master` (`gh pr create --base
    master --head <release-branch> --title "Release v<version>"`). If
    the project has a pkgdown deployment workflow on `master`, the
    merge re-publishes the package website.
- **If CRAN requests changes:** fix, bump the patch version
  (`1.3.1` → `1.3.2`), update `NEWS.md` and the "Submission" section
  of `cran-comments.md`, and re-invoke this skill.

## Manual dry-run of the driver

To sanity-check the driver script alone without triggering any commit:

```sh
bash ~/.claude/skills/cran-submit/scripts/check_and_build.sh \
  /path/to/your/pkg
```

The final line of stdout is the JSON status. All logs go to stderr,
so you can capture just the JSON with:

```sh
bash .../check_and_build.sh /path/to/pkg 2>/dev/null | tail -1
```

## Assumptions

- `R` and `Rscript` are on `$PATH`.
- **R-devel is highly recommended** (but optional). CRAN's pretest
  runs under R-devel and surfaces strictness checks stable R does
  not. The driver auto-detects `Rscript-devel` on `$PATH` and runs a
  second `devtools::check()` pass under it; if it's missing the
  driver still works but emits `"rdevel":"missing"` and prints an
  install hint. Posit publishes a daily R-devel deb for Ubuntu
  noble (24.04) — install on Debian/Ubuntu/Zorin with:
  ```sh
  sudo apt install -y https://cdn.posit.co/r/ubuntu-2404/pkgs/r-devel_1_amd64.deb
  sudo ln -sf /opt/R/devel/bin/R       /usr/local/bin/R-devel
  sudo ln -sf /opt/R/devel/bin/Rscript /usr/local/bin/Rscript-devel
  R-devel -e 'install.packages(c("devtools","urlchecker","desc","rcmdcheck"))'
  ```
  (`rig add devel` works on stock Ubuntu but not on Zorin OS, since
  rig's r-hub-API resolver doesn't recognise the `zorin-N` distro
  string and `rig add` has no `--platform` override. The deb above
  is what `rig` would have downloaded, just installed by hand.)

  **pixi/conda-forge cannot install R-devel.** conda-forge ships
  numbered R releases (`r-base=4.5.x`, etc.) but no `r-devel`
  channel; R-devel snapshots aren't built by conda-forge.
  `mamba install -c conda-forge r-devel` will fail with
  `PackagesNotFoundError`. If you're in a pixi project, install
  R-devel system-wide via the deb above and call
  `Rscript-devel` from outside the pixi shell.
- `devtools`, `urlchecker`, `desc` are installed (`urlchecker` is
  optional — the script skips the URL check if it's missing).
- `goodpractice` is optional. When absent the driver reports
  `"goodpractice":"missing"` and continues.
- `revdepcheck` is installed **if** the package has reverse
  dependencies on CRAN.
- `gh` is authenticated and the current working directory is inside a
  git repo with a GitHub remote named `origin`.
- The project has an `R-CMD-check.yaml` Actions workflow that runs on
  pushes to the current branch (the r-lib/actions reference matrix is
  ideal).

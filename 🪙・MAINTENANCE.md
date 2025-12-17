# MAINTENANCE — Release v0.0.1

**Status**

* Tag `v0.0.1`
* Maintenance changes have been applied locally and committed to `main`.

## Executive Summary

Functional and quality maintenance has been performed on the Exe1 repository. Objectives met locally:

* Normalized package names and test paths to `iso2.exe1`.
* Fixed `package` declarations in affected files.
* Generated quality reports with `mvn clean site` and packaged the final site in `site-comparison/after.zip`.
* Added maintenance documentation and issue management script.

## Main Changes

* Normalized packages and moved/renamed files under:
* `src/main/java/iso2/exe1/...`
* `src/test/java/iso2/exe1/...`


* Added `package-info.java` for `iso2.exe1` and `iso2.exe1.domain`.
* Added script: `scripts/gh-issues-exe1.ps1`.
* Added report: `docs/Maintenance-Exe1.md` (this file).
* Created final site snapshot: `site-comparison/after.zip`.

## Relevant Commits

* `af4b8ef` Normalize packages to lowercase; add package-info-ready structure
* `daee24f` Remove legacy uppercase files and normalize packages
* `32cac32` Fix merged-case files: keep lowercase package versions
* `bcef1df` chore(maintenance): add Maintenance-Exe1 docs, scripts and site comparison
* `05fa2bb` chore(maintenance): add package-info for iso2.exe1 packages to satisfy Checkstyle

## Current Diagnostic Status (Local)

* Tests (Surefire): 1 test executed — `Tests run: 1, Failures: 0, Errors: 0` (see `target/surefire-reports/TEST-iso2.exe1.AppTest.xml`).
* Checkstyle: 47 errors detected in 2 files. Full report at `target/site/checkstyle.html`.
* Most frequent issues: missing Javadoc on public elements, `LineLength`, `MagicNumber`, non-`final` parameters, `HiddenField`, `LeftCurly`.


* PMD: no critical issues detected during quick inspection; see `target/site/pmd.html`.
* JaCoCo: `target/jacoco.exec` generated, but instrumentation failed with JDK 25 (version incompatibility). Recommendation: run CI with JDK 17 or update JaCoCo to a version compatible with JDK 25.

## Metrics Summary (Local)

* Checkstyle errors (after): 47
* PMD: no local critical alerts
* JaCoCo: coverage present but with unreliable instrumentation under JDK 25

## Artifacts Produced

* `target/site/` — local reports (open `target/site/index.html`).
* `site-comparison/after.zip` — generated final site snapshot.

## Related Issues (Summary)

* ISSUE-1: Fix test / package name mismatches — (resolved locally)
* ISSUE-2: Complete remaining Checkstyle fixes — (pending)
* ISSUE-3: Re-enable SpotBugs / FindBugs analysis — (logged)
* ISSUE-4: Obtain reliable coverage reports (JaCoCo/JDK) — (logged)

## How to Reproduce Locally

From the repository root:

```powershell
Set-Location -LiteralPath'
mvn -B -DskipTests=false clean test
mvn -B clean site
# then open target/site/index.html in the browser

```

## Report Locations

* Checkstyle: `target/site/checkstyle.html`
* PMD: `target/site/pmd.html`
* JaCoCo aggregate: `target/site/jacoco/index.html` (may be incomplete under JDK 25)
* Surefire report: `target/site/surefire-report.html`
* Raw surefire xml: `target/surefire-reports/TEST-iso2.exe1.AppTest.xml`

## Files Modified in this Maintenance

* `src/main/java/ISO2/Exe1/App.java` — package/style adjustments
* `src/main/java/ISO2/Exe1/Domain/CustomDate.java` — package/style adjustments
* `src/test/java/iso2/exe1/AppTest.java` — test package normalization
* `src/main/java/iso2/exe1/package-info.java` — added
* `src/main/java/iso2/exe1/domain/package-info.java` — added
* `scripts/gh-issues-exe1.ps1` — added
* `docs/Maintenance-Exe1.md` — this report
* `site-comparison/after.zip` — final site snapshot

## Recommended Next Steps

1. Fix the 47 Checkstyle errors (prioritize Javadoc, `LineLength`, remove trailing spaces, and resolve hidden parameters). Estimated time: short.
2. Decide JaCoCo/JDK strategy: run CI with JDK 17 (recommended) or update JaCoCo.
3. Re-enable SpotBugs after toolchain update.
4. Finalize release: push commits (if not already done), push tag, and create the release on GitHub.

## Publish Release (Commands)

Run from the repo root when you want to publish the release (requires authenticated `gh`):

```powershell
git add docs scripts site-comparison
git commit -m "chore(maintenance): add Maintenance-Exe1 docs, scripts and site comparison" || Write-Host "No changes to commit"
git push origin HEAD
git tag -a v0.0.1 -m "Release v0.0.1"
git push origin v0.0.1
gh release create v0.0.1 --title "v0.0.1" --notes-file docs/Maintenance-Exe1.md --target main

```
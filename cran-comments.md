## Submission

This is a major update of rlibkriging (2.0-0), based on libKriging 2.0.0. The
current CRAN version is 1.2-3.

It changes defaults, fitted results and some arguments. All these changes are
listed in `NEWS.md`, under "Breaking changes", with a link to a migration guide.

## Test environments

* local: Ubuntu 24.04, R 4.6.2 (`R CMD check --as-cran --no-manual`)
* GitHub Actions (`R CMD check --as-cran --no-manual`): Ubuntu, macOS (Apple
  Silicon) and Windows Server, each with R release, R-devel and R oldrel-1. The
  same source package, built with R release, is checked everywhere.

## R CMD check results

0 errors | 0 warnings | 0 notes (local)

The installed package size is reported as INFO only: rlibkriging bundles the
'libKriging' C++ library and its C++ dependencies (Armadillo and lbfgsb) as
source and static libraries, as in the previous CRAN releases. There is no
run-time download.

## Reverse dependencies

We checked the one reverse dependency on CRAN, DiceView 4.0 (Suggests), with
`R CMD check` against this version: Status OK.

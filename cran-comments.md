This patch fixes the CRAN check failures in fuzzr 0.2.2 caused by
purrr::cross() becoming defunct in purrr 1.3.0. The public API is unchanged.

## R CMD check results

I checked fuzzr_0.2.3.tar.gz with win-builder on Windows and
R CMD check --as-cran on macOS and Linux.

* Windows Server 2022 x64, R-devel r91107 (win-builder) — 0 errors,
  0 warnings, 0 notes.
* macOS arm64, R 4.6.2, purrr 1.3.0 — 0 errors, 0 warnings, 0 notes.
* Ubuntu 24.04 arm64, R 4.6.2, purrr 1.3.0 (--no-manual) — 0 errors,
  0 warnings, 0 notes.
* Debian x86_64, R-devel r91079, purrr 1.2.2 (--no-manual) — 0 errors,
  0 warnings, 0 notes.
* macOS arm64, R 4.5.2, purrr 1.3.0 — 0 errors, 0 warnings, 0 notes.

The existing test suite also passed with purrr 1.0.0, the minimum
supported version.

## Reverse dependencies

I ran R CMD check on date4ts 0.1.2, the sole reverse dependency
(Suggests), with both fuzzr 0.2.2 and 0.2.3 on macOS with R 4.5.2 and
purrr 1.3.0. Both checks passed with 85 tests passing and none skipped.

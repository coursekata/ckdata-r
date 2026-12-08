# ckdata has moved

The ckdata R package now lives in [coursekata/ckdata](https://github.com/coursekata/ckdata), and this repository is no longer updated.

## Installation

Install the current release from CourseKata's R-universe:

```r
install.packages("ckdata", repos = c(
  coursekata = "https://coursekata.r-universe.dev",
  CRAN = "https://cloud.r-project.org"
))
```

The [installation guide](https://github.com/coursekata/ckdata/blob/main/docs/installation.md) covers binaries, Linux repository URLs and configuration. `pak::pak("coursekata/ckdata-r")` installs the last version published here, which receives no fixes.

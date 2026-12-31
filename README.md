# GBeurier.r-universe.dev

[R-universe](https://r-universe.dev) registry for public R packages in the
[nirs4all ecosystem](https://github.com/GBeurier).

`packages.json` selects the source repositories built and published at
**https://gbeurier.r-universe.dev**:

| Package | Description |
|---|---|
| **n4m** | Portable Methods engine over the libn4m C ABI |
| **pls4all** | PLS subset of the same Methods source |
| **nirs4allformats** | Rust-backed spectroscopy file readers for R |
| **nirs4allio** | Dataset assembly over the IO and Formats owners |
| **dagml** | R binding for the DAG-ML execution contracts |
| **dagmldata** | R surface for DAG-ML typed data contracts |
| **nirs4alldatasets** | Curated NIRS reference dataset catalog |
| **nirs4all** | End-user R pipeline package from `nirs4all-r` |

Each package uses the repository and subdirectory declared in `packages.json`.
Existing `.prepare` hooks stage native sources where the package needs them.
The versions below are declared by the selected source `DESCRIPTION` files;
they do not establish that every binary platform has finished building.

| R package | Selected source version | Registry reference |
|---|---|---|
| n4m | 1.11.0 | `936ffbbdb51cd3a0396040f57b9b39855d1947c2` |
| pls4all | 1.11.0 | `936ffbbdb51cd3a0396040f57b9b39855d1947c2` |
| nirs4allformats | 0.6.0 | `58341c932117d5ed1738ffb1483fa0c11b3d857a` |
| nirs4allio | 0.8.1 | `904459b414334bd70cd61c59ae08d59f5e8512bb` |
| dagml | 0.13.0 | `707138fbca1a99f82ba74a10af4c21f22b3d2a3f` |
| dagmldata | 0.4.0 | `15158873a3034f3e8213be895483533ee5d780db` |
| nirs4alldatasets | 0.6.0 | `2b2ecdb92d176fd0bfed6e96f1dd76626604f4bb` |
| nirs4all | 0.12.0 | `57385c90267c8f7af73c58bb45de023f537e540f` |

The registry pins each source by commit. The two Methods packages share
the same release commit. For dagmldata 0.4.0, the commit following the
release tag locks the published DMD 0.4.0 crates for the R package.

Actual published versions, source commits and platform results are available on
the [build dashboard](https://gbeurier.r-universe.dev/builds) and each package's
API, for example [n4m](https://gbeurier.r-universe.dev/api/packages/n4m) and
[nirs4all](https://gbeurier.r-universe.dev/api/packages/nirs4all). Source
availability is distinct from successful Linux, macOS and Windows distribution.
Native HTTPS certificate checks remain enabled. WebR retains local cache
verification and preparation; host transport stages new network resources.

## Install

```r
install.packages("n4m",
  repos = c("https://gbeurier.r-universe.dev", "https://cloud.r-project.org"))

install.packages("pls4all",
  repos = c("https://gbeurier.r-universe.dev", "https://cloud.r-project.org"))

install.packages("nirs4allformats",
  repos = c("https://gbeurier.r-universe.dev", "https://cloud.r-project.org"))

install.packages("nirs4all",
  repos = c("https://gbeurier.r-universe.dev", "https://cloud.r-project.org"))
```

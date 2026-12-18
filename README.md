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
| n4m | 1.10.0 | `0f37c1918a3eadaad09c9031850056e8020bd644` |
| pls4all | 1.10.0 | `0f37c1918a3eadaad09c9031850056e8020bd644` |
| nirs4allformats | 0.5.0 | `c281586ec152840831282fd445cebbaf4540d373` |
| nirs4allio | 0.6.1 | `5e65d9886caa5703506d5b7238c415c9ed58b8b5` |
| dagml | 0.12.0 | `1b300b5ddaf4351c0d8de2bd10d1433382dd04bf` |
| dagmldata | 0.3.1 | `83ba0e6d79ad26a0f7bb320605609069f73b8f44` |
| nirs4alldatasets | 0.4.0 | `74bd2c6a21d344771efa0c23695216e667daba6b` |
| nirs4all | 0.10.0 | `24fdad9965395ea8df1c3dd4efe1e174c7fa3067` |

Formats, IO, DAG-ML and the R SDK use their release tag commits. For
dagmldata 0.3.1 the selected commit follows the release tag and refreshes
the standalone Rust dependency lock for the R package. It selects the
published DMD 0.3.1 crates and serde_json 1.0.157. The owner R workflows
and the R-universe platform builds report their own results.

Both Methods packages use the same explicit commit. The other entries also use
explicit commits or release tags; none implicitly follows a default branch.
These references select R source packages and do not replace PyPI, npm or
crates.io artifacts or move the package repositories' Main branches.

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

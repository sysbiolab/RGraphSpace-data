# RGraphSpace-data

Example datasets for the vignettes of
[RGraphSpace](https://github.com/sysbiolab/RGraphSpace) and
[RGraphSpaceExperiment](https://github.com/sysbiolab/RGraphSpaceExperiment):
regions of interest from a Visium HD colorectal cancer section, ready to load
as `GraphSpaceExperiment` objects.

Each dataset is a single `.RData` file. Download it from the
[v1 release](https://github.com/sysbiolab/RGraphSpace-data/releases/tag/v1),
or load it directly in R with the code under Usage.

## Datasets

| File | Object | Contents | Used in |
|---|---|---|---|
| `gs_spatial_roi1.RData` | `gse_roi1` | A region of interest, with cell outlines, tissue image, counts and logcounts | Spatial-segmented data vignette; downstream analysis vignette |
| `gs_spatial_roi2.RData` | `gse_roi2` | A second region of interest of the same section, with the same content | Spatial-segmented data vignette |

## Usage

```r
library(RGraphSpaceExperiment)

url <- paste0("https://github.com/sysbiolab/RGraphSpace-data/releases/download/",
  "v1/gs_spatial_roi1.RData")
f <- tempfile(fileext = ".RData")
download.file(url, f, mode = "wb")
load(f)   # loads 'gse_roi1'
```

For the second region, use `gs_spatial_roi2.RData`, which loads `gse_roi2`.

## Source and terms

Both files are derived from the 10x Genomics Visium HD human colorectal cancer
dataset (Oliveira et al., 2025), retrieved via
[OSTA](https://bioconductor.org/books/release/OSTA/). They are distributed
under the same terms as the original data.

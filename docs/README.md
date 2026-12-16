# LOLA

<img src="img/LOLA-logo.png" alt="LOLA logo" width="300" class="img-white-bg"/>

LOLA is an R package that tests genomic region sets for enrichment against a database of other region sets. You can think of it as testing your BED file (your regions of interest) against many other BED files from previous studies, to see which ones overlap it more than you would expect by chance. This lets you draw connections between new data and the growing public databases. The name stands for *Locus Overlap Analysis*.

## Installing

You can install the release version of LOLA from Bioconductor like this:

```r
if (!requireNamespace("BiocManager", quietly=TRUE))
    install.packages("BiocManager")
BiocManager::install("LOLA")
```

## Where to look

- [Getting started](articles/gettingStarted.md) runs a small analysis with the sample data that comes with the package. Start here.
- [Using LOLA Core](articles/usingLOLACore.md) tests real region sets against the LOLA Core database.
- [Choosing a universe](articles/choosingUniverse.md) explains the background set, which is the hardest choice in a LOLA analysis.
- [runLOLA](reference/runLOLA.md) is the main function. The Reference section of the sidebar lists the others.

## Downloading region databases

LOLA comes with a tiny example database. For a real analysis, you can download LOLA Core, or find out how to build your own database, at [databio.org/regiondb](http://databio.org/regiondb).

## Using LOLA from gtars

The `gtars` R package has its own version of LOLA, written in Rust. It uses the same database format and nearly the same function names, so most scripts need only small changes. You install it from GitHub, and you need Rust on your computer to build it. See [LOLA enrichment in R](https://docs.bedbase.org/gtars/r/lola/) in the gtars documentation.

## Links

- [LOLA at Bioconductor](https://bioconductor.org/packages/LOLA/)
- [Source code on GitHub](https://github.com/databio/LOLA)
- [LOLA paper](https://doi.org/10.1093/bioinformatics/btv612), Sheffield and Bock (2016), *Bioinformatics*

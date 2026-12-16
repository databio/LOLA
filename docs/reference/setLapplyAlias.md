# setLapplyAlias

To make parallel processing a possibility but not required,

## Description

To make parallel processing a possibility but not required,
I use an lapply alias which can point at either the base lapply
(for no multicore), or it can point to mclapply,
and set the options for the number of cores (what mclapply uses).
With no argument given, returns intead the number of cpus currently selected.

## Usage

```r
setLapplyAlias(cores = 0)
```

## Arguments

* `cores`: Number of cpus

## Value

None

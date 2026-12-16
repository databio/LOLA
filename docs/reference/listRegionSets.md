# listRegionSets

Lists the region sets for given collection(s) in a region database on disk.

## Description

Lists the region sets for given collection(s) in a region database on disk.

## Usage

```r
listRegionSets(regionDB, collections = NULL)
```

## Arguments

* `regionDB`: File path to region database
* `collections`: (optional) subset of collections to list

## Value

a list of files in the given collections

## Examples

```r
dbPath = system.file("extdata", "hg19", package="LOLA")
listRegionSets(dbPath)
```

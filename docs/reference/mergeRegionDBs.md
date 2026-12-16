# mergeRegionDBs

Given two regionDBs, (lists returned from loadRegionDB()),

## Description

Given two regionDBs, (lists returned from loadRegionDB()),
This function will combine them into a single regionDB. This
will enable you to combine, for example, LOLA Core databases
with custom databases into a single analysis.

## Usage

```r
mergeRegionDBs(dbA, dbB)
```

## Arguments

* `dbA`: First regionDB database.
* `dbB`: Second regionDB database.

## Value

A combined regionDB.

## Examples

```r
dbPath = system.file("extdata", "hg19", package="LOLA")
regionDB = loadRegionDB(dbPath)
combinedRegionDB = mergeRegionDBs(regionDB, regionDB)
```

# readCollectionAnnotation

Read collection annotation

## Description

Read collection annotation

## Usage

```r
readCollectionAnnotation(dbLocation, collections = NULL)
```

## Arguments

* `dbLocation`: Location of the database
* `collections`: Restrict the database loading to this list of collections.
Leave NULL to load the entire database (Default).

## Value

Collection annotation data.table

## Examples

```r
dbPath = system.file("extdata", "hg19", package="LOLA")
collectionAnno = readCollectionAnnotation(dbLocation=dbPath)
```

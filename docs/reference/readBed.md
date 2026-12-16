# readBed

Imports bed files and creates GRanges objects, using the fread()

## Description

Imports bed files and creates GRanges objects, using the fread()
function from data.table.

## Usage

```r
readBed(file)
```

## Arguments

* `file`: File name of bed file.

## Value

GRanges Object

## Examples

```r
a = readBed(system.file("extdata", "examples/combined_regions.bed",
package="LOLA"))
```

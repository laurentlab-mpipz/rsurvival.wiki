# `CensorLowDepth`: A function to replace genotype data with low depth by NA

## Description


 A function to replace genotype data with low depth by NA


## Usage

```r
CensorLowDepth(gt, dp, min.depth, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```gt```     |     A dataframe to process (e.g. a genotype dataframe)
```dp```     |     A dataframe from which the depth of `gt` will be extracted (e.g. a depth dataframe)
```min.depth```     |     Integer. The minimum depth of each `gt` cells, under wich the data will be replaced by NA
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution

## Value


 A list of dataframes.
 `list$gt` is `gt` with NA instead of the data with low depth.
 `list$dp` is `dp` with NA instead of the low values of depth.


## Examples

```r 
 censorLowDepth(genotype, depth, 4)
 censorLowDepth(genotype, depth, 4, verbose = FALSE)
 ``` 


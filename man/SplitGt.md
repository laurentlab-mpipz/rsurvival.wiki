# `SplitGt`: A function to split a genotype matrix two genotype matrix according to a
 logical vector

## Description


 A function to split a genotype matrix two genotype matrix according to a
 logical vector


## Usage

```r
SplitGt(gt, survival, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```gt```     |     The original genotype matrix to split
```survival```     |     A logical vector for splitting the data into two gt matrix. The length of the vector must match the number of samples in the gt matrix.
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A list of genotype matrix.
 `list$alive` is the gt matrix containing the samples which position
 corresponds with a TRUE in the `survival` vector.
 The other samples are contained in `list$dead` as an other gt matrix


## Examples

```r 
 SplitGt(gt, c(TRUE, TRUE, FALSE, ...))
 SplitGt(gt, survival.vector, verbose = FALSE)
 ``` 


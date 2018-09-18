# `CalcOddedPick`: A function to calculate the number of picked lives per categories of samples
 according to MWNCHypergeo model.

## Description


 A function to calculate the number of picked lives per categories of samples
 according to MWNCHypergeo model.


## Usage

```r
CalcOddedPick(variant, survival, n = 10, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```variant```     |     The odded variant vector
```survival```     |     A survival vector
```n```     |     Number of life vectors to be generated (default is 10)
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A list. list$odded.lives is a matrix containing a number of survivors per
 categories (e.g. list$odded.lives row names could be "HOMOREF", "HOMOALT",
 ...) with `n` column, each time generated with the same input values.
 list$odded.samples are the index of the samples belonging to each categories
 (e.g. list$odded.samples$HETERO could be c(1, 3, 8, 14))


## Seealso


 For more detail, see `link{IterRandPick}` which binds this
 function


## Examples

```r 
 CalcOddedPick(variant, survival)
 CalcOddedPick(variant, survival, n = 1000)
 CalcOddedPick(variant, survival, verbose = FALSE)
 ``` 


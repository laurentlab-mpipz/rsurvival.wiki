# `PermutRandSurv`: A function to calculate probabilities of neutral model and positive
 selection model from a genotype matrix whit a randomly shuffled survival
 vector

## Description


 A function to calculate probabilities of neutral model and positive
 selection model from a genotype matrix whit a randomly shuffled survival
 vector


## Usage

```r
PermutRandSurv(gt, survival, odded.lives = NULL, odded.samples = NULL,
  verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```gt```     |     A genotype matrix
```survival```     |     A survival vector to shuffle
```odded.lives```     |     Optional. A vector containing a number of lives for each categories of `odded.samples` (e.g. c("HETERO" = 32, "HOMOREF" = 18, ... ))
```odded.samples```     |     Optional. A list of vectors containing index for each odded sample categories. (e.g. list$HETERO could be c(1,3,7,45,141))
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A data frame of frequencies and probabilities, one snp per row.


## Seealso


 For more detail, see `link{AnalyseSplittedExpt}` which this function
 bind.


## Examples

```r 
 PermutSurv(gt, c(TRUE, TRUE, FALSE, ...))
 PermutSurv(gt, survival, verbose = FALSE)
 PermutSurv(gt, survival, odded.lives = c("HETERO" = 32, "HOMOREF" = 18, ...
 ), odded.samples = list("HETERO" = c(1,3,7,45,141), ...)))
 ``` 


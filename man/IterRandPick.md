# `IterRandPick`: A function to iterate significant snps counting in a genotype matrx with a
 random permutation of the survival vector

## Description


 A function to iterate significant snps counting in a genotype matrx with a
 random permutation of the survival vector


## Usage

```r
IterRandPick(gt, survival, max.p.neutral = 0.1, iter = 10,
  odded.pos = NULL, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```gt```     |     A genotype matrix
```survival```     |     A survival vector to shuffle
```max.p.neutral```     |     A threshold for `p.neutral` under which the snp will be counted (default is 0.01)
```iter```     |     Number of iteration (default is 10)
```odded.pos```     |     Optional. Reference to a variant in `gt` as a string. Iterate random pick according to the observed odds of genotype at this position in the genome.
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 An integer vector. Each item is the number of snps with low `p.neutral` 
 value in `gt` data frame after a random permutation of the survival
 vector. Countains `iter` items.


## Seealso


 For more detail, see `link{PermutSurv}` and
 `link{CountSignSnps}` which this function bind.


## Examples

```r 
 IterRandomPick(gt, survival)
 IterRandomPick(gt, survival, max.p.neutral = 0.05)
 IterRandomPick(gt, survival, iter = 1000, verbose = FALSE)
 ``` 


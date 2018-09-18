# `CountSignSnps`: A function to count snps with a low probability of being due to a neutral
 model

## Description


 A function to count snps with a low probability of being due to a neutral
 model


## Usage

```r
CountSignSnps(probs, max.p.neutral = 0.01)
```


## Arguments

Argument      |Description
------------- |----------------
```probs```     |     A probability data frame
```max.p.neutral```     |     A threshold for `p.neutral` under which the snp will be counted (default is 0.01)

## Value


 An integer. The number of snps with low `p.neutral` value in
 `probs` data frame.


## Seealso


 For more detail, see `link{AnalyseSplittedExpt}` or
 `link{CalcProbsSelection}` which can provide you a probs data frame.


## Examples

```r 
 CountSignSnps(probs)
 CountSignSnps(probs, max.p.neutral = 0.05)
 ``` 


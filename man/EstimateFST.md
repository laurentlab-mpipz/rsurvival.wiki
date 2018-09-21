# Function `rsurvival::EstimateFST`

## Description


 A function to estimate the FST of a variant using the Weir & Cockerham
 (1984) method


## Usage

```r
EstimateFST(variant.pop1, variant.pop2)
```


## Arguments

Argument      |Description
------------- |----------------
```variant.pop1```     |     A variant vector from a genotype matrix
```variant.pop2```     |     A variant vector from a genotype matrix

## Value


 A numeric value. The FST estimation for the allelic records of this  two
 variants.


## Examples

```r 
 list("\n", "EstimateFST(v1, v2)\n") 
 ``` 


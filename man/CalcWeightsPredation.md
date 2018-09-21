# Function `rsurvival::CalcWeightsPredation`

## Description


 A function to calculate odds for predation from observed selection
 frequencies using MWNCHHypergeo model.


## Usage

```r
CalcWeightsPredation(freq.alive, freq.all, map.alive = NULL,
  map.all = NULL)
```


## Arguments

Argument      |Description
------------- |----------------
```freq.alive```     |     A vector of observed absolute frequencies for the three genotypes in the alive population
```freq.all```     |     An vector of observed absolute frequencies for the three genotypes in the population before selection
```map.alive```     |     Optional. Integer list containing the ids of specific columns of `freq.alive` . Increase speed for large scale calls. Items of `map.alive` must be named "homo.ref", "hetero", "homo.alt", "missval", "total".
```map.all```     |     Optional. Integer list containing the ids of specific columns of `freq.all` . Increase speed for large scale calls. Items of `map.all` must be named "homo.ref", "hetero", "homo.alt", "missval", "total".

## Value


 A vector of odds for the 3 genotypes, according to the MWNCHHypergeo model.


## Seealso


 For more information, see [`FindIdsGtCounts`](FindIdsGtCounts) which this
 function binds.


## Examples

```r 
 list("\n", "f.alive <- c(17, 3, 15, 1, 36)\n", "f.all  <- c(24, 5, 22, 2, 53)\n", "CalcWeightsPredation(f.alive, f.all)\n") 
 ``` 


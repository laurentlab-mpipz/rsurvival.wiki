# `CalcProbsSelection`: A function to calculate probabilities that observed frequencies are due to
 positive selection using MWNCHHypergeo model.

## Description


 A function to calculate probabilities that observed frequencies are due to
 positive selection using MWNCHHypergeo model.


## Usage

```r
CalcProbsSelection(freq.alive, freq.all, map.alive = NULL,
  map.all = NULL)
```


## Arguments

Argument      |Description
------------- |----------------
```freq.alive```     |     An vector of observed absolute frequencies for the three genotypes in the alive population
```freq.all```     |     An vector of observed absolute frequencies for the three genotypes in the population before selection
```map.alive```     |     Optional. Integer list containing the ids of specific columns of `freq.alive` . Increase speed for large scale calls. Items of `map.alive` must be named "homo.ref", "hetero", "homo.alt", "missval", "total".
```map.all```     |     Optional. Integer list containing the ids of specific columns of `freq.all` . Increase speed for large scale calls. Items of `map.all` must be named "homo.ref", "hetero", "homo.alt", "missval", "total".

## Value


 A vector of probabilities : `p_neutral` is the probability to obtain
 this distribution with a random picking process, `p_select` is the
 probability to obtain this distribution with a picking in a biased urn,
 `weights` are the odds used to calculate `p_select` , `lrt` 
 is the result of the likelyhood test of `p_select` uppon
 `p_neutral` , `p_value` is the probability that the distribution
 is due to positive selection.


## Seealso


 For more information, see [`CalcWeightsSurvival`](CalcWeightsSurvival.html) and
 [`FindIdsGtCounts`](FindIdsGtCounts.html) wich this function binds.


## Examples

```r 
 f.alive <- c(17, 3, 15, 1, 36)
 f.all   <- c(24, 5, 22, 2, 53)
 CalcProbsSelection(f.alive, f.all)
 ``` 


# `IsAtLeastNARatio`: A function to check if the ratio of NA in a vector is over a threshold.

## Description


 A function to check if the ratio of NA in a vector is over a threshold.


## Usage

```r
IsAtLeastNARatio(vect, min.ratio)
```


## Arguments

Argument      |Description
------------- |----------------
```vect```     |     A vector to analyse
```min.ratio```     |     A threshold ratio of NA values in vect (from 0 to 1)

## Value


 Logical. TRUE if the ratio of NA in vect is at least minRatio, else FALSE.


## Examples

```r 
 IsAboveNARatio(vector, 0.2)
 ``` 


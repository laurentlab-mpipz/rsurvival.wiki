# Function `rsurvival::IsAtLeastNARatio`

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
 list("\n", "vector.true  <- c(NA, 1:3) \n", "vector.false <- c(NA, 1:5) \n", "IsAboveNARatio(vector.true, 0.2)\n") 
 ``` 


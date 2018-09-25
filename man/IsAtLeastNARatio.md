# Function `rsurvival::IsAtLeastNARatio`

## Description


 A function to check if the ratio of NA in a vector is over a threshold.


## Usage

```r
IsAtLeastNARatio(vect, min.ratio, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```vect```     |     A vector to analyse
```min.ratio```     |     A threshold ratio of NA values in vect (from 0 to 1)
```verbose```     |     Logical. If TRUE (default), report status of the process along the executions

## Value


 Logical. TRUE if the ratio of NA in vect is at least minRatio, else FALSE.


## Examples

```r 
 list("\n", "vector.true  <- c(NA, 1:3) \n", "vector.false <- c(NA, 1:5) \n", "IsAtLeastNARatio(vector.true, 0.2)\n") 
 ``` 


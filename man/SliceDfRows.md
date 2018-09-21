# Function `rsurvival::SliceDfRows`

## Description


 A function to slice data frames without loosing row names


## Usage

```r
SliceDfRows(df, rows)
```


## Arguments

Argument      |Description
------------- |----------------
```df```     |     A dataframe to slice
```rows```     |     A integer vector. The ids of the rows to return.

## Value


 A dataframe containing only the rows number `rows` from `df` .


## Examples

```r 
 list("\n", "SliceDfRows(df, 1)\n", "SliceDfRows(df, 1:5)\n", "SliceDfRows(df, c(1,3,5))\n") 
 ``` 


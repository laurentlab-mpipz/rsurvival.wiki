# `SliceDfRows`: A function to slice data frames without loosing row names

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
 SliceDfRows(df, 1)
 SliceDfRows(df, 1:5)
 SliceDfRows(df, c(1,3,5))
 ``` 


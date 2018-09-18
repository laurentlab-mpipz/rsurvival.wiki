# `SliceDfColumns`: A function to slice data frames without loosing column names

## Description


 A function to slice data frames without loosing column names


## Usage

```r
SliceDfColumns(df, columns)
```


## Arguments

Argument      |Description
------------- |----------------
```df```     |     A dataframe to slice
```columns```     |     A integer vector. The ids of the columns to return.

## Value


 A dataframe containing only the columns number `columns` from
 `df` .


## Examples

```r 
 SliceDfColumns(df, 1)
 SliceDfColumns(df, 1:5)
 SliceDfColumns(df, c(1,3,5))
 ``` 


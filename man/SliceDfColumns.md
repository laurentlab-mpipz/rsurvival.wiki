# Function `rsurvival::SliceDfColumns`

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
 list("\n", "SliceDfColumns(df, 1)\n", "SliceDfColumns(df, 1:5)\n", "SliceDfColumns(df, c(1,3,5))\n") 
 ``` 


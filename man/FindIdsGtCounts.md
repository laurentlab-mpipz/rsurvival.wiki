# `FindIdsGtCounts`: A function to find the ids of counts.gt columns in a frequency matrix.

## Description


 A function to find the ids of counts.gt columns in a frequency matrix.


## Usage

```r
FindIdsGtCounts(freq)
```


## Arguments

Argument      |Description
------------- |----------------
```freq```     |     the absolute frequency matrix

## Value


 A list of integers containing ids of specific columns. Items names are :
 "homo.ref", "hetero", "homo.alt", "missval", "total". The value are the
 corresponding column ids.


## Examples

```r 
 FindIdsGtCounts(freq)
 ``` 


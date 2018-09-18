# `SplitVcf`: A function to split a vcfR::VCF object in two vcfR::VCF object according to
 a logical vector

## Description


 A function to split a vcfR::VCF object in two vcfR::VCF object according to
 a logical vector


## Usage

```r
SplitVcf(vcf, survival, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```vcf```     |     The original vcfR::VCF object to split
```survival```     |     A logical vector for splitting the data into two vcfR::VCF objects. The length of the vector must match the number of samples in the VCF file.
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A list of vcfR:VCF objects.
 `list$alive` is the vcfR::VCF object containing the samples which position
 corresponds with a TRUE in the `survival` vector.
 The other samples are contained in `list$dead` as an other vcfR::VCF object.


## Examples

```r 
 SplitVcf(vcf, c(TRUE, TRUE, FALSE, ...))
 SplitVcf(vcf, survival.vector, verbose = FALSE)
 ``` 


# `RmNonBiallelics`: A function to remove non-biallelic variants from a vcfR::VCF object

## Description


 A function to remove non-biallelic variants from a vcfR::VCF object


## Usage

```r
RmNonBiallelics(vcf, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```vcf```     |     The original vcfR::VCF object to process
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A vcfR::VCF object rid of its non-biallelic variants


## Examples

```r 
 RmNonBiallelics(vcf)
 RmNonBiallelics(vcf, verbose = FALSE)
 ``` 


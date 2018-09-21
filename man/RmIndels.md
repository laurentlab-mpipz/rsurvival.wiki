# Function `rsurvival::RmIndels`

## Description


 A function to remove indel variants from a vcfR::VCF object


## Usage

```r
RmIndels(vcf, verbose = TRUE)
```


## Arguments

Argument      |Description
------------- |----------------
```vcf```     |     The original vcfR::VCF object to process
```verbose```     |     Logical. If TRUE (default), report status of the process along the execution.

## Value


 A vcfR::VCF object rid of its indel variants


## Examples

```r 
 list("\n", "RmIndels(vcf)\n", "RmIndels(vcf, verbose = FALSE)\n") 
 ``` 


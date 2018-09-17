In this tutorial, you will learn how to go from a VCF file to a genotype matrix using [rsurvival](https://github.com/laurentlab-mpipz/rsurvival).

# 1. Load your VCF in R

## Using `LoadVcf()` function
The first thing you want to do is to load the content of your VCF file into R so that you can analyse its content. The easiest way to do that is to use :  

`vcf <- rsurvival::LoadVcf("my_file.vcf")`  

This will create a new [vcfR](https://github.com/knausb/vcfR) object wich is really convenient to work with.

## Another solution

You can also use a [vcfR](https://github.com/knausb/vcfR) function wich `LoadVcf()` binds :  

`vcf <- vcfR::read.vcfR("my_file.vcf")`

Therefore, you will not have access to the options that `LoadVcf()` provide.

# 2. Extract the genotype matrix

Once you have a [vcfR](https://github.com/knausb/vcfR) object to work with, you should be able to extract the genotype matrix wich is contained in this vcfR object.

## Using `ExtractGt()` function

A typical way to extract a genotype matrix from a [vcfR](https://github.com/knausb/vcfR) object is using :
  
`gt <- rsurvival::ExtractGt(vcf)`  

The result should be a matrix with one variant per row and one sample per column.

## Another solution

You could also use a [vcfR](https://github.com/knausb/vcfR) function to achieve the same thing :  

`gt <- vcfR::extract.gt(vcf)`  

But, again, you will not have access to the full features of `ExtractGt()`.




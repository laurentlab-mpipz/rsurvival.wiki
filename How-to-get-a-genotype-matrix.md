In this tutorial, you will learn how to go from a VCF file to a genotype matrix in a very simple way using [rsurvival](https://github.com/laurentlab-mpipz/rsurvival). This is the first step for anlysing your data with this package.

# 1. Load your VCF in R

## Using `LoadVcf()` function
The first thing you want to do is to load the content of your VCF file into R so that you can analyse its content. The easiest way to do that is to use :  
```R
vcf <- rsurvival::LoadVcf("my_file.vcf")
``` 

This will create a new [vcfR](https://github.com/knausb/vcfR) object wich is really convenient to work with.
You can validate this step checking the content of `vcf` in your R console :  
```
> vcf
***** Object of Class vcfR *****
109 samples
1 CHROMs
3,109 variants
Object size: 9.1 Mb
0 percent missing data
*****        *****         *****
```

This function comes with multiple options and settings which you can find on its [dedicated wiki page](LoadVcf).

## Another solution

You can also use a [vcfR](https://github.com/knausb/vcfR) function wich `LoadVcf()` binds :  

```R
vcf <- vcfR::read.vcfR("my_file.vcf")
```

Therefore, you will not have access to the options that `LoadVcf()` provide.

# 2. Extract the genotype matrix

Once you have a [vcfR](https://github.com/knausb/vcfR) object to work with, you should be able to extract the genotype matrix wich is contained in this vcfR object.

## Using `ExtractGt()` function

A typical way to extract a genotype matrix from a [vcfR](https://github.com/knausb/vcfR) object is using :
  
```R
gt <- rsurvival::ExtractGt(vcf)
```  

The result should be a matrix with one variant per row and one sample per column. You can visualise how the data is organised using the `head()` native function :   
```
> head(gt)
                       RB355 RB356 RB357 RB358 RB359 RB360 RB361 RB362 RB363
scaffold00016_25017346 "1/1" "1/1" "1/1" "1/1" "1/1" "0/1" "1/1" "1/1" "0/0"
scaffold00016_25017413 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/1" "0/0"
scaffold00016_25017423 "0/0" "0/1" "0/0" "0/0" "0/0" "0/0" "0/0" "0/1" "0/0"
scaffold00016_25017424 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0"
scaffold00016_25017434 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0"
scaffold00016_25017436 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" 

```

You can learn about all the options and settings of this function on its [dedicated wiki page](ExtractGt).

## Another solution

You could also use a [vcfR](https://github.com/knausb/vcfR) function to achieve the same thing :  

```gt <- vcfR::extract.gt(vcf)```

But, again, you will not have access to the full features of `ExtractGt()`.

# What's next ?

Now that you have extracted the genotype matrix out of your VCF file, you are ready to process all kinds of statistical analysis on your data with R. Let's start with [calculating genotypes frequency](How-to-calculate-frequencies-of-genotypes) in your matrix.
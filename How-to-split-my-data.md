In this tutorial, we will learn how to split a genotype matrix and a vcfR object to return two of them. This will be very convenient when you will want to apply functions on a specific group inside your population (e.g. only the surviving samples after an experiment).   

If you do not know how to get such a genotype matrix or a vcfR object using _rsurvival_, you may want to first read [this tutorial](How-to-get-a-genotype-matrix) which deals with this topic.

# 1. Create a splitting vector

To split your samples in two groups, you will need to indicate wich samples belong to each of those two groups. In _rsurvial_, this means that you will need to build a logical vector with a length equal to the number of samples you have.   

For instance : if your original genotype matrix contains 100 samples and 500 variants, then you will need to make a logical vector containing 100 items (which will be `TRUE`or `FALSE`) describing wether the matching samples should be in group 1 or in group 2.   

Now, to build this vector, here are some possibilities :   
* Instanciate a new logical vector using the R function `c(TRUE, FALSE, TRUE, ...)`, which can be not convenient if you have a lot of samples.
* Use `rsurvival::ConvertFileToLogic` to turn a file into an R logical vector.   

In its default configuration, `ConvertFileToLogic` expect a file containing a 1 or a 0 per row.   
```R
survival <- rsurvival::ConvertFileToLogic("../directory/file.txt")
```

You can learn more about the options of this function on its [dedicated wiki page](ConvertFileToLogic).

# 2. Split data manually

Now that you have your splitting vector, it is time to actually split your data in two groups.

## Genotype matrix

An easy to use function to split a genotype matrix is `rsurvival::SplitGt` which require a genotype matrix and a logical vector as its main arguments.

```R
splitted.gt <- rsurvival::SplitGt(gt, survival)
```

This will return a list of two genotype matrix, which you can access using `splitted.gt$alive` and `splitted.gt$dead`. The samples in `splitted.gt$alive` are those who matched with a `TRUE` in the splitting vector (called _survival_ here).

```
> head(splitted.gt)
$alive
                       RB355 RB356 RB357 RB358 RB359 RB360 RB361 RB362 RB363
scaffold00016_25017346 "1/1" "1/1" "1/1" "1/1" "1/1" "0/1" "1/1" "1/1" "0/0"
scaffold00016_25017423 "0/0" "0/1" "0/0" "0/0" "0/0" "0/0" "0/0" "0/1" "0/0"
scaffold00016_25017434 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0"

$dead
                       RB355 RB356 RB357 RB358 RB359 RB360 RB361 RB362 RB363
scaffold00016_25017413 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/1" "0/0"
scaffold00016_25017424 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0"
scaffold00016_25017436 "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0" "0/0"
```

## VcfR objects

The function `rsurvival::SplitVcf` works exactly the same way as `rsurvival::SplitGt`, but for vcfR object.

```R
splitted.vcf <- rsurvival::SplitVcf(vcf, survival)
```

The result are also acessible with the `splitted.vcf$alive` and `splitted.vcf$dead` item tags.

```
> splitted.vcf
$alive
***** Object of Class vcfR *****
61 samples
1 CHROMs
3,109 variants
Object size: 7.1 Mb
0 percent missing data
*****        *****         *****

$dead
***** Object of Class vcfR *****
48 samples
1 CHROMs
3,109 variants
Object size: 6.5 Mb
0 percent missing data
*****        *****         *****
```

# Included splitting features

You may never need to manually split your data as we have just shown, because some functions of _rsurvival_ include this feature as an option.

For instance :  
* `rsurvival::LoadVcf("file.vcf", `**`survival = splitting.vector`**`)` will return a list of two vcfR objects.
* `rsurvival::ExtractGt(vcf, `**`survival = splitting.vector`**`)` will return a list of two genotype matrix.
 
You can find if a specific function embed this feature by looking at its documentation.

# Slicing into a data frame

In some particular cases, you may need to slice into a data frame. For its inner workings, _rsurvival_ have functions which achieve this. If you feel the need to use them, feel free to check the [SliceDfRows](SliceDfRows) and [SliceDfColumns](SliceDfColumns) documentation.


# What's next ?

Now you are ready to analyse your data to know wether your survival vector is due to positive selection or not. To jump to the next tutorial, [click here](How-to-analyse-my-data).
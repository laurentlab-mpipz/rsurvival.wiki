If you have followed the [previous tutorial](How-to-get-a-genotype-matrix), you now have a genotype matrix with one variant per rows and one sample per columns. But now that you have access to this huge matrix containing strings of characters (e.g. _"1|0"_), you may want to know how much of each type of genotype you have for a single variant.

# Calculate frequencies for a single variant

If you want to quantify each types of genotype for a single variant, wether it is absolute counting or relative frequencies, you could do :  
```r
variant <- gt[1, ]
f.variant <- rsurvival::CalcFreqVariant(variant)
```  

The content of `f.variant` is a matrix of frequencies about the specific variant we provided as the first parameter :  
```
> f.variant
count.gt.HOMOREF  count.gt.HETERO count.gt.HOMOALT count.gt.MISSVAL count.gt.TOTAL
               9               28               66                6            109
```

This function comes with multiple options and settings wich you can learn more about on its [documentation page](CalcFreqVariant). Here is an other example with different settings :   
```r
variant <- gt[1, ]
f.variant <- rsurvival::CalcFreqVariant(variant, genotypic = FALSE, allelic = TRUE, abolute = FALSE)
```  

The content of  `f.variant` is now :   
```
> f.variant
freq.al.REF     freq.al.ALT freq.al.MISSVAL  count.al.TOTAL
 0.22330097      0.77669903      0.05504587    218.00000000
```

# Apply to an entire genotype matrix

You can apply the `CalcFreqVariant()` function to an entire genotype matrix this way :   

```r
f.gt <- rsurvival::CalcFreqGt(gt)
```
This function binds `CalcFreqVariant()`. Therefore, it will have the exact same behaviour, but applied to the entire genotype matrix. This means that the output is a matrix of frequencies :   

```
> head(f.gt)
                       count.gt.HOMOREF count.gt.HETERO count.gt.HOMOALT count.gt.MISSVAL count.gt.TOTAL
scaffold00016_25017346                9              28               66                6            109
scaffold00016_25017413              102               5                0                2            109
scaffold00016_25017423               96              10                0                3            109
scaffold00016_25017424              105               2                0                2            109
scaffold00016_25017434              107               1                0                1            109
scaffold00016_25017436              101               6                1                1            109
```

You can find more information about this function ont its [dedicated wiki page](CalcFreqGt).
# What's next ? 

You want split your data in two different groups to dissociate the survivers from the rest of the population ? Then, you may want to follow our [How to split my data](How-to-split-my-data) guide.
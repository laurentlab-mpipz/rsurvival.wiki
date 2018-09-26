Here is probably the more interesting part of this package. This experiment analysis will provide you useful statistical data to help you identify which variant are concerned by positive selection.

# Analyse a genotype matrix and a survival vector

This is the most convenient way to use this feature of _rsurvival_. With a survival vector (which is actually a logical vector) and a genotype matrix with each variants as rows and each sample as columns, you are ready to go. 


## Prepare input data

To be sure that you are not lost at this point of the tutorial, let us remind you about how to get this data.

To get a genotype matrix :  
```R
vcf <- LoadVcf("file.vcf")
gt  <- ExtractGt(vcf)
```

To get a survival vector from a file :   
```R
surv <- ConvertFileToLogic("file.surv", type = "number")
```

Now you are ready to call an analyse of your experiment.

## Call `rsurvival::AnalyseExpt`

It is time to introduce the `rsurvival::AnalyseExpt` function. The simplest call to this function is :   
```R
analysis <- AnalyseExpt(gt, surv)
```

This will return you a data frame including allelic frequencies, evolutions of frequencies, probabilities of obtaining this values with a neutral distribution, with an odded distribution, and more...

For the readability of this wiki, we will add some optional parameters to the call. A full list of those parameters are at your disposal on the [wiki page dedicated to this function](AnalyseExpt).

```R
analysis <- AnalyseExpt(gt, surv, min.freq.al = 0.1, location.cols = FALSE)
```

This `analysis` data frame contains this data :  
```
> head(analysis)

                       SURVIVERS.freq.al.REF SURVIVERS.freq.al.ALT
scaffold00016_25017346             0.2204724             0.7795276
scaffold00016_25017530             0.7844828             0.2155172
scaffold00016_25017602             0.1434783             0.8565217
scaffold00016_25017649             0.4203540             0.5796460
scaffold00016_25017686             0.7933884             0.2066116
scaffold00016_25019740             0.7713178             0.2286822

                       SURVIVERS.freq.al.MISSVAL SURVIVERS.count.al.TOTAL
scaffold00016_25017346                0.07299270                      274
scaffold00016_25017530                0.15328467                      274
scaffold00016_25017602                0.16058394                      274
scaffold00016_25017649                0.17518248                      274
scaffold00016_25017686                0.11678832                      274
scaffold00016_25019740                0.05839416                      274

                       ALL.freq.al.REF ALL.freq.al.ALT ALL.freq.al.MISSVAL
scaffold00016_25017346       0.2361111       0.7638889          0.05676856
scaffold00016_25017530       0.8102564       0.1897436          0.14847162
scaffold00016_25017602       0.1546392       0.8453608          0.15283843
scaffold00016_25017649       0.4441624       0.5558376          0.13973799
scaffold00016_25017686       0.7902439       0.2097561          0.10480349
scaffold00016_25019740       0.7790698       0.2209302          0.06113537

                       ALL.count.al.TOTAL DELTA.freq.al.REF DELTA.freq.al.ALT
scaffold00016_25017346                458      -0.015638670       0.015638670
scaffold00016_25017530                458      -0.025773652       0.025773652
scaffold00016_25017602                458      -0.011160914       0.011160914
scaffold00016_25017649                458      -0.023808454       0.023808454
scaffold00016_25017686                458       0.003144527      -0.003144527
scaffold00016_25019740                458      -0.007751938       0.007751938

                       sel.odd.gt.HOMOREF sel.odd.gt.HETERO sel.odd.gt.HOMOALT
scaffold00016_25017346           1.711327         0.9293130          1.0000000
scaffold00016_25017530           1.000000         0.9572758          0.5189906
scaffold00016_25017602           1.369126         1.0646428          1.0000000
scaffold00016_25017649           0.914537         1.0000000          0.7189437
scaffold00016_25017686           1.000000         1.1296742          0.9595037
scaffold00016_25019740           1.000000         1.1506601          0.7549787

                            p.neutral      p.select          lrt      p.value
scaffold00016_25017346    0.007393023    0.02447938    2.3945890    0.3020102
scaffold00016_25017530    0.009945677    0.02724431    2.0154137    0.3650551
scaffold00016_25017602    0.027297295    0.03479717    0.4854968    0.7844689
scaffold00016_25017649    0.007465177    0.01691527    1.6359356    0.4413276
scaffold00016_25017686    0.023149949    0.02625168    0.2514751    0.8818463
scaffold00016_25019740    0.014467996    0.02358640    0.9774626    0.6134041
```

The columns returned by this function can changed using parameters, please see the [documentation](AnalyseExpt).

## Details about the output data

As you can see, this function can return a lot of data. Here is some (incomplete) explanations about this output signification :   

* The frequencies prefixed by _SURVIVERS_ concern the population wich survived the experiment, whereas the frequencies prefixed by _ALL_ concern the population before the experiment begin.
* Data with a column name prefix by _DELTA_ are differences between a data in the survivers population and in the overall population.
* _p.neutral_ is the probability that this result is found using a neutral distribution model.
* _p.select_ is this same probability, but using an odded distribution model.
* The _sel.odd_ prefixed values are the odds used to calculate _p.select_. They are determined using the absolute genotype frequencies for this variant.

# Analyse a splitted genotype matrix

If your genotype as already been splitted in two genotype matrix (the samples who survived and the samples who died), you can use an other function which is `rsurvival::AnalyseSplittedExpt`. It does exactly the same things as `rsurvival::AnalyseExpt` but with a different type of input.

```R
splitted.gt <- SplitGt(gt, surv)
analysis     <- AnalyseSplittedExpt(splitted.gt$alive, splitted.gt.dead)
```

**Note :** Please pay attention to the fact that the optional parameter `population` has been replaced by two parameters `gt.pop1` and `gt.pop2` in this version of the function.

# Count SNPs with a low `p.neutral` value

Variants with a low `p.neutral` value are significant because this value is not likely do be explained by a random sample picking process. As a threshold defining what is a "low" `p.neutral`, let's set `max.p.neutral` to an arbitrary value of 5% for this example.

```R
nb.p.neutral.expt <- rsurvival::CountSignSnps(analysis, max.p.neutral = 0.05)
```

Now, `nb.p.neutral.expt`contains an integer which is the number of variant whith a `p.neutral` value lower than `max.p.neutral` for this experiment.

# What's next ?

If you managed to identify a variant which seems to be responsible for the survival of your samples, you may want to make sure that it is not a random match. See [how to iterate multiple analysis](How-to-iterate-analysis) if it is your concerns.
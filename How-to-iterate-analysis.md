Now that you have identified a variant which might be responsible for the survival of your samples, you may want to do further investigation to confirm your discorvery. If you have no idea how we isolated this variant, please read the [previous chapter](How-to-analyse-my-data) or jump to the [first chapter](How-to-get-a-genotype-matrix) of this guide.

# Iterate analysis with random picking

This iteration is designated to show that you survival vector vector cannot be explained by the null model. For this reason, we will shuffle the survival vector of your experiment and make an analysis, using `AnalyseExpt`, and then we will count the variants with a low `p.neutral` value.   

**Here is how you want to interprete results:** If the number of variants with a low `p.neutral` value was really high using your original survival vector, compared to the distribution obtained by iterating random picking, your survival vector is probably not a random vector.

## Prepare my data

The input data needed to perform such iterations are :   
* your original _genotype_ matrix that we will call `gt` ([see here](How-to-get-a-genotype-matrix))
* your original _survival_ vector that we will call `surv` ([see here](How-to-split-my-data))

## Call `rsurvival::IterRandPick`

This function will return the number of _low_ `p.neutral` value found for a single iteration. If you perform several iterations (which should be the case) you will then get a integer vector.

```R
nb.p.neutral.iter <- IterRandPick(gt, surv)
```

Now this call will work but it is pretty sure that it will not fit your needs. Let's take a look at two other parameters: 
* `max.p.neutral` is the threshold for `p.neutral`. All values under `max.p.neutral` will be considered as _low_.
* `iter` is the number of iterations to perform.

Here is a proper call to this function with parameters:

```R
nb.p.neutral.iter <- IterRandPick(gt, sur, max.p.neutral = 0.05, iter = 100)
```

Now `nb.p.neutral.iter` contains a vector of 100 integers.

## Show the result

A good way to visualise the result of the iterations is to draw the distribution of the number of `p.neutral`values in a plot. We will also add a mark to visualise the count of low `p.neutral` values in our original experiment.

```R
# Iterate random picking
nb.p.neutral.iter <- IterRandPick(gt, sur, max.p.neutral = 0.05, iter = 100)

# Count low p.neutral values in original experiment
analysis <- AnalyseExpt(gt, surv)
nb.p.neutral.expt <- CountSignSnps(analysis, max.p.neutral = 0.05)

# Draw a plot
plot(density(nb.p.neutral.iter), main = "Distribution of low p.neutral values", xlab = "Occurence")
abline(h = nb.p.neutral.expt, col = "red") 
```

The plot should look like this:   

<img src="https://github.com/laurentlab-mpipz/rsurvival/blob/master/img/plot_iterate_rand.svg" align="center" alt="Example plot for random pick iteration" width="600" >    

# Iterate analysis with odded picking

Now you may want to repeat these iterations with odded picking, which means that, for a specific variant, the survival vector will be generated to match the number of survivers of your original experiment for each genotype, rather than being generated randomly. The result could confirm that the variant you specified is responsible for the survival vector you observed in your original experiment.

## Prepare my data

To perform these iterations, you will need:   
* the exact same data you needed for random picking iterations
* a `odded.pos`, it is a locus from which the survival odds will be extracted to generate the new survival vector of each iteration

## Call `rsurvival::IterRandPick`

You will need to use the exact same function, but with a new parameter which is `odded.pos`. It must be a string that macth a row name of your genotype matrix. It should normally be the name of the scaffold, then an underscore, then the position of the specified variant. For instance:   

```R
variant.name <- "scaffold00016_25017346"
nb.p.neutral.iter <- IterRandPick(gt, surv, odded.pos = variant.name, max.p.neutral = 0.05, iter = 100)
```

## Show the results

To visualise the results of the iterations you just performed, you can use the same method we used in the first part.
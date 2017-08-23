1. inject artificial missing genotypes (**R script**): randomly sample a proportion (typically 1%) of the *n x m* genotypes (*n* samples, *m* markers) and set them to missing; write out a new ped file with the injected missing data, and save a vector with the indexes of randomly sampled data points (to be used later for the parsing of results)
2. measure call-rate and MAF (**Plink**) in the newly generated dataset with artificial missing genotypes, and save results to files
3. impute artificial (and natural) missing genotypes (Zanardi/Beagle)
4. measure accuracy of imputation (parse results; R script): pay attention to i) different genotype classes (AA, AB, BB), and ii) naturally missing genotypes (from the original file)


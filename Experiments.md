## Main experiments
- within-breed vs multi-breed datasets (equal size, to make comparison fair)
- two multi-breed datasets: one with close breeds, one with divergent breeds (think of the right benchmark for the within-breed comparison)
- residual missingness ("gap-filling") scenario vs low- to high-density imputation
- low- to high-density imputation will be explored in both a "multi-breed" setting (mixed breeds both in the training and testing sets) and in an "across-breeds" setting (split by breed: some breeds in the training, some breeds in the testing sets -these latter not included in the training set)
- in the "gap-filling" scenario, different sample sizes as well as three missing rates (1%, 5%, 10%) will be tested
- in the "low- to -high-density" scenario, different proportions of individuals with low vs high-density SNP data will be tested (25% 50% 75% 90%)

## Ideas for discussion
- close vs divergent breeds
- composition of the test set (how many individuals from each breed? --> balanced/unbalanced)
- low- vs high-variability regions of the genome: these may be selected based on Runs of Homozygosity


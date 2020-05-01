The whole work-flow will rely on the following software:

- **[Plink](https://www.cog-genomics.org/plink2)** (Purcell et al., 2007) for data manipulation and basic descriptive stats
- **[Beagle](https://faculty.washington.edu/browning/beagle/beagle.html)** (Browning & Browning, 2016) for the imputation of missing genotypes (LHCI: localized haplotype clustering imputation)
<!-- - **[Zanardi](https://github.com/bioinformatics-ptp/Zanardi)** (Marras et al., 2016) to streamline file conversions (ped/map <- -> vcf) and imputation -->
- **[R](https://cran.r-project.org/)** (R Core Team, 2017)): for the injection of artificial missing genotypes and the parsing of results (including measuring imputation accuracy)
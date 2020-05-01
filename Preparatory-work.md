1. Choose a home directory for all your analyses
2. create sub-directories for the data (e.g. data/) and the software (e.g. software/) 
3. Download (clone) heterogeneousImputation from GitHub into the software folder
4. Edit the pathNames.txt file in heterogeneousImputation/ (paths to software) NB: `RPATH`, `BEAGLEPATH` and `PLINKPATH` are the paths to the actual executables (included), not just the folders containing them)
5. Run the bash scripts from inside heterogeneousImputation/
6. copy the script collectRes.R to the output/ folder
7. edit paths in collectRes.R and run it (`Rscript --vanilla collectRes.R`)

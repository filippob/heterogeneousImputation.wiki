1. Choose a home directory for all your analyses
2. create sub-directories for the data (e.g. data/) and the software (e.g. software/) 
3. Download (clone) heterogeneousImputation from GitHub into the software folder
4. Download (clone) Zanardi from GitHib into the software folder
5. Edit the pathNames.txt file in heterogeneousImputation/ (paths to software) NB: `RPATH` and `PLINKPATH` are the paths to the actual executables (included), not just the folders containing them)
6. Edit the Zanardi PARAMFILE.txt in Zanardi/ (file names and paths) **NB: the names of the `INPUT_PED` and `INPUT_MAP` files must be set to `artificialMissing.ped` and `artificialMissing.map`**. `PMG_PLINK` is the path to the folder containing the `Plink` executable (not the file!) 
7. Run the bash scripts from inside heterogeneousImputation/

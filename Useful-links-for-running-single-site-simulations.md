### Subset data tool. 
https://github.com/ESCOMP/CTSM/blob/master/tools/site_and_regional/subset_data
and
https://github.com/ESCOMP/CTSM/blob/master/python/ctsm/subset_data.py

### NCAR NEON single point tutorial 
https://ncar.github.io/ncar-neon-books/notebooks/NEON_Simulation_Tutorial.html#

### Lasse's single point driver data
https://github.com/lasseke/fates-ces/tree/main/data/case_input_data/HYY


### In Lasse’s workflow. 
This script:
https://github.com/lasseke/fates-ces/blob/main/data/sites/hyy/forcing_data_creation/hyy_job_script.sh

This script does not appear in the fates-ces repo, and we have assumed that is needs to be moved there... 
https://github.com/NorESMhub/ctsm-api/blob/main/data/create_data.py

Calls this script:
https://github.com/NorESMhub/ctsm-api/blob/main/data/create_data.py

Which then calls:
https://github.com/NorESMhub/CTSM/blob/noresm/tools/site_and_regional/subset_data

Which then calls
https://github.com/ESCOMP/CTSM/blob/master/python/ctsm/subset_data.py

### In the CTSM workflow:
https://github.com/NorESMhub/CTSM/blob/noresm/tools/site_and_regional/subset_data

Which then calls
https://github.com/ESCOMP/CTSM/blob/master/python/ctsm/subset_data.py

####  Notes on running Lasse's method.
Running on Fram. Where you can use: 
module load Anaconda3/2023.07-2

Changed line 38 of  ~/fates-ces/data/sites/finse/forcing_data_creation/create_data.py to be: 
default_data_2000.cfg

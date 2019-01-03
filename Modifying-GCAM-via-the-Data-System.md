## Adding a new region

Adding a new region to GCAM is fairly easy and only requires changing a few `csv` files. Note that you will need to start from the raw IEA data (not the pre-built data that comes with the `gcamdata` package) as this needs to be re-aggregated.

**Step 1: Ensure you have the IEA data available.**
* Copy `en_OECD.csv` and `en_nonOECD.csv` into the `inst/extdata/energy` folder.

**Step 2: Add the region to the GCAM region files.**
* Update the `GCAM_region_ID` column of the `iso_GCAM_regID.csv` file in `inst/extdata/common` folder. 
* Update the `GCAM_region_names.csv` file to include your new region number and name. 

Example: If you are adding a new single country region, you would simply add `33` to the `GCAM_region_ID` column of the `iso_GCAM_regID.csv` for the country you want to separate. Then, you would add a new row to `GCAM_region_names.csv` with `GCAM_region_ID` equal to `33` and the region name of your choosing.

**Step 3: Update region specific assumptions throughout the data system**
* Add a row to each of the following files with assumptions for your region. Files that need changing:
1. `extdata/aglu/A_bio_frac_prod_R.csv`
2. `extdata/aglu/A_soil_time_scale_R.csv`
3. `extdata/emissions/A_regions.csv`
4. `extdata/energy/A23.subsector_interp_R.csv`
5. `extdata/energy/A_regions.csv`

Example: If you are adding a new single country region, you need to add a row with `33` in the `GCAM_region_ID` column and fill in the necessary information in all other columns for all of these files.
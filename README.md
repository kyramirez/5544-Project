# Video: 
- in VIDEO.pdf or found here: https://youtu.be/8ihk8NbweRo?si=DIieDif0bOj6QkMx

# Video Presentation Materials: 
- FINALSLIDES.PDF

# Executive Summary:
- FINALExecutiveSummary.html & FINALExecutiveSummary.ipynb

# Details Notebook:
- FINALDetailsNotebook.ipynb

## Data Files in This Repository

Original data (downloaded from the source)
| File | Source | Descriptions
- City_zori_uc_sfrcondomfr_sm_sa_month.csv | Zillow Research | Zillow Observed Rent Index (ZORI): monthly rent by city
- laborforceandunemployment_mo….csv | California EDD (data.ca.gov) | Local Area Unemployment Statistics (LAUS): monthly labor force and unemployment by city
- la.data.11.California.zip | Bureau of Labor Statistics | BLS LAUS data for California (zipped because of file size; unzip before running)
- la.series| Bureau of Labor Statistics | Describes each BLS LAUS series (area and measure)
- la.area.txt | Bureau of Labor Statistics | BLS LAUS area codes and names 

Data pulled from the Census by our notebook (saved copies)
| File | Source | Description |
- acs_raw.csv | Census ACS 5-year API | Population, income, renters, education and commute for California places (2015–2019 and 2020–2024) 
- bps_raw.csv | Census Building Permits Survey | New housing units permitted by place, 2020–2024 (West Region annual files)

Created by our notebook
| File | Description |
- model_table.csv | Final cleaned dataset used for all models: 182 cities, target and 9 predictors


Census API Key

Our notebook pulls the American Community Survey (ACS) data directly from the U.S. Census Bureau's Data API:

- API website: https://www.census.gov/data/developers.html
- Data used: ACS 5-year estimates, https://api.census.gov/data/{year}/acs/acs5

The Census API is free, but it uses an API key to identify who is making requests. We did not upload our key to this repository, so you'll need your own to run the notebook.

#How we got our API key
1. Go to the sign-up page: https://api.census.gov/data/key_signup.html
2. Enter an organization name (we used Cal Poly) and an email address, then hit submit.
3. The Census emails you a key.
4. Click the activation link in that email.

#How to add the key so the notebook runs
1. In the same folder as the notebook, create a plain text file named "census_key.txt".
2. Paste only the key into it.

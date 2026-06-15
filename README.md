<h1>Virginia Solar Initiative Solar and Storage Database Maintenance and Updating</h1>
<p>This repository contains the necessary files for preparing the Solar and Storage spreadsheets for uploading into the Cooper Center Azure database, as well as the processes
by which the EIA and DEQ projects are paired to their respective VSI database project.</p>

<h2>General Notes</h2>
<p>All filepaths and database logins have been de-identified, be sure to input database access credentials into the appropriate places and add any missing filepath 
as needed. For the EIA and DEQ data retrieval processes, most of it is done by code, but the process of confirming which new projects in the EIA or DEQ spreadsheets
map to projects in the VSI databases are done manually.</p>

<h2>Connecting the EIA Data</h2>
<p>This proccess is done by running the code in the file EIA_data_retrieval.ipynb. Before running it for the first time, be sure to have Selenium and Firefox installed 
to run the webscraper that automatically fetches the EIA spreadsheets.</p>

<h2>Connecting the DEQ Data</h2>
<p>Be sure to download the latest spreadsheet of DEQ renewable energy projects here: https://www.deq.virginia.gov/news-info/shortcuts/permits/renewable-energy/renewable-energy-project-status
Click the hypertext "all small renewable energy PBR projects" to download the correct spreadsheet.</p>

<h2>Uploading Data to Azure PostgerSQL Database</h2>
<p>Once the updated DEQ and EIA data has been uploaded to the database, it's time to prep the main VSI dataseets and join them. All necessary steps are contained in code blocks
in solar_database_connection_public.ipynb. The shapefiles used to connect State Congressional Districts to projects are included in this repository. Be sure to upload to the development tables first to be sure everything runs smoothly on the development veersion of the Solar
and Storage database site before copying the neew data to the public tables.</p>

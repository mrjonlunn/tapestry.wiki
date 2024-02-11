The first step is to download the notebooks in the tapestry repository to your local drive

## Notebook Setup
In the Fabric workspace you are going to use, go to 'New' then 'Import Notebook'. This will allow you to load one or multiple notebooks.

## Folder Setup
### Landing
The landing folder is the place for the process notebook to find the files that need loading into the lake house. The base folder structure is set as 'domain' and 'entity', which in this case is 'data source name' and 'table'. For example, you have a SQL Database called 'Tempest' and a table in that database called 'Ariel', the folder structure should be along the lines of 'Files/Tempest/Ariel'

How the files get to this folder is up to you, I'm assuming a process that dumps out a CSV file from data pipeline. You can then pass the parameters of the dataset and folder to the notebook parameters in the data pipeline.

### Processed & Rejected
T


## Metadata File Setup
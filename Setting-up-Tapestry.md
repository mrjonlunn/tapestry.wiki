## Notebook Setup
The first step is to download the notebooks in the tapestry repository to your local drive.
In the Fabric workspace you are going to use, go to 'New' then 'Import Notebook' at the bottom of the options. This will allow you to load one or multiple notebooks at a time.

![Loading Notebooks](https://github.com/mrjonlunn/tapestry/blob/main/Wiki%20Images/LoadNotebooks.png)

## Folder Setup
### Landing
The Landing folder is the place for the processing notebook to find the files that need loading into the lake house. The base structure should be based around a 'domain' and 'entity' sub-folder structure, which in this case is 'data source name' and 'object'. For example, you have a SQL Database called 'Tempest' and a table in that database called 'Ariel', the folder structure should be along the lines of 'Files/Tempest/Ariel'

How the files get to this folder is up to you, I'm assuming a process that dumps out a CSV file from data pipeline. You can then pass the parameters of the dataset and folder to the notebook parameters in the data pipeline. In coming updates, data connectors will be introduced

### Processed & Failed
In the Files folder, you need to create two folders, Processed and Failed. You do not need to specify a sub-folder structure one will be created when the file has been successfully processed or has failed. The sub-folders will again be based on the domain and entity structure.

### Metadata
The metadata folder is were the metadata files that drive the process are stored. Like the Landing folder, they should be stored in a 'domain' and 'entity' sub-folder structure. These need to be created as part of a deployment of a new metadata file for the specific domain_entity.json object.
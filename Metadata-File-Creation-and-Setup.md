# Metadata File
The metadata file contains the items needed for the processing of the data through the pipelines. This should be aligned to a domain and entity folder structure like the data it will move, and also in the naming of the file. This may seem a bit redundant, but it helps with validation of the file itself and to clearly identify it in the sub-folder structure.
The expectation would be for the file to be in the following folder structure:
* Domain: Tempest
* Object: Ariel
* Structure: Files/Tempest/Ariel/tempest_ariel.json

## Metadata File Structure
Currently the metadata file is set out in a json document and contains four sections:
* dataset - Contains the names of the domain and entity
* fileType - The value of the file type that the dataset is and it will use that value for the loading function in the processing of the data
* fileOptions - The values of the file options, for example the expected schema, delimiters that will be using in the validating of the data and loading the data
* tableOptions - This sets the values of the destination table for the file being processed. It also sets values for columns to be used in partitioning of the delta table.

### dataset
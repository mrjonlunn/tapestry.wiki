## Intro
What is Tapestry? Tapestry is a project to help you get started with a metadata driven pipeline for Microsoft Fabric. I get asked how to do this at user groups, so here is a basic version people can use or pick apart. It's other goal is to help me learn python/pyspark a bit better.

The whole ingestion process of the source files is controlled by a json file. This file is used to reference the how the pipeline processes the data. It controls the schema of the expected data, the table it is going to, and other functions applied to the imported data.

<a id="released-versions"></a>
### Released Versions
* v0.2 - So excited that it worked I released it.
* v0.3 - Moved the config file to yaml, variable for the processing come from the naming of config file structure, and other bug fixes. The notebook now assumes that the calling pipeline send the dataset, entity and file path to the notebook. Also moved to python naming conventions.


<a id="coming-changes"></a>
### Coming Changes
* v0.4 - Adding in error handling
* v0.5 - Add json ingestion file type support and unpacker
* v0.6 - Add raw to clean, add checker for PK's, and data quality, clean columns, and rename columns
* v0.7 - Add basic sql interfaces to query data from Azure SQL Database to raw

Removed changes: Config file schema validation. This needs some work, and need to figure out how it will work, with the dynamic nature of the config file. 

<a id="data-lake-considerations"></a>
## Data Lake Considerations
The focus will be on building an data lake schema, based on the medallion approach of Bronze, Silver and Gold. However it will be further split down into layers within medallion stage so we should expect to have:
* Bronze
  * Landing - Initial drop of the files into the data lake in the extracted format from the source system
  * Raw - The raw data moved into a tabular format, based on a expected schema
* Sliver
  * Cleaned - The raw data is taken and cleaned, for example columns renamed and data quality checks are performed
  * Enriched - The data is added to with other data, or other logic added to it
* Gold
  * Curated - The enriched layer is transformed in Fact and Dimension structures ready for loading into a DWH (or will be a DWH layer not data lake)
  * Semantic - A layer designed for reporting requirements, may flatten the table, or add metrics to pre calculate items before loading into Power BI or other reporting solution


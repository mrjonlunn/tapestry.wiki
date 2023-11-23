# Welcome to the starlight wiki!

## Intro
What is Starlight? Starlight is a project to help you get started with a metadata driven pipeline for Microsoft Fabric. 

### Released Versions
v0.2 - So excited that it worked I released it.

### Coming changes
v0.3 - Adding in error handling
v0.4 - move to yaml, it reads better than json
v0.4 - Add json file type support and unpacker
v0.5 - add raw to clean, add checker for PK, and data quality, clean columns, and rename columns

## Data Lake
The focus will be on building an data lake schema, based on the medallion approach of Bronze, Silver and Gold. However it will be further split down into layer with the primary layer so we should expect to have:
* Bronze
* * Landing - Initial drop of the files into the data lake in the extracted format from the source system
* * Raw - The raw data moved into a tabular format, based on a expected schema
* Sliver
* * Cleaned - The raw data is taken and cleaned, for example columns renamed and data quality checks are performed
* * Enriched - The data is added to with other data, or other logic added to it
* Gold
* * Curated - The enriched layer is transformed in Fact and Dimension structures ready for loading into a DWH (or will be a DWH layer not data lake)
* * Semantic - A layer designed for reporting requirments, may flatten the table, or add metrics to pre calculate items before loading into Power BI or other reporting solution

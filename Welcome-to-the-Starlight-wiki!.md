## Intro
What is Starlight? Starlight is a project to help you get started with a metadata driven pipeline for Microsoft Fabric. I get asked how to do this at user groups, so here is a basic version people can use or pick apart. It's other goal is to help me learn python/pyspark a bit better.
The whole ingestion process of the source files is controlled by a json file, that is used to reference the how the pipeline work. In the json file, it controls the schema of the expected data, the table it is going to, and other items, see the section on [Metadata Setup](#metadata-setup) to see how to set it up.

**Table of contents:**
 - [Released Versions](#released-versions)
 - [Coming Changes](#coming-changes)
 - [How to use Starlight](#using-starlight) 
   - [Metadata Setup](#metadata-setup) 
   - [Notebooks Setup](#notebooks-setup) 
 - [Data Lake Considerations](#data-lake-considerations)
 

<a id="released-versions"></a>
### Released Versions
* v0.2 - So excited that it worked I released it.

<a id="coming-changes"></a>
### Coming Changes
* v0.3 - Adding in error handling
* v0.4 - move to yaml, it reads better than json
* v0.5 - Add json file type support and unpacker
* v0.6 - add raw to clean, add checker for PK's, and data quality, clean columns, and rename columns

<a id="coming-changes"></a>
## How to use Starlight
<a id="metadata-setup"></a>
### Metadata Setup
#### Metadata Location
Where does this file go?
#### Metadata Structure
What does it all mean?
<a id="notebooks-setup"></a>
### Notebooks Setup



<a id="data-lake-considerations"></a>
## Data Lake Considerations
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

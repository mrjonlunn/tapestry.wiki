# Metadata File
The metadata file contains the items needed for the processing of the data through the pipelines. This should be aligned to a domain and entity folder structure like the data it will move, and also in the naming of the file. This may seem a bit redundant, but it helps with validation of the file itself and to clearly identify it in the sub-folder structure.
The expectation would be for the file to be in the following folder structure:
* Domain: Tempest
* Object: Ariel
* Structure: Files/Tempest/Ariel/tempest_ariel.json

## Metadata File Structure

> Note: You can name the file extension yaml or yml. However the preview function in Fabric only works with yaml.

Currently the metadata file is set out in a yaml document and contains four sections:
* dataset - Contains the names of the domain and entity
* file_type - The value of the file type that the dataset is and it will use that value for the loading function in the processing of the data
* file_options - The values of the file options, for example the expected schema, delimiters that will be using in the validating of the data and loading the data
* table_options - This sets the values of the destination table for the file being processed. It also sets values for columns to be used in partitioning of the delta table.

All of these sections need to be set for the file to process. The process will fail if the expected sections and sub values are not set.

### dataset
```
"dataset": {
        "source": "testsource",
        "entity": "testentity"
    }
```


This sets the initial names of the dataset that will be processed. This will be checked against the folder structure and should match before processing. This step is just a check that this is the correct file that will be used. It is a basic check of the source and entity names to the landing folder structure and doesn't compare previous loaded values. 

### file_type
`file_type: csv`

This sets the value of the file type that the landing data is stored in. It will be used to drive the functions that loads the data. 

### file_options
The file options will contain the settings for loading the file type. In the following example, the values are for the CSV file type.

```  file_options:
       header: 'True'
       delimiter: ","
       multi_line: 'False'
       escape: "\""
       clean_column_names: 'False'
       enforce_schema: 'True'
       custom_schema:
       - fieldName: vendorID
         fieldType: StringType()
         nullable: True

```
#### Header

Header - Sets a true or false value if the first row of the CSV file has column names.

`header: 'True'`

#### delimiter
The delimiter is the column separation value in the CSV file and needs to be set here.

`delimiter: ","`

#### multi_line
The multiline setting is a true or false value, that indicates if the CSV file has multiline text data in it. For example, the text has carriage returns in it.

`multi_line: 'False`

#### escape
The escape character allows for including special characters within fields that would otherwise be interpreted as delimiters or control characters, and will wrap that field around with that character. By default, the normal escape character is ", which in has to be declared as "/"".

`escape: "\""`

#### clean_column_names
This will remove none alphanumeric items such from the column name, **before** comparing the custom schema. So if you define a custom schema, you need to use the cleaned names that you are expecting. This option is here as it make operations difficult for table and columns if you have items like '.' in the column names.

`clean_column_names: 'False'`

#### enforce_schema
The enforce_schema options will compare the loaded file schema with the defined schema in the custom_schema option. If there is a variance between the two, then the load of the data will be aborted.

#### custom_schema

custom_schema - Sets the column names, the data types and if the column will allow 'null' values. This custom schema can be used to enforce a schema on loading the file. (See the enforce_schema option) If it does not meet the schema, the file will be rejected and placed in the 'Failed' folder. The schema is also used to create a table, if the data is being loaded for the first time. The later parameter 'createTableIfNotExists' in the 'tableOptions' section needs to be set to 'True' for the process to create the table.

`"custom_schema": [
            {
                "fieldName": "vendorID",
                "fieldType": "StringType()",
                "nullable": "True"
            }`

* fieldName can only contain letters (a-z, A-Z) or an underscore (_). The option for clean_column_names will enforce this.
* fieldType - This can contain the following as outlined in the [Spark documentation](https://spark.apache.org/docs/latest/sql-ref-datatypes.html)
   * StringType: Represents string values.
   * IntegerType: Represents 32-bit integer values.
   * LongType: Represents 64-bit integer values.
   * DoubleType: Represents 64-bit floating-point values.
   * FloatType: Represents 32-bit floating-point values.
   * DecimalType: Represents arbitrary-precision decimal numbers.
   * BooleanType: Represents boolean (true/false) values.
   * DateType: Represents date values without a time component.
   * TimestampType: Represents timestamp values with both date and time components.
   * BinaryType: Represents binary data.
   * ArrayType: Represents arrays or lists of elements.
   * MapType: Represents key-value pairs where both the keys and values can have different data types.
   * StructType: Represents a struct or a complex object composed of multiple fields.
* nullable - Can be a true or false value, to indicate if the column can contain null values

### table_options
The table_options section defines what the name is of the data lake house and table that the data will be inserted into. It also contains some of the options that can be used to create a table, and set the options for it.

```
table_options:
  raw:
    lakehouse_name: LH_FabricPoC
    layer_name: raw
    table_name: nyc_taxi
    structure_only: 'False'
    allow_schema_drift: 'True'
    insert_type: overwrite
    create_table_if_not_exists: 'True'
    partition_type: date
    partition_date_format: yyyy
    dataframe_partition_columns: MetaCreatedDate
    table_partition_columns:
    - PartitionYear
    partition_row_size: '1000000'
    business_keys:
    merge_on_columns:
    merge_update_columns:
```

#### lakehouse_name
The lakehouse_name should indicate which lake house the data is going to. It will be used in the query to build the connection along with the layer_name and table_name.

`lakehouse_name: LH_FabricPoC`

#### layer_name
The layer name should align with the expected name of the data lake house. It is used to denote the database schema. In SQL Server, you would have "database.schema.table", however with the lake house you don't have a schema (At the time of writing this). So in this case it is part of the name. 

`layer_name: raw`

#### table_name
The table_name is used to set the table the data will be going into. It will be used along with the lakehouse_name and layer_name to define the query for the insertion of the data.

`tableName: nyc_taxi`

#### insert_type
This sets the insert type, which can be one of three values, overwrite, append and merge.

`insert_type: overwrite`

#### create_table_if_not_exists
This option is set to true or false if during the loading process you want the table be created if it doesn't exist. It is used with the custom schema to define the table options, and the table_partition_columns option.

`create_table_if_not_exists: 'True'`

#### partition_type
The Fabric lake house uses delta tables. The tables sit on the file system and to enable quicker data operations the files are split into sections. The way this is split is called partitioning and can be defined by the user.
Current values for the partition type is date and reference. Reference should be used for small tables of about 1 million rows and just set the file to one partition. table_partition_column will partition the data on a list of column values.
Note: Only a partition type of date is supported at this time.

`partition_type: date`

#### partition_date_format
This option is used with the partition type of date. It sets out the date format to be used in the creation of extra columns, which will then be used to drive the folder creation of the partitions. You can add you own date formats if you want to. The current ways are set out in the function 'create_date_partitions'. At the moment it will look for 'yyyy', 'mm', 'dd' in the path and create columns, 'PartitionYear', 'PartitionMonth' and 'PartitionDay'. The function will use '/' to split out these values. It will at this time support combinations of the format, so you can use for example 'yyyy/MM' or 'MM/dd'.

`partition_date_format: yyyy/mm/dd`
			
#### dataframePartitionColumns
This option defines the column to be used in the partitionDateFormat.

`"dataframePartitionColumns": "CreatedDate"`

#### tablePartitionColumns
This option is used in the create table options, to define which columns are used to partition the data during the create table statement.

`"tablePartitionColumns": ["PartitionYear","PartitionMonth","PartitionDay"]`


#### partitionRowSize
You can speicifc the number of row in each partition file, to avoid having to scan large files when querying. This option allows the file size to be defined in terms of row.
Note: This option is not implemented at this time.            

`"partitionRowSize": "1000000"`

#### partitionRowSize
Note: This option is not implemented at this time.    
You can speicifc the number of rows in each partition file, to avoid having to scan large files when querying. This option allows the file size to be defined in terms of an upper row limit.
        
`"partitionRowSize": "1000000"`

#### businessKeys
Note: This option is not implemented at this time.
The idea of this option is to define the columns that will be used to drive the unique values required for other queries.

`"businessKeys": ""`

#### mergeOnColumns
This option is used if insertType is set to 'merge'. This defines the columns to be used in the merge statement, and drive a level of uniqness to allow data to be upserted correctly.

`"mergeOnColumns": ""`

#### mergeUpdateColumns
This option is used if insertType is set to 'merge' and defines which columns will be updated in the merge statement.

`"mergeUpdateColumns": ""`

## Example JSON File
The below is an example metadata file using 

```
{
    "dataset": {
        "source": "testsource",
        "entity": "testentity"
    },
    "fileType": "csv",
    "fileOptions": {
        "header": "true",
        "customSchema": [
            {
                "fieldName": "vendorID",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "tpepPickupDateTime",
                "fieldType": "TimestampType()",
                "nullable": "True"
            },
            {
                "fieldName": "tpepDropoffDateTime",
                "fieldType": "TimestampType()",
                "nullable": "True"
            },
            {
                "fieldName": "tripDistance",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "puLocationId",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "doLocationId",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "startLon",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "startLat",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "endLon",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "endLat",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "rateCodeId",
                "fieldType": "IntegerType()",
                "nullable": "True"
            },
            {
                "fieldName": "storeAndFwdFlag",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "paymentType",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "fareAmount",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "extra",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "mtaTax",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "improvementSurcharge",
                "fieldType": "StringType()",
                "nullable": "True"
            },
            {
                "fieldName": "tipAmount",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "tollsAmount",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "totalAmount",
                "fieldType": "DoubleType()",
                "nullable": "True"
            },
            {
                "fieldName": "puYear",
                "fieldType": "IntegerType()",
                "nullable": "True"
            },
            {
                "fieldName": "puMonth",
                "fieldType": "IntegerType()",
                "nullable": "True"
            }
        ],
        "delimiter": ",",
        "multiLine": "false",
        "escape": "\""
    },
    "tableOptions": {
        "raw": {
            "lakehouseName": "LH_FabricPoC",
            "layerName": "raw",
            "tableName": "nyc_taxi",
            "insertType": "overwrite",
            "createTableIfNotExists": "True",
            "partitionType": "date",
            "partitionDateFormat": "yyyy/mm/dd",
	    "dataframePartitionColumns": "CreatedDate",
	    "tablePartitionColumns": ["PartitionYear","PartitionMonth","PartitionDay"],
            "partitionRowSize": "1000000",
            "businessKeys": "",
            "mergeOnColumns":"",
            "mergeUpdateColumns": ""
        }
    }
}
```
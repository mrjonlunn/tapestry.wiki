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

All of these sections need to be set for the file to process. The process will fail if the expected sections and sub values are not set.

### dataset
```
"dataset": {
        "source": "testsource",
        "entity": "testentity"
    }
```


This sets the initial names of the dataset that will be processed. This will be checked against the folder structure and should match before processing. This step is just a check that this is the correct file that will be used. It is a basic check of the source and entity names to the landing folder structure and doesn't compare previous loaded values. 

### fileType
`"fileType": "csv"`

This sets the value of the file type that the landing data is stored in. It will be used to drive the functions that loads the data. 

### fileOptions
The file options will contain the settings for loading the file type. In the following example, the values are for the CSV file type.

```  "fileOptions": {
        "header": "true",
        "customSchema": [
            {
                "fieldName": "vendorID",
                "fieldType": "StringType()",
                "nullable": "True"
            }...
        ],
        "delimiter": ",",
        "multiLine": "false",
        "escape": "\""
```
#### Header

Header - Sets a true or false value if the first row of the CSV file has column names.

`"header": "true"`

#### customSchema

CustomSchema - Sets the column names, the data types and if the column will allow 'null' values. This custom schema will be used to enforce a schema on loading the file. If it does not meet the schema, the file will be rejected and placed in the 'Failed' folder. The schema is also used to create a table, if the data is being loaded for the first time. The later parameter 'createTableIfNotExists' in the 'tableOptions' section needs to be set to 'True' for the process to create the table.

`"customSchema": [
            {
                "fieldName": "vendorID",
                "fieldType": "StringType()",
                "nullable": "True"
            }`

* fieldName can only contain letters (a-z, A-Z) or an underscore (_).
* fieldType - This can contain the following as outlined in the Spark documentaion https://spark.apache.org/docs/latest/sql-ref-datatypes.html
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

#### delimiter
The delimiter is the column seperation value in the CSV file and needs to be set here.
`"delimiter": ","`

#### multiline
The multiline setting is a true or false value, that indicates if the CSV file has multiline text data in it. For example, the text has carridge returns in it.
`"multiLine": "false"`

#### escape
The escape character allows for including special characters within fields that would otherwise be interpreted as delimiters or control characters, and will wrap that field around with that character. By default, the normal escape character is ", which in has to be declared as \"
`"escape": "\""`

### tableOptions
The tableOptions section defines what the name is of the data lake house and table that the data will be inserted into. It also contains some of the options that can be used to create a table, and set the options for it.

```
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
            "businessKeys": ""
        }
    }
```

#### layerName
 The layer name should align with the expected name of the data lake house. It is not used to vaildate it, it is just a reference to load the items as variables.

 "tableOptions": { "raw": {}}

#### lakehouseName

            "lakehouseName": "LH_FabricPoC"

            "layerName": "raw"

            "tableName": "nyc_taxi"
            
            "insertType": "overwrite"
            
            "createTableIfNotExists": "True"
            
            "partitionType": "date"
            
            "partitionDateFormat": "yyyy/mm/dd"
			
            "dataframePartitionColumns": "CreatedDate"
			
            "tablePartitionColumns": ["PartitionYear","PartitionMonth","PartitionDay"]
            
            "partitionRowSize": "1000000"
            
            "businessKeys": ""






Note: The current expectation is for the tableOptions to be structured in a way that each of the lake house layers will have its own section. At the moment only the raw layer has been defined, but the current expected format would be along the lines of:





```
 "tableOptions": {
        "raw": {},
        "clean": {},
        "conformed": {}
    }
```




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
            "businessKeys": ""
        }
    }




## Example JSON File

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
            "businessKeys": ""
        }
    }
}
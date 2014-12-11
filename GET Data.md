Automatic API Rest has a URI structure which allows create specific queries to provide information to the end-user

##Output Data

Automatic API REST Beta Version provide the information in JSON format, the structure of the output data is always the same structure for basic queries.

<pre class="lang:php decode:true">
{

   "data": [

      {

         "0": "Column0Row0",

         "ColumnName0": "Column0Row0",

         "1": "Column1Row0",

         "ColumnName1": "Column1Row0",

         "2": "Column2Row0",

         "ColumnName2": "Column2Row0",

         "3": "Column3Row0",

         "ColumnName3": "Column3Row0",

         "MoreData" : "... More Columns Data ..."
      },

      {

         "0": "Column0Row1",

         "ColumnName0": "Column0Row1",

         "1": "Column1Row1",

         "ColumnName1": "Column1Row1",

         "2": "Column2Row1",

         "ColumnName2": "Column2Row1",

         "3": "Column3Row1",

         "ColumnName3": "Column3Row1",

         "MoreData" : "... More Columns Data ..."

      },

      {

         "MoreRows" : "More Rows Data"

      }
   ],

   "dbInfo": [

      "ColumnName0",

      "ColumnName1",

      "ColumnName2",

      "MoreColumnsNames"
   ]

}</pre>

## Uri Specifications

The PHP file "getDatata.php" will listen "GET" calls, the parameters you can use it shows in the tables below with the correspondent example.

## Parameters

| Name | t |
|---|---|
| Method | GET |
| Description | Get information from table |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country) |


| Name | c |
|---|---|
| Method | GET |
| Description | Get information from column, this parameter must be used with "t" parameter |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName&c=columnName1,columnName2... |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name) |


| Name | o,s |
|---|---|
| Method | GET |
| Description | Order By (ASC/DESC) parameter  |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName&c=columnName1,columnName2&o=ColumnName&s=asc |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name&o=Name&s=asc) |


| Name | l |
|---|---|
| Method | GET |
| Description | Limit  |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName&c=columnName1,columnName2&l=limit |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name&l=0,10) |

| Name | w |
|---|---|
| Method | GET |
| Description | Where condition |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName&c=columnName1,columnName2w=columnName:'String' |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name&w=Code:%27ATF%27) |

* Note 1: The conversion of = is : in our URI
* Note 2: We can add more where parameter with AND/OR clausure ie: http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name&w=Code:%27ATF%27%20AND%20Name:%27French%20Southern%20territories%27


| Name | f |
|---|---|
| Method | GET |
| Description | Format, default: json ; This parameter will be used for choice between xml or json format |
| Example | http://domaim.com/AutomaticApiRest/getData.php?f=json&t=tableName |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?f=json&t=Country) |

| Name | opt |
|---|---|
| Method | GET |
| Description | opt parameter is used for optional function  |
| Optional Functions | numItem: Return number of items of the query  |
| Example | http://domaim.com/AutomaticApiRest/getData.php?opt=numItem&t=tableName |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?opt=numItem&t=Country) |

* Output Format for numItem

<pre class="lang:php decode:true">{"data":239,"dbInfo":""}</pre>
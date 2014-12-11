Automatic API Rest has a URI structure which allows create specific queries to provide information to the end-user

## Uri Specifications

The PHP file "getDatata.php" will listen "GET" calls, the parameters you can use it shows in the tables below with the correspondent example.

## Parameters

| Name | t |
|---|---|
| Method | GET |
| Description | Get information from table |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country) |

#### Output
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

}

</pre>

| Name | c |
|---|---|
| Method | GET |
| Description | Get information from column, this parameter must be used with "t" parameter |
| Example | http://domaim.com/AutomaticApiRest/getData.php?t=tableName&c=columnName1,columnName2... |
| Live Example | [See Demo Example](http://automaticapirest.info/demo/getData.php?t=Country&c=Code,Name) |

#### Output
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

}

</pre>

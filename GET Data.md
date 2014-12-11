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

         "NameColumn0": "Column0Row0",

         "1": "Column1Row0",

         "NameColumn1": "Column1Row0",

         "2": "Column2Row0",

         "NameColumn2": "Column2Row0",

         "3": "Column3Row0",

         "NameColumn3Row0": "Column3Row0",

         "MoreData" : "... More Columns Data ..."
      },

      {

         "0": "Column0Row1",

         "NameColumn0": "Column0Row1",

         "1": "Column1Row1",

         "NameColumn1": "Column1Row1",

         "2": "Column2Row1",

         "NameColumn2": "Column2Row1",

         "3": "Column3Row1",

         "NameColumn3Row0": "Column3Row1",

         "MoreData" : "... More Columns Data ..."

      },

      {

         "MoreRows" : "More Rows Data"

      }
   ],

   "dbInfo": [

      "NameColumn0",

      "NameColumn1",

      "NameColumn2",

      "MoreColumnsNames"
   ]

}

</pre>


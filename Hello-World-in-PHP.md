## Hello World in PHP
<pre class="lang:php decode:true">&lt;?php
    //Get JSON from Automatic Api Rest
    $apiLink = "http://localhost/api/get/city/";
    $json = file_get_contents($apiLink);
    //Decode JSON
    $json = json_decode($json);
    //Print
    for($i=0;$i&lt;count($json);$i++){
        echo $json[$i].ID;
    }
</pre>
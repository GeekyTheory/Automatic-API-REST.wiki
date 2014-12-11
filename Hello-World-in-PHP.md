## Hello World in PHP
<pre class="lang:php decode:true">&lt;?php
//Get JSON from Automatic Api Rest
$json = file_get_contents("API LINK");
//Decode JSON
$json = json_decode($json);

for($i=0;$i&lt;count($json);$i++){
    echo $json[$i]-&gt;campo;
}</pre>
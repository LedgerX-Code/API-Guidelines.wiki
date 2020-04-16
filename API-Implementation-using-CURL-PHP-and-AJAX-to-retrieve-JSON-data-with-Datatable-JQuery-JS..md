The following guide uses CURL PHP and AJAX to retrieve JSON data with Datatable JQuery JS as a programming language for API to interact with your project. 
(This project is tested locally) The following steps are as explained below.


<b>Step 1 : Install CORS extension on your browser </b><br/>
Cross-Origin Resource Sharing (CORS) restricts HTTP and HTTPS requests made from scripts to resources in a different origin for security reasons, mainly to protect your user's data and prevent attacks that would compromise your app. When your application is being tested locally the error would appear:
<br/>
> XMLHttpRequest cannot load https://api.example.com. No 'Access-Control-Allow-Origin' header is present on the requested resource. Origin 'http://localhost:8100' is therefore not allowed access.
<br/>

You will be required to install a specific plugin that will allow CORS (Access-Control-Allow-Origin) in your browser so it will be easy for you to test and see the output of the data that available in API : [Chrome](https://chrome.google.com/webstore/detail/allow-cors-access-control/lhobafahddgcelffkeicbaginigeejlf?hl=en) | [Firefox](https://addons.mozilla.org/en-US/firefox/addon/access-control-allow-origin/)
<br/>
<br/>
<b>Step 2 : Call The API In Your Code</b><br/>
The step is simple. For **Token List** function, you need to call the API :
```
"https://beta.LedgerXAPI.net/api/estate/token/list/(PROPRIETOR CODE)?userId=(USERID CODE)"
```
Example : <br/>
```
"https://beta.LedgerXAPI.net/api/estate/token/list/se13260?userId=e8dc0879-3da0-40e2-bba9-06f4b02da9b4"
```
<br/>

<b>Step 3 : JSON Data in CryptoEstate API</b><br/>
```
Here is the example data using **Token List**:
```
{
    "ipfsImageHash": "QmPaxdPdKhQKomMDqL5Bn88aEeSjVZQuGbKDGFD4Hu6jwF",
    "name": "Lot 1876547 Mukim Kajang",
    "description": "Pajakan PTG/BPT/SEL 2/58/087(KL)",
    "externalURL": null,
    "category": "PTG/BPT/SEL 2/58/087(KL),Lot 1876547.,Lot 1876547",
    "ipfsDocumentHash": "QmZPShrf945DBuRwG9CF3d3bs81YaMrJkXF4H8ZzFSoriF",
    "recipientWallet": "0xe237f48cc65cf33c9f2b3c038d6eccab58e49674",
    "tokenName": "Syscode",
    "imageUrl": "https://beta.cryptoestate.net/public/getImage/fb7851ae-7c31-4801-9239-	9575013aa38e?hash=QmPaxdPdKhQKomMDqL5Bn88aEeSjVZQuGbKDGFD4Hu6jwF",
    "documentUrl": "https://beta.cryptoestate.net/public/getDocument/fb7851ae-7c31-4801-9239-	9575013aa38e?hash=QmZPShrf945DBuRwG9CF3d3bs81YaMrJkXF4H8ZzFSoriF"
}
```

<br/><b>Step 4 : Sample API in Code</b><br/>
The step is simple. Here is the example using AJAX to retrieve JSON data with Datatable JQuery JS.:
```
<script>
var apiKey = "[your own apiKey]";
$(document).ready(function() {
    $('#example').DataTable( {
      "processing": true,
      "serverSide": true,
      "bSort": false,
      "cache": false,
        "ajax": {
            "url": "https://beta.LedgerXAPI.net/api/estate/token/list/[proprietor code]?userId=[userId]",
            "dataSrc": "",
            "dataType": "json",
            "Content-Length" : "9119989",
            "type": "GET",
        },
        "contentType" : "application/json",
        "columns": [
            { "data": "name" },
            { "data": "category" },
            { "data": "description" }
        ]
    } );
} );
</script>
```

<br/><b>Step 5 : Sample API in Code</b><br/>
The step is simple. Here is the example using CURL PHP to interact with the API
```
<?php
$curl = curl_init();

curl_setopt_array($curl, array(
  CURLOPT_URL => "https://beta.LedgerXAPI.net/api/estate/token/list/(PROPRIETOR CODE)?userId=(USERID)",
  CURLOPT_RETURNTRANSFER => true,
  CURLOPT_ENCODING => "",
  CURLOPT_MAXREDIRS => 10,
  CURLOPT_TIMEOUT => 0,
  CURLOPT_FOLLOWLOCATION => true,
  CURLOPT_HTTP_VERSION => CURL_HTTP_VERSION_1_1,
  CURLOPT_CUSTOMREQUEST => "GET",

));

$response = curl_exec($curl);
  curl_close($curl);

echo $response;
?>
```
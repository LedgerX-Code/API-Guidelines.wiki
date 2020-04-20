The following guide uses Python as a programming language for the API to interact with your project. 
(This project is tested locally) The following steps are as explained below.



<b>Step 1 : Call The API In Your Code</b><br/>
The step is simple. For **Token List** function, you need to call the API :
```
"https://beta.LedgerXAPI.net/api/estate/token/list/(PROPRIETOR CODE)?userId=(USERID CODE)"
```
Example : <br/>
```
"https://beta.LedgerXAPI.net/api/estate/token/list/(PROPRIETOR CODE)?userId=(USERID CODE)"
```
<br/>

<b>Step 2 : Get JSON Data output of the API</b><br/>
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
    "imageUrl": "https://beta.requestAPIName.net/public/getImage/fb7851ae-7c31-4801-9239-	9575013aa38e?hash=QmPaxdPdKhQKomMDqL5Bn88aEeSjVZQuGbKDGFD4Hu6jwF",
    "documentUrl": "https://beta.requestAPIName.net/public/getDocument/fb7851ae-7c31-4801-9239-	9575013aa38e?hash=QmZPShrf945DBuRwG9CF3d3bs81YaMrJkXF4H8ZzFSoriF"
}
```

<br/><b>Step 3 : Sample API in Code</b><br/>
The step is simple. Here is the example using Python:
```
# importing the requests library
import requests
import json

#getting input
propcode, userId = input("Enter your proprietor code followed with space and then user id: ").split()

# api-endpoint
URL = "https://beta.LedgerXAPI.net/api/estate/token/list/"+propcode+"?"

# defining a params dict for the parameters to be sent to the API
PARAMS = {'userId': userId}

# sending get request and saving the response as response object
r = requests.get(url = URL, params = PARAMS)

#extracting data in json format
data = r.json()

#print output
for key in data:
	print(key['description'], key['name'], key['category'], key['image'], key['external_url'], key['document'], key['tokenId'], key['imageUrl'], key['type'])

input('Press ENTER to exit')

```
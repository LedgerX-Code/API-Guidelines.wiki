This guideline uses C# programming language and you would need to use Microsoft Visual Studio. Using API to interact with any **Ledger X** applications is really simple.

<br/><b>Step 1 : Prepare Response Model</b><br/>
Create a response model for each API functions. Make sure your response model property name is the same as in the JSON format. Here is the sample of JSON format for the **Token Verify** (function/API name) <br/>
```
{
        "description": "Pajakan PTG/BPT/SEL 2/58/087(KL)",
        "name": "Lot 1876547 Mukim Kajang",
        "category": "PTG/BPT/SEL 2/58/087(KL),Lot 1876547.,Lot 1876547",
        "image": "QmPaxdPdKhQKomMDqL5Bn88aEeSjVZQuGbKDGFD4Hu6jwF",
        "external_url": null,
        "document": "QmZPShrf945DBuRwG9CF3d3bs81YaMrJkXF4H8ZzFSoriF",
        "tokenId": 197,
        "imageUrl": "https://beta.requestAPIName.net/public/getImage/fb7851ae-7c31-4801-9239-9575013aa38e?hash=QmPaxdPdKhQKomMDqL5Bn88aEeSjVZQuGbKDGFD4Hu6jwF",
        "type": null
    }
```

<br/> We moved to the example model which is to let the code to call each data available in the blockchain.For verify token : <br/>

```
using Newtonsoft.Json;

namespace UniDemo.Services.ResponseModel
{
    public class VerifyTokenResponseModel
    {

        [JsonProperty(PropertyName = "ipfsImageHash")]
        public string ipfsImageHash { get; set; }

        [JsonProperty(PropertyName = "name")]
        public string name { get; set; }

        [JsonProperty(PropertyName = "description")]
        public string description { get; set; }

        [JsonProperty(PropertyName = "externalURL")]
        public string externalURL { get; set; }

        [JsonProperty(PropertyName = "category")]
        public string category { get; set; }

        [JsonProperty(PropertyName = "ipfsDocumentHash")]
        public string ipfsDocumentHash { get; set; }

        [JsonProperty(PropertyName = "recipientWallet")]
        public string recipientWallet { get; set; }

        [JsonProperty(PropertyName = "tokenName")]
        public string tokenName { get; set; }

        [JsonProperty(PropertyName = "imageUrl")]
        public string imageUrl { get; set; }

        [JsonProperty(PropertyName = "documentUrl")]
        public string documentUrl { get; set; }
    }
}
```

<br/> <b>Step 2 : Service </b> <br/>
First, use NuGet package manager to install the Web API Client Libraries package. Make sure all of the necessary libraries is added to your project.<br/>
```
using System;
using System.Net;
using System.Net.Http;
using System.Net.Http.Headers;
using System.Threading.Tasks;
```

<br/>The HttpClient is intended to be instantiated once and reused throughout the life of an application. <br/>
```
static HttpClient client = new HttpClient();
```
Get the URL path of the request you want to get. Sets the base URI for HTTP requests. Change the port number to the port used in the server app. Sets the Accept header to "application/json". 

```
public async Task<ActionResult> VerifyToken(string path)
{
   // URL path
   path = "https://beta.requestAPIName.net/api/estate/token/list/se13260?userId=e8dc0879-3da0- 40e2-bba9-06f4b02da9b4&tokenId=197";
   // Update port # in the following line.
   client.BaseAddress = new Uri("https://beta.requestAPIName.net");
   client.DefaultRequestHeaders.Accept.Clear();
   client.DefaultRequestHeaders.Accept.Add(
   new MediaTypeWithQualityHeaderValue("application/json"));

    VerifyTokenViewModel model = null;
    HttpResponseMessage response = await client.GetAsync(path);
    if (response.IsSuccessStatusCode)
      {
         model = await response.Content.ReadAsAsync<VerifyTokenViewModel>();
      }
    return View(model);
}
```
The GetAsync method sends the HTTP GET request. When the method completes, it returns an HttpResponseMessage that contains the HTTP response. Assign the HTTP response to your response model. That’s it! now you can call the Api from your controller. For more detailed info please visit: https://docs.microsoft.com/en-us/aspnet/web-api/overview/advanced/calling-a-web-api-from-a-net-client 
The following guide uses Java as a programming language for API to interact with your project. 
(This project is tested locally) The following steps are as explained below.


<b>Step 1 : JAVA Library </b><br/>
To call the API URL, a Java library is needed before you can proceed with the implementation of API in your code :
```
import java.net.HttpURLConnection;
```
>Each HttpURLConnection instance is used to make a single request but the underlying network connection to the HTTP server may be transparently shared by other instances. Calling the close() methods on the InputStream or OutputStream of an HttpURLConnection after a request may free network resources associated with this instance but has no effect on any shared persistent connection. Calling the disconnect() method may close the underlying socket if a persistent connection is otherwise idle at that time.
<br/>

<b>Step 2 : Call The API In Your Code</b><br/>
The step is simple. For **Token List** function, you need to call the API :
```
URL url = new URL("https://beta.LedgerXAPI.net/api/estate/token/list/"+propcode+"?userId="+userId);
```
<br/>

<b>Step 3 :Get JSON Data output of the API</b><br/>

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

<br/><b>Step 4 : Sample API in Code</b><br/>
The step is simple. Here is the example using Java:
```
import java.io.BufferedReader;
import java.io.IOException;
import java.io.InputStreamReader;
import java.net.HttpURLConnection;
import java.net.MalformedURLException;
import java.net.URL;
import java.util.Scanner;

public class test {


	public static void main(String[] args) {

		Scanner verify = new Scanner(System.in);
		String propcode,userId;
		System.out.println("Enter Proprietor Code");
		propcode = verify.nextLine();
		System.out.println("Enter UserID Code");
		userId = verify.nextLine();
		
		
	  try {

		URL url = new URL("https://beta.LedgerXAPI.net/api/estate/token/list/"+propcode+"?userId="+userId);
		HttpURLConnection conn = (HttpURLConnection) url.openConnection();
		conn.setRequestMethod("GET");
		conn.setRequestProperty("Accept", "application/json");

		if (conn.getResponseCode() != 200) {
			throw new RuntimeException("Failed : HTTP error code : "
					+ conn.getResponseCode());
		}

		BufferedReader br = new BufferedReader(new InputStreamReader(
			(conn.getInputStream())));

		String output;
		System.out.println("Output from Server .... \n");
		while ((output = br.readLine()) != null) {
			System.out.println(output);
			//array
		}

		conn.disconnect();

	  } catch (MalformedURLException e) {

		e.printStackTrace();

	  } catch (IOException e) {

		e.printStackTrace();

	  }

	}

}

```
# Request Format
### All the request should include:
* **POST** Requests
* Header **Content-Type** set to **application/json**
* Contain a JSON Payload
### If everything is successful, the server will respond with:
* Successful status **2XX**
* An empty payload
### If something wrong happened, the server will respond with:
* A **4XX** [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
`\n{`
    `"error": "Short description of the error",`
    `"errorMessage": "Longer description which can be shown to the user",`
    `"cause": "Cause of the error" // optional`
`}`
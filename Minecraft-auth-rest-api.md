# Request Format
#### All the request should include:
* **POST** Requests
* Header **Content-Type** set to **application/json**
* Contain a JSON Payload
* Also it is based on REST Api
#### If everything is successful, the server will respond with:
* Successful status **2XX**
* An empty payload
#### If something wrong happened, the server will respond with:
* A **4XX** [HTTP status code](http://en.wikipedia.org/wiki/List_of_HTTP_status_codes)
```
{
    "error": "Short description of the error",
    "errorMessage": "Longer description which can be shown to the user",
    "cause": "Cause of the error" // optional
}
```

***

# Authenticate
Authenticate the user with their password.
#### Endpoint
`/authenticate`
#### Payload
```
{
    "agent": {                              // defaults to Minecraft
        "name": "Minecraft",                // For Mojang's other game Scrolls, "Scrolls" should be used
        "version": 1                        // This number might be increased
                                            // by the vanilla client in the future
    },
    "username": "mojang account name",      // Can be an email address or player name for
                                            // unmigrated accounts
    "password": "mojang account password",
    "clientToken": "client identifier",     // optional
    "requestUser": true                     // optional; default: false; true adds the user object to the response
}
```
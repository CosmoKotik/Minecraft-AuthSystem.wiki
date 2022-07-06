# Request Format
#### All of the requests should include:
* **POST** Requests or **GET** Requests in some cases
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
ClientToken should be randomly generated UUID V4 by the client on it's first run, but in our case, the server generates it. The response is given only if the password is present and correct. Else it returns 404 Not Found.
#### Response
```
{
    "user": {
        "username": "user@email.example", // will be account username for legacy accounts
        "properties": [
            {
                "name": "preferredLanguage",
                "value": "en-us"
            },
            {
                "name": "registrationCountry",
                "value": "country" // 2L country (e.g. US)
            }
        ],
        "id": "hexadecimal string" // This is the remoteID for the user
    },
    "clientToken": "client identifier",
    "accessToken": "random access token", // hexadecimal or JSON-Web-Token (unconfirmed) [The normal accessToken can be found in the payload of the JWT (second by '.' separated part as Base64 encoded JSON object), in key "yggt"]
    "availableProfiles": [
        {
            "name": "player username",
            "id": "hexadecimal string" // UUID of the account
        }
    ],
    "selectedProfile": {
        "name": "player username",
        "id": "hexadecimal string" // UUID of the account
    }
}
```

# Refresh
It refreshes a valid accessToken.
#### Endpoint
`/refresh`
#### Payload
```
{
    "accessToken": "valid accessToken",
    "clientToken": "client identifier",  // This needs to be identical to the one used
                                         // to obtain the accessToken in the first place
    "selectedProfile": {                 // optional; sending it will result in an error
        "id": "profile identifier",      // hexadecimal
        "name": "player name"
    },
    "requestUser": true                  // optional; default: false; true adds the user object to the response
}
```
The provided accessToken gets invalidated and generated to a new one.
#### Response
```
{
    "accessToken": "random access token",      // hexadecimal
    "clientToken": "client identifier",        // identical to the one received
    "selectedProfile": {
        "id": "profile identifier",            // hexadecimal
        "name": "player name"
    },
    "user": {                                  // only present if requestUser was true in the request payload
        "username": "user@email.example",      // email for Mojang accounts or account username for legacy Minecraft accounts
        "id": "user identifier",               // hexadecimal
        "properties": [
            {
                "name": "preferredLanguage",   // might not be present for all accounts
                "value": "en"                  // Java locale format (https://docs.oracle.com/javase/8/docs/api/java/util/Locale.html#toString--)
            },
            {
                "name": "twitch_access_token", // only present if a twitch account is associated (see https://account.mojang.com/me/settings)
                "value": "twitch oauth token"  // OAuth 2.0 Token; alphanumerical; e.g. https://api.twitch.tv/kraken?oauth_token=[...]
                                               // the Twitch API is documented here: https://github.com/justintv/Twitch-API
            }
        ]
    }
}
```

# Validate
It is used for to check if the clientToken is still useable. It can become unusable if you played on another PC with the same account. Usually this method is called without a clientToken. If clientToken is provided, it should match the accessToken on the server. By default, Minecraft Launcher send a clientToken to /validate.
#### Endpoint
`/validate`
#### Payload
```
{
    "accessToken": "valid accessToken",
    "clientToken": "associated clientToken"
}
```
#### Response
Returns an empty payload (204 No Content) if successful, an error JSON with status 403 Forbidden otherwise.

# Signout
Invalidates accessToken using account's username and password. Usually done by the launcher.
####
`/signout`
#### Payload
```
{
    "username": "mojang account name",
    "password": "mojang account password"
}
```
#### Response 
Returns an empty payload if successful.

# Invalidate
Invalidates accessToken using a client/access token pair.

####
`/invalidate`

#### Payload
```
{
    "accessToken": "valid accessToken",
    "clientToken": "client identifier"
}
```
#### Response
Returns an empty payload if successful.

# Username to UUID

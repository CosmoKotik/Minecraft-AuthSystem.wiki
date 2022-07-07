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

<html>
<body>
<!--StartFragment-->

Error | Cause | Error message | Notes
-- | -- | -- | --
Method Not Allowed |   | The method specified in the request is not allowed for the resource identified by the request URI | Something other than a POST request was received.
Not Found |   | The server has not found anything matching the request URI | Non-existing endpoint was called.
ForbiddenOperationException | UserMigratedException | Invalid credentials. Account migrated, use email as username. |  
ForbiddenOperationException |   | Invalid credentials. Invalid username or password. |  
ForbiddenOperationException |   | Invalid credentials. | Too many login attempts with this username recently (see /authenticate). Note that username and password may still be valid!
ForbiddenOperationException |   | Invalid token. | accessToken was invalid.
ForbiddenOperationException |   | Token does not exist. | accessToken was used in another session that was issued AFTER this session.
ForbiddenOperationException |   | Forbidden | Username/password was not submitted or password is less than 3 characters.
IllegalArgumentException |   | Access token already has a profile assigned. | Selecting profiles isn't implemented yet.
IllegalArgumentException |   | Invalid salt version | ???
Unsupported Media Type |   | The server is refusing to service the request because the entity of the request is in a format not supported by the requested resource for the requested method | Data was not submitted as application/json
ResourceException |   | Gone (410) - The requested resource is no longer available at the server and no forwarding address is known | Account was migrated to Microsoft account
GoneException |   | Gone (410) - The requested resource is no longer available at the server and no forwarding address is known | Account was migrated to a Microsoft account

<h2 style="color: rgb(0, 0, 0); background: none rgb(255, 255, 255); font-weight: normal; margin: 1em 0px 0.25em; overflow: hidden; padding: 0px; border-bottom: 1px solid rgb(162, 169, 177); font-size: 1.5em; font-family: &quot;Linux Libertine&quot;, Georgia, Times, serif; line-height: 1.3; font-style: normal; font-variant-ligatures: normal; font-variant-caps: normal; letter-spacing: normal; orphans: 2; text-align: start; text-indent: 0px; text-transform: none; white-space: normal; widows: 2; word-spacing: 0px; -webkit-text-stroke-width: 0px; text-decoration-thickness: initial; text-decoration-style: initial; text-decoration-color: initial;"><span class="mw-headline" id="Authenticate">Authenticate</span></h2><!--EndFragment-->
</body>
</html>

***

# Authenticate
Authenticate the user with their password.
#### 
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
#### 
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
#### 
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
####
`GET https://api.mojang.com/users/profiles/minecraft/<username>`
This request will return the name and the uuid
#### Response
```
{
    "name": "_CosmoKotik_",
    "id": "eb2f758d77224fe6b7e206aacab45ffd"
}
```
* id represents the uuid
* name is the current name of the uuid, not of the request
* legacy only appears when true (not migrated to mojang account, in our case it is always true) 
* demo only appears when the account is unpaid/free
If there is no player with the given username an HTTP status code 204 (No Content) is sent without any HTTP body.

# Usernames to UUIDs
####
`POST https://api.mojang.com/profiles/minecraft`
This will return player UUID's and more
#### Payload
```
[
    "foo",
    "bar",
    "nonExistingPlayer"
]
```
#### Headers
```
Content-Type: application/json
```
#### Response
```
[
    {
        "id": "14f19f5050cb44cd9f0bbe906ad59753",
        "name": "Bar"
    },
    {
        "id": "9b15dea6606e47a4a241420251703c59",
        "name": "Foo"
    }
]
```
* Name has to be case corrected (ex: not foo but Foo, the first letter should be capitalized)
* legacy only appears when true (profile not migrated to mojang.com, in our case is always true)
* demo only appears when true (when the account is unpaid/free)
* BadRequestException is returned when any of the usernames is null or otherwise invalid
* Name array limit of 10 names per request

#UUID to Profile and Skin/Cape
####
`GET https://sessionserver.mojang.com/session/minecraft/profile/<uuid>`
This will return player's username and additional information about them (e.g. skins)

#### Response
```
{
    "id": "<profile identifier>",
    "name": "<player name>",
    "properties": [ 
        {
            "name": "textures",
            "value": "<base64 string>",
            "signature": "<base64 string; signed data using Yggdrasil's private key>" // Only provided if ?unsigned=false is appended to url
        }
    ]
}
```
* "legacy": true will appear in the response if the user has not migrated their minecraft.net account to mojang (in our case is always true)
The "value" base64 string for the "textures" object decoded:
```
{
    "timestamp": <java time in ms>,
    "profileId": "<profile uuid>",
    "profileName": "<player name>",
    "signatureRequired": true, // Only present if ?unsigned=false is appended to url
    "textures": {
        "SKIN": {
            "url": "<player skin URL>"
        },
        "CAPE": {
            "url": "<player cape URL>"
        }
    }
}
```
* If no custom skin has been set, then "SKIN" will be missing. Same thing with "CAPE"

# Profile Information
####
`GET https://api.minecraftservices.com/minecraft/profile`
This API endpoint get information about current account including UUID, username, skins, capes

#### Headers
`Authorization: Bearer <access token>`
#### Response
```
{
    "id": "<profile UUID>",
    "name": "<profile name>",
    "skins": [
        {
            "id": "8c94945e-d0b4-4df8-97d1-d8d397624f93",
            "state": "ACTIVE",
            "url": "<URL to the skin image>",
            "variant": "CLASSIC" // Either SLIM or CLASSIC
        }
    ],
    "capes": []
}
```

# Player Certificates
####
`POST https://api.minecraftservices.com/player/certificates`
This API endpoint fetches the Mojang provided key-pair for a player, which are used for cryptographically signing chat messages.
#### Headers
`Authorization: Bearer <access token>`
#### Response
```
{
  "keyPair": {
    "privateKey": "-----BEGIN RSA PRIVATE KEY-----\n ... \n-----END RSA PRIVATE KEY-----\n",
    "publicKey": "-----BEGIN RSA PUBLIC KEY-----\n ... \n-----END RSA PUBLIC KEY-----\n"
  },
  "publicKeySignature": "[base64 string; signed data]",
  "expiresAt": "2022-04-30T00:11:32.174783069Z",
  "refreshedAfter": "2022-04-29T16:11:32.174783069Z"
}
```

# Joining a server
Both server and client need to make a request to `sessionserver.mojang.com` if the server is in online-mode.
### Client
The client generates hash in sha1 of the server id. It hashes with a shared secret and server's encoded public key from Encryption Request.
```
sha1(Notch) :  4ed1f46bbe04bc756bcb17c0c7ce3e4632f06a48
sha1(jeb_)  : -7c9d5b0044c130109a5d7b5fb5c317c02b4e28c1
sha1(simon) :  88e16a1019277b15d58faf0541e11910eb756f6
```
The requests are send via HTTP POST to 
`https://sessionserver.mojang.com/session/minecraft/join`
#### Payload
```
  {
    "accessToken": "<accessToken>",
    "selectedProfile": "<player's uuid without dashes>",
    "serverId": "<serverHash>"
  }
```
The fields <accessToken> and the player's uuid were received by the client during [authentication](https://wiki.vg/Authentication#Authenticate).

If everything goes well, the client will receive a "HTTP/1.1 204 No Content" response.

The server will respond with "HTTP/1.1 403 Forbidden" if the player's Xbox profile has multiplayer disabled, with the following response:
```
{
    "error": "InsufficientPrivilegesException",
    "path": "/session/minecraft/join"
}
```
### Server
After decrypting the shared secret in the second Encryption Response, the server generates the login hash as above and sends a HTTP GET to
`https://sessionserver.mojang.com/session/minecraft/hasJoined?username=username&serverId=hash&ip=ip`
The username is case insensitive and must match the client's username (which was received in the Login Start packet). Note that this is the in-game nickname of the selected profile, not the Mojang account name (which is never sent to the server). Servers should use the name sent in the "name" field.

The ip field is optional and when present should be the IP address of the connecting player; it is the one that originally initiated the session request. The notchian server includes this only when prevent-proxy-connections is set to true in server.properties.

The response is a JSON object containing the user's UUID and skin blob
```
{
    "id": "<profile identifier>",
    "name": "<player name>",
    "properties": [ 
        {
            "name": "textures",
            "value": "<base64 string>",
            "signature": "<base64 string; signed data using Yggdrasil's private key>"
        }
    ]
}
```
The "value" base64 string for the "textures" object decoded:
```
{
    "timestamp": <java time in ms>,
    "profileId": "<profile uuid>",
    "profileName": "<player name>",
    "signatureRequired": true, // Only present if ?unsigned=false is appended to url
    "textures": {
        "SKIN": {
            "url": "<player skin URL>"
        },
        "CAPE": {
            "url": "<player cape URL>"
        }
    }
}
```
The "id" and "name" fields are then sent back to the client using a Login Success packet. The profile id in the json response has format "11111111222233334444555555555555" which needs to be changed into format "11111111-2222-3333-4444-555555555555" before sending it back to the client.

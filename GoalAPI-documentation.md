# Overview
This describes the resources that make up the GoalAPI.com API-v1.

1.  [Current version](#current-version)
1.  [Schema](#schema)
1.  [Authentication](#authentication) 
1.  [Root endpoint](#root-endpoint) 
1.  [Error responses](#error-responses)
1.  [Pagination](#pagination)
1.  [HTTP Redirects](#http-redirects) 


## Current version
By default, all requests receive the **v1** version of the API. We encourage you to explicitly request this version the path of your requests specifying /v1 endpoint after hostname.

## Authentication using API key
There is one way for authentication through GoalAPI-v1: clients must send API key inside `X-AUTH-APIKEY` header. 
The service will send `403 Forbidden` answer, for all requests without valid API key. 

```bash
curl -i  'http://api.goalapi.com/v1/tournaments/rus_pl'

HTTP/1.1 403 Forbidden - Request must contain X-AUTH-APIKEY header  
Content-Type: application/json
```
 
In order to work with our service the client must have API key value, regularly we give API keys after registration. Please [contact support](mailto:support@goalapi.com) for more details on registration on our service.

```bash
curl -i  'http://api.goalapi.com/v1/' -H "X-AUTH-APIKEY: apikey-value"

HTTP/1.1 200 OK
Content-Type: application/json
```

## Schema
All API access is over HTTP, and accessed from the `http://api.github.com`. Currently **v1** supports only one media type which is _application/json_ and all responses will have `Content-Type: application/json` header. All data is sent and received as JSON.  

```bash
curl -i  'http://api.goalapi.com/v1/' -H "X-AUTH-APIKEY: apikey-value"

HTTP/1.1 200 OK
Content-Type: application/json
X-API-Version: 1

{
    "_links": {
        "tournaments": {
            "href": "/tournaments/"
        }
    },
    "status": "ok",
    "apikey_md5": "e4da3baaaaaaaaaaaaaaaa0674a318d5",
    "expirationTime": {
        "date_time": "2017-08-01T22:49:08+00:00",
        "timestamp": 1501627748
    }
}
```


## Root endpoint
## Error responses
## Pagination
## HTTP Redirects

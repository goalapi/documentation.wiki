# Overview
This describes the resources that make up the GoalAPI.com API-v1.

1.  [Current version](#current-version)
1.  [Media types](#media-types) 
1.  [Schema](#schema)
1.  [Authentication](#authentication) 
1.  [Root endpoint](#root-endpoint) 
1.  [Error responses](#error-responses)
1.  [Pagination](#pagination)
1.  [HTTP Redirects](#http-redirects) 


## Current version
By default, all requests receive the **v1** version of the API. We encourage you to explicitly request this version the path of your requests specifying /v1 endpoint after hostname.
 
## Media types
Currently **v1** supports only one media type which is _application/json_ and all responses will have 
`Content-Type: application/json` header.

## Schema
All API access is over HTTP, and accessed from the `http://api.github.com`. All data is sent and received as JSON.  
```bash
curl -i  'http://api.goalapi.com/v1/tournaments/rus_pl'

HTTP/1.1 403 Forbidden - Request must contain X-AUTH-APIKEY header  
Content-Type: application/json
```

## Authentication 
There is one way for authentication through GoalAPI-v1: clients must send API key inside `X-AUTH-APIKEY` header. The API key should be taken by clients during registration on service.

## Root endpoint
## Error responses
## Pagination
## HTTP Redirects

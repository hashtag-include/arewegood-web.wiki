The REST API lets you push `logs` to arewegood from anything that can make an HTTPS request.

## Reference

+ All API access is via the `https://api.arewegood.io` url.
+ All requests must be authenticated with either `?access_token=...` in the request query string, or set the `Authentication` header to `Bearer ...` where `...` is the api key of the repository you are logging data for (retrieved from arewegood ui). 
+ All requests must also set the `Content-Type` header to `application/json`.


### POST /logs
Pushes logs for the repository represented by the api key (defined via authenticate reference above).

__Content__:
```
{
  logs: [
    {type:"", data: ...},
    ....
  ]
}
```
>__type__: a string that represents the type of log message that is being sent. Supported types are _info, error, debug, trace_ (each represents a level of logging). 

>__data__: any arbitrary content of a log message.

__Response__:
A successful response will contain __no body__ and a status code of `200`. Failure will yield a different status code, and an optional json response containing an `{error:""}` message.
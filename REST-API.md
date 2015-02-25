The REST API lets you push `logs` to arewegood from anything that can make an HTTP request.

## Reference

All API access is via the `http://arewegood.io` url. All requests must be authenticated with the `?access_token=...` in the request or `Authentication: Bearer ...` in the header where `...` is the api key of the repository you are logging for. All requests must also set the `Content-Type` in the header to 'application/json'.


### POST /logs:access_token
Pushes logs for the repository represented by the api key.

__Content__:
```
{
  logs: [
    {type:"", data: ...},
    ....
  ]
}
```
>__type__: a string that represent the type of log message that is being sent. Supported types are _info, error, debug, trace_ (each represents a level of logging). 

>__data__: any arbitrary content of a log message.

#### Response
A successful response will contain __no body__ and a status code of `200`
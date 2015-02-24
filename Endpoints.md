# General expectations/guidelines

+ All messages sent to/from API endpoints will be represented as JSON over the wire, with the `Content-Type` header set to `application/json`.
+ All JSON messages will contain two top level fields. `type` is a string that represents the type of message. supported types are __info, error, debug, trace__ (each represents a level of logging). `data` can contain any arbitrary content of a log message, and is therfore _weaktyped_.
+ All messages must contain authentication, in the form of __either__ `?access_token=...` or `Authentication: Bearer ...` where `...` represents the `api key` you've gotten from the web service for logging to a specific repository.

# Endpoints and their expected payloads

## /LOGS [POST]

```
{
  logs: [
    {type:"", data: ...},
    ....
  ]
}
```
The logs endpoint takes logs data, for a specific repository (based on the authorization info present, see above). A successful response should have __no body__, and a status code of `200`.

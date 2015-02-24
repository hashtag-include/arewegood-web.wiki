# General expectations/guidelines

+ All messages sent to/from API endpoints will be represented as JSON over the wire, with the `Content-Type` header set to `application/json`.
+ All JSON messages will contain two top level fields. `type` is a string that represents the type of message. supported types are __info, error, debug, trace__ (each represents a level of logging). `data` can contain any arbitrary content of a log message, and is therfore _weaktyped_.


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


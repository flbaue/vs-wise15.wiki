# Registering Service

To register a service you must execute a POST request to ```https://vs-docker.informatik.haw-hamburg.de/ports/8053/services```

The JSON body definition is
```
{
    "type": "object",
    "$schema": "http://json-schema.org/draft-03/schema",
    "id": "service",
    "required": true,
    "properties": 
    {
        "name": 
        {
            "type": "string",
            "required": true
        },
        "description": 
        {
            "type": "string"
        },
        "service": 
        {
            "type": "string",
            "required": true
        },
        "uri": 
        {
            "type": "string",
            "required": true
        }
    }
}
```

Example:
```
{
  "name": "My Service Name",
  "description": "My Service Description",
  "service": "service type",
  "uri": "http://my-service-uri"
}
```

## name
In order to easily locate services we should use clear uniq names like
- "SuperTeamGamesService"
- "SuperTeamDiceService"
- "SuperTeamBoardsService"
- "SuperTeamBanksService"
- "SuperTeamEventsService"
- etc..

## service type
The service type must be one of these ```["dice","jail","games","boards","player","banks","events", etc...]```. please check the documentation on this.

## uri
The URI should be like this ``https://vs-docker.informatik.haw-hamburg.de/cnt/{IP-address}/{Port}```

The IP-address can be checked with ```String ip = InetAddress.getLocalHost().getHostAddress();```
For Spark the port is usually ```4567```
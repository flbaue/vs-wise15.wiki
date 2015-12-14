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
- "SuperTeamBrokersService"
- etc..

## service type
The service type must be one of these ```["dice","jail","games","boards","player","banks","events", "brokers", etc...]```. please check the documentation on this.

## uri
The URI should be like this ```https://vs-docker.informatik.haw-hamburg.de/ports/{Port}```

The Port consist of ```1{HAW-Account-Number}{Docker-Folder-Number}```

For Example: 
```
HAW-Account: AAA555
Docker: docker_2
=> Port: 15552
```

## docker folder
- DiceService: docker_0
- GamesService: docker_1
- BanksService 1: docker_2
- BanksService 2: docker_3
- BoardsService: docker_4
- EventsService: docker_5
- BrokersService: docker_6
- etc...
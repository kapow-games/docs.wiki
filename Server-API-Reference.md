### Authentication
Your server side code needs to define a publicly accessible `getToken` function that returns the token mentioned in the Developer Dashboard, as follows:
```
getToken = function() {
  return 'super_secure_token';
}
```

### APIs
These are APIs that can be accessed by your server JavaScript file.
##### sendData(data, fromPlayerId, roomId, successCb, failureCb)
> Broadcasts `data` to all players in the room on behalf of the specified player as a `move`. This triggers the [`onMessageReceived(message)`](https://github.com/kapow-games/docs/wiki/API-Reference#onmessagereceivedmessage) function for every player.

##### lockRoom(roomId, successCb, failureCb)
> Locks a room, preventing more players from joining. This is relevant in the case of games against random players, where the players explicitly express interest to starting a game although the room has not been filled with players yet.

##### unlockRoom(roomId, successCb, failureCb)
> Unlocks a room, leaving it open for players to join. This is relevant for games like Poker, where the gameplay allows for players to join and leave the table (/room) midway.

##### kickPlayer(roomId, playerId, successCb, failureCb)
> Removes the player identified by `playerId` from the room identified by `roomId`.

##### setNextPlayer(playerId, roomId, successCb, failureCb)
> Tells every player in the room whose turn it is next. This triggers the `onTurnChanged(playerId)` function on the client side.

##### endGame([`ranks`](https://github.com/kapow-games/docs/wiki/Objects#ranks), roomId, successCb, failureCb)
> Broadcasts the [`ranks`](https://github.com/kapow-games/docs/wiki/Objects#ranks) within the room as an `outcome` and saves it on Kapow servers.

##### sendNotification(playerId, notification, successCb, failureCb)
> Sends [`notification`](https://github.com/kapow-games/docs/wiki/Objects#notification) to the specified player.

##### scheduleRpc(functionName, parameter, delayInMinutes, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in minutes. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### scheduleRpcInRoom(roomId, functionName, parameter, delayInMinutes, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in minutes, in the context of the room specified by `roomId`. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### <[`String`]> getPlayerId()
> Returns the identifier of the player who invoked the RPC.

##### <[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)> getRoomInfo(successCb, failureCb)
> Returns information regarding the room in whose context the server side code was invoked.
> If `successCb` is passed then it fetches the playerInfo and returns the response in `playerInfo` and executes `successCb`.
> in case of any of the playerInfo details are not found it executes the `failureCb` and returns its response.

##### getPlayerInfo(playerId, roomId, <[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)> successCb, failureCb)
> Returns information regarding the player denoted by `playerId` in the `successCb`.

##### return(response, error)
> Returns `data` as a response to the client that invoked the server side function. If there is an error, you can call `kapow.return(null, error)` to invoke the failure callback on the client.

## Lifecycle events
Note that each of these functions is to be defined inside the scope of a globally accessible game object.

##### onPlayerJoined(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when a new/invited player joins/accepts an invitation to the room.

##### onPlayerLeft(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an existing player leaves.

##### onInviteRejected(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an invited player rejects the invite.

### Storage
On demand, we'll provision a [DynamoDB](https://aws.amazon.com/dynamodb/) table or a MySQL database for you that can be used for storing and retrieving data.

### Libraries
These third-party libraries are at your disposal:
* [request](https://github.com/request/request)
* [sql](https://github.com/mysqljs/mysql)
  * Note: Kapow will perform the `createConnection` and `end` calls, you can use the library within your code to store/retrieve data without bothering about the connection setup/tear-down.

You can include them with a `require('mysql')` command.

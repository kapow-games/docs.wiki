These are APIs that can be accessed by your server JavaScript file.
##### game.sendData(data, fromPlayerId, roomId, successCb, failureCb)
> Broadcasts `data` to all players in the room on behalf of the specified player as a `move`. This triggers the [`onMessageReceived(message)`](https://github.com/kapow-games/docs/wiki/API-Reference#onmessagereceivedmessage) function for every player.

##### game.sendTurn(data, roomId, fromPlayerId, nextPlayerId, notification, successCb, failureCb)
> Broadcasts `data` to all players in the room on behalf of `fromPlayerId` as a `move` (triggering the [`onMessageReceived(message)`](https://github.com/kapow-games/docs/wiki/API-Reference#onmessagereceivedmessage) function for every player), sets the next player to `nextPlayerId`, and sends him a [`notification`](https://github.com/kapow-games/docs/wiki/Objects#notification) if specified. If you want to skip the part where Kapow sends the next player a notification, you can pass `null` in place of the `notification` parameter.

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

Note : Deprecated. Use [`game.end()`](https://github.com/kapow-games/docs/wiki/Server-API-Reference#gameendoutcome-roomid-successcb-failurecb)

##### game.end([`outcome`](https://github.com/kapow-games/docs/wiki/Objects#outcome), roomId, successCb, failureCb)
> Triggers the [`onGameEnd`](https://github.com/kapow-games/docs/wiki/Client-API-Reference#ongameendoutcome) callback within the room with the passed [`outcome`](https://github.com/kapow-games/docs/wiki/Objects#outcome) object and saves it on Kapow servers. Any extra data that you want the clients to receive within this callback can be set inside the `data` field of the [`outcome`](https://github.com/kapow-games/docs/wiki/Objects#outcome) object.

##### sendNotification(playerId, notification, successCb, failureCb)
> Sends [`notification`](https://github.com/kapow-games/docs/wiki/Objects#notification) to the specified player.

##### rpc.schedule(functionName, parameter, delayInMinutes, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in minutes. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### rpc.scheduleForRoom(roomId, functionName, parameter, delayInMinutes, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in seconds, in the context of the room specified by `roomId`. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### rpc.scheduleInSeconds(functionName, parameter, delayInSeconds, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in seconds. The delay in seconds should be a multiple of 10s. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### rpc.scheduleForRoomInSeconds(roomId, functionName, parameter, delayInSeconds, successCb, failureCb)
> Schedules invocation of a function referenced by `functionName` in your server side code, within a globally defined `game` object, with the specified `parameter`, after the specified time delay in seconds, in the context of the room specified by `roomId`. The delay in seconds should be a multiple of 10s. It's equivalent to invoking `game.functionName(parameter)` after a set-timeout.

##### <[`String`]> getPlayerId()
> Returns the identifier of the player who invoked the RPC.

##### <[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> getRoomInfo()
> Returns information regarding the room in whose context the server side code was invoked.
> The returned object will contain an array called `playerInfos` which will contain a list of [`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player) objects and an array called `players` which will contain a list of player-ids.

##### getPlayerInfo(playerId, roomId, <[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)> successCb, failureCb)
> Returns information regarding the player denoted by `playerId` in the `successCb`.

##### feeds.post([`feedpost`](https://github.com/kapow-games/docs/wiki/Objects#feedpost), successCb, failureCb)
> Applies the passed [`FeedPost`](https://github.com/kapow-games/docs/wiki/Objects#feedpost) object's `templateValues` to the game specific template, and publishes it to the specified player's feed.

##### boards.postScores([`scores`](https://github.com/kapow-games/docs/wiki/Objects#scores), successCb, failureCb)
> Posts the passed set of scores to Kapow's leaderboards for the specified player.

##### analytics.sendEvent(<String> eventName, {'attribute': 'map'})
> Sends out an analytics event to our servers. We'll provide a section in the Developer Dashboard where these can be queried and visualized.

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

You can include them with a `require('mysql')` command.

These are APIs that can be accessed by your server JavaScript file.
##### sendData(data, fromPlayerId, roomId, successCb, failureCb)
> Broadcasts `data` to all players in the room on behalf of the specified player. This triggers the [`onMessageReceived(message)`](https://github.com/kapow-games/docs/wiki/API-Reference#onmessagereceivedmessage) function for every player.

##### lockRoom(roomId, successCb, failureCb)
> Locks a room, preventing more players from joining. This is relevant in the case of games against random players, where the players explicitly express interest to starting a game although the room has not been filled with players yet.

##### unlockRoom(roomId, successCb, failureCb)
> Unlocks a room, leaving it open for players to join. This is relevant for games like Poker, where the gameplay allows for players to join and leave the table (/room) midway.

##### kickPlayer(roomId, playerId, successCb, failureCb)
> Removes the player identified by `playerId` from the room identified by `roomId`.

##### setNextPlayer(playerId, roomId, successCb, failureCb)
> Tells every player in the room whose turn it is next. This triggers the `onTurnChanged(playerId)` function on the client side.

##### endGame([`ranks`](https://github.com/kapow-games/docs/wiki/API-Reference#outcome), successCb, failureCb)
> Broadcasts the [`ranks`](https://github.com/kapow-games/docs/wiki/API-Reference#outcome) within the room and saves it on Kapow servers.

##### getUserInfo(<[`User`](https://github.com/kapow-games/docs/wiki/API-Reference#user)> successCb, failureCb)
> Returns information regarding the user whose device the game is running on in the `successCb`.

##### getRoomInfo(<[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)> successCb, failureCb)
> Returns information regarding the room in the `successCb`.

##### getPlayerInfo(playerId, <[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)> successCb, failureCb)
> Returns information regarding the player denoted by `playerId` in the `successCb`.

## Lifecycle events
Note that each of these functions is to be defined inside the scope of a globally accessible game object.

##### onPlayerJoined(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when a new/invited player joins/accepts an invitation to the room.

##### onPlayerLeft(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an existing player leaves.

##### onInviteRejected(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an invited player rejects the invite.
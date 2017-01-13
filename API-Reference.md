## Client
These are APIs that are available to your client side code.
##### startGameWithFriends(numberOfPlayers, <[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)> successCb, failureCb)
>Pops up an overlay asking the user to select a specific number of his friends to start a game with, indicated by `numberOfPlayers`.

##### startGameWithRandomPlayers(attributes, <[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)> successCb, failureCb)
>Creates a room with `attributes`, a valid JSON object that'll be used to match players. Eg: `{'difficultyLevel': 'medium'}`. When another player tries to start a game against random players with the same set of `attributes`, Kapow will add that player to this room.

##### invokeRPC('methodName', parameters, successCb, failureCb)

> Invokes `methodName(parameters)` within your server JavaScript file.
> The `successCb` is called with the value you return from your function.

> For example, if the `game` object of your server.js contains a function named `makeMove` as follows:
```
game.makeMove = function(move) {
  if (isValid(move)) {
    kapow.sendData(move);
    return true;
  } else {
    return false;
  }
}
```
> You can invoke this function from your client side code using:
```
kapow.invokeRPC('makeMove', move, function(wasSuccessful) {
    if (wasSuccessful) {
      console.log("Valid move");
    } else {
      console.error("Invalid move");
    }
  }, function(e) {
    console.error("Error: ", e);
  });
```
**Note that all functions that are to be invoked remotely in this way are to be defined within the scope of a globally accessible `game` object (like in the example).**

## Server
These are APIs that can be accessed by your server JavaScript file.
##### sendData(data, successCb, failureCb)
> Broadcasts `data` to all players in the room. This triggers the [`onMessageReceived(message)`](https://github.com/kapow-games/docs/wiki/API-Reference#onmessagereceivedmessage) function for every player.

##### lockRoom(successCb, failureCb)
> Locks a room, preventing more players from joining. This is relevant in the case of games against random players, where the players explicitly express interest to starting a game although the room has not been filled with players yet.

##### unlockRoom(successCb, failureCb)
> Unlocks a room, leaving it open for players to join. This is relevant for games like Poker, where the gameplay allows for players to join and leave the table (/room) midway.

##### kickPlayer(playerId, successCb, failureCb)
> Removes the player identified by `playerId` from the room.

##### endGame([`outcome`](https://github.com/kapow-games/docs/wiki/API-Reference#outcome), successCb, failureCb)
> Broadcasts the [`outcome`](https://github.com/kapow-games/docs/wiki/API-Reference#outcome) within the room and saves it on Kapow servers.

# Common
These are APIs that are available to both client and server side code.
##### getUserInfo(<[`User`](https://github.com/kapow-games/docs/wiki/API-Reference#user)> successCb, failureCb)
> Returns information regarding the user whose device the game is running on in the `successCb`.

##### getRoomInfo(<[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)> successCb, failureCb)
> Returns information regarding the room in the `successCb`.

##### getPlayerInfo(playerId, <[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)> successCb, failureCb)
> Returns information regarding the player denoted by `playerId` in the `successCb`.

##### fetchHistorySince(messageId, numberOfMessages, \<List<[`Message`](https://github.com/kapow-games/docs/wiki/API-Reference#message)>> successCb, failureCb)
> Returns a list of messages (of size `numberOfMessages`) that have been exchanged in the group since the [`message`](https://github.com/kapow-games/docs/wiki/API-Reference#message) denoted by `messageId` in the `successCb`.

##### fetchHistoryBefore(messageId, numberOfMessages, \<List<[`Message`](https://github.com/kapow-games/docs/wiki/API-Reference#message)>> successCb, failureCb)
> Returns a list of messages (of size `numberOfMessages`) that have been exchanged in the group before the [`message`](https://github.com/kapow-games/docs/wiki/API-Reference#message) denoted by `messageid` in the `successCb`.

#####  Stores
> These are available on both client side and server side. Note that these two are maintained in different contexts.
> ##### gameStore.get(key, successCb, failureCb)
> ##### gameStore.set(key, value, successCb, failureCb)
>> `gameStore` is used to store and retrieve data that is shared across multiple rooms. For example, on the client side user preferences such as in-game-sound settings (muted or not).

> ##### roomStore.get(key, successCb, failureCb)
> ##### roomStore.set(key, value, successCb, failureCb)
>> `roomStore` is used to store and retrieve data that is specific to a particular room.


## Lifecycle events
Note that each of these functions is to be defined inside the scope of a globally accessible `game` object.

### Client
##### onMessageReceived(<[`Message`](https://github.com/kapow-games/docs/wiki/API-Reference#message)>)
> Called when one of the players sends out game-data.

##### onLoad(<[`Room`](https://github.com/kapow-games/docs/wiki/API-Reference#room)>)
> Called when the game is loaded, along with a [`room`](https://github.com/kapow-games/docs/wiki/API-Reference#room) object (which can be `null` in case a room hasn’t been created yet).

##### onPause()
> Called when the game loses focus (the app is put in the background). This is an indicator for the game developer to persist the game’s state in the [`roomStore`](https://github.com/kapow-games/docs/wiki/API-Reference#roomStore).

##### onResume()
> Called when the game gains focus.

##### onGameEnd(<[`Outcome`](https://github.com/kapow-games/docs/wiki/API-Reference#outcome)>)
> Called when the server signals the end of a game.

### Server
##### onMessageDelivered(<[`Message`](https://github.com/kapow-games/docs/wiki/API-Reference#message)>)
> Called when data is delivered to the server, guaranteeing a broadcast.

### Common
##### onPlayerJoined(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when a new/invited player joins/accepts an invitation to the room.

##### onPlayerLeft(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an existing player leaves.

##### onInviteRejected(<[`Player`](https://github.com/kapow-games/docs/wiki/API-Reference#player)>)
> Called when an invited player rejects the invite.

## Objects

#### Player
```
{
    name: "Kapow User",
    id: "kapow_user_identifier",
    profileImage: "https://example.com/photo.jpg",
    affiliation: invited/accepted/left/rejected/unknown
}
```

#### User
```
{
    player: player,
    ...
}
```

#### Room
```
{
    roomId: "room_identifier",
    state: "locked"/"unlocked",
    players: [
        ...
    ]
}
```

#### Message
```
{
    messageId: "12381239182312",
    data/outcome: "..." / <outcome>
    senderId: player_id
}
```

#### Outcome
```
[
    player_1_id,
    player_2_id,
    player_3_id,
]
```
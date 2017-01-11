# Client
These are APIs that are available to your client side code.
###### startGameWithFriends(numberOfPlayers, <Room> successCb, failureCb)
>Pops up an overlay asking the user to select a specific number of his friends to start a game with, indicated by `numberOfPlayers`.

###### startGameWithRandomPlayers(attributes, <Room> successCb, failureCb)
>Creates a room with `attributes`, a valid JSON object that'll be used to match players. Eg: `{'difficultyLevel': 'medium'}`. When another player tries to start a game against random players with the same set of `attributes`, Kapow will add that player to this room.

###### invokeRPC('methodName', parameters, successCb, failureCb)

> Invokes `methodName(parameters)` within your server JavaScript file.
> The `successCb` is called with the value you return from your function.

> For example, if your server.js contains
```
makeMove(move) {
  if (isValid(move)) {
    kapow.sendData(move);
    return true;
  } else {
    return false;
  }
}
```
> You can invoke this function from your client side code using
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

# Server
These are APIs that can be accessed by your server JavaScript file.
###### sendData(data, successCb, failureCb)
> Broadcasts `data` to all players in the room. This triggers the `onDataReceived(data)` function for every player.

###### lockRoom(successCb, failureCb)
> Locks a room, preventing more players from joining. This is relevant in the case of games against random players, where the players explicitly express interest to starting a game although the room has not been filled with players yet.

###### unlockRoom(successCb, failureCb)
> Unlocks a room, leaving it open for players to join. This is relevant for games like Poker, where the gameplay allows for players to join and leave the table (/room) midway.

###### kickPlayer(playerId, successCb, failureCb)
> Removes the player identified by `playerId` from the room.

###### endGame(outcome, successCb, failureCb)
> Broadcasts the `outcome` within the room and saves it on Kapow servers.

# Common
These are APIs that are available to both client and server side code.
* `getUserInfo(<User> successCb, failureCb)`
* `getRoomInfo(<Room> successCb, failureCb)`
* `getPlayerInfo(playerId, <Player> successCb, failureCb)`
* `fetchHistorySince(messageId, numberOfMessages, <List<Data>> successCb, failureCb)`
* `fetchHistoryBefore(messageId, numberOfMessages, <List<Data>> successCb, failureCb)`
* Stores. Note that client side and server side stores are maintained in different contexts.
  * `gameStore.get(key, successCb, failureCb)`
  * `gameStore.set(key, value, successCb, failureCb)`
  * `roomStore.get(key, successCb, failureCb)`
  * `roomStore.set(key, value, successCb, failureCb)`

# Lifecycle events
## Client
`onLoad(<Room>)`
> Called when the game is loaded, along with a `room` object (which can be `null` in case a room hasn’t been created yet).

`onPause()`
>Called when the game loses focus. This is an indicator for the game developer to persist the game’s state in the `roomStore`.

`onResume()`
>Called along with the existing `room` details when the game gains focus.

`onDataReceived(data)`
>Called when one of the players sends out game-data.

`onGameEnd(outcome)`
> Called when the server signals the end of a game.

## Server
`onDataDelivered(data)`
>Called when data is delivered to a particular player in the room.

## Common
`onRoomCreated(room)`
>Called when a room is created.

`onPlayerJoined(player)`
>Called when a new/invited player joins.

`onPlayerLeft(player)`
>Called when an existing player leaves.

`onInviteRejected(player)`
>Called when an invited player rejects the invite.

# Objects

## Player
```
{
	name: "Kapow User",
	id: "kapow_user_identifier",
	profileImage: "https://example.com/photo.jpg",
	affiliation: invited/accepted/left/rejected/unknown
}
```

## User
```
{
	player: player,
	...
}
```

## Room
```
{
	roomId: "room_identifier",
	state: "locked"/"unlocked",
	players: [
		...
	]
}
```

## Data
```
{
	messageId: "12381239182312",
	data/outcome: "..." / <outcome>
	senderId: player_id
}
```

## Outcome
```
[
	player_1_id,
	player_2_id,
	player_3_id,
]
```
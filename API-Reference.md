# Client
These are APIs that are available to your client side code.
* `startGameWithFriends(min, max, <Room> successCb, failureCb)`
* `startGameWithRandomPlayers(attributes, <Room> successCb, failureCb)`
* `invokeRPC('methodName', parameters, successCb, failureCb)`

# Server
These are APIs that can be accessed by your server Java Script file.
* `sendData(data, successCb, failureCb)`
* `lockRoom(successCb, failureCb)`
* `unlockRoom(successCb, failureCb)`
* `kickPlayer(playerId, successCb, failureCb)`
* `setTimeout('methodName', parameters, delayInMillis, successCb, failureCb)`
* `endGame(outcome, successCb, failureCb)`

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
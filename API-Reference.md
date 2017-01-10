# Client
* startGameWithFriends(min, max, <Room> successCb, failureCb)
* startGameWithRandomPlayers(attributes, <Room> successCb, failureCb)
* invokeRPC('methodName', parameters, successCb, failureCb)

# Server
* sendData(data, successCb, failureCb)
* lockRoom(successCb, failureCb)
* unlockRoom(successCb, failureCb)
* kickPlayer(playerId, successCb, failureCb)
* setTimeout('methodName', parameters, delayInMillis, successCb, failureCb)
* endGame(outcome, successCb, failureCb)

# Common
* getUserInfo(<User> successCb, failureCb)
* getRoomInfo(<Room> successCb, failureCb)
* getPlayerInfo(playerId, <Player> successCb, failureCb)
* fetchHistorySince(messageId, numberOfMessages, <List<Data>> successCb, failureCb)
* fetchHistoryBefore(messageId, numberOfMessages, <List<Data>> successCb, failureCb)

# Stores (client side and server side stores are maintained in different contexts)
* gameStore.get(key, successCb, failureCb)
* gameStore.set(key, value, successCb, failureCb)
* roomStore.get(key, successCb, failureCb)
* roomStore.set(key, value, successCb, failureCb)

# Lifecycle events
## Client
* onLoad(<Room>)
Called when the game is loaded, along with a `room` object (which can be `null` in case a room hasn’t been created yet).
* onPause()
Called when the game loses focus. This is an indicator for the game developer to persist the game’s state in the `roomStore`.
* onResume()
Called along with the existing `room` details when the game gains focus.
* onDataReceived(data)
Called when one of the players sends out game-data.
* onGameEnd(outcome)
Called when the server signals the end of a game.

## Server
* onDataDelivered(data)
Called when data is delivered to a particular player in the room.

## Common
* onRoomCreated(room)
Called when a room is created.
* onPlayerJoined(player)
Called when a new/invited player joins.
* onPlayerLeft(player)
Called when an existing player leaves.
* onInviteRejected(player)
Called when an invited player rejects the invite.

# Objects
* player
```
{
	name: "Kapow User",
	id: "guid@kapow.games",
	profileImage: "https://kapow.games/images/guid.jpg",
	affiliation: invited/accepted/left/rejected/unknown
}
```
* user
```
{
	player: player,
	...
}
```
* room
```
{
	roomId: "roomGuid@iris.kapow.games",
	roomUrl: "ka.pw/roomGuid",
	state: "locked"/"unlocked",
	players: [
		...
	]
}
```
* data
```
{
	messageId: "12381239182312",
	data/outcome: "..." / <outcome>
	senderId: guid@kapow.games
}
```
* outcome
```
[
	player_1@kapow.games,
	player_2@kapow.games,
	player_3@kapow.games,
]
```
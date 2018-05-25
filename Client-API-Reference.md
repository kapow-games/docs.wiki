These are APIs that are available to your client side code.

##### startSoloGame(<[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
>Returns a [`Room`](https://github.com/kapow-games/docs/wiki/Objects#room) generated offline. You can store this identifier in your game-store for future use-cases.

##### endSoloGame(successCb, failureCb)
>Tells Kapow that the solo game is over, and the app will stop listing the game in its list of currently active rooms.

##### startGame([player_1_id, player_2_id, ...], <[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)>, failureCb)
>Creates a `Room` with the mentioned players, and sends out an invitation to all of them.

##### startGameWithFriends(minimumNumberOfPlayers, maximumNumberOfPlayers, <[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
>Pops up an overlay asking the user to select a specific number of his friends to start a game with, indicated by the first two arguments.

##### startGameWithRandomPlayers(attributes, <[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
>Creates a room with `attributes`, a valid JSON object that'll be used to match players. Eg: `{'difficultyLevel': 'medium'}`. When another player tries to start a game against random players with the same set of `attributes`, Kapow will add that player to this room.

##### invitePlayers(minimumNumberOfPlayers, maximumNumberOfPlayers, <Room> successCb, failureCb)
Will display the native overlay to select and add players to the room. Will return the updated `Room` in the success callback.

##### rematch(<[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
>Creates a new `Room` with the same set of players as there are in the existing one, and sends out an invitation to all of them, ensuring that even if all players in the room request for a rematch simultaneously, only a single `Room` is created for all of them.

##### displayActiveRooms()
>Displays a pop up that shows the list of active rooms, ones where the game hasn't ended yet, that the user is a part of.

##### getActiveRooms(<[`Rooms`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
>Returns the list of active rooms, ones where the game hasn't ended yet, that the user is a part of.

##### loadRoom(roomId, successCb, failureCb)
>Loads the context of a `Room` indicated by the `roomId` to the WebView, granting access to all room specific APIs and attaching all related lifecycle callbacks.
>For example: Call this when you want to take the user to the last room he was a part of (as fetched from `getActiveRooms`) on game load.

##### unloadRoom(successCb, failureCb)
>Unloads the context of a `Room` from the WebView, removing access to all room specific APIs and detaching all related lifecycle callbacks. To be used when the user clicks on `Start a new game` while waiting to get matched with a random opponent/shares an invite link and no one has joined yet.

#### History
To fetch the moves that have been exchanged within a `Room` since the last time the game was open, either of the following two APIs can be used. Each returns a list of messages that have been exchanged in the group since the [`message`](https://github.com/kapow-games/docs/wiki/Objects#message) denoted by `messageId` in the `successCb`. This can be of multiple types as mentioned in the documentation. More messages can be fetched recursively.
In case you do not have a `messageId` to pass, you can pass `null` instead to get history from the beginning.
>##### fetchHistorySince(messageId, numberOfMessages, \<List<[`Message`](https://github.com/kapow-games/docs/wiki/Objects#message)>> successCb, failureCb)
>##### fetchHistoryBefore(messageId, numberOfMessages, \<List<[`Message`](https://github.com/kapow-games/docs/wiki/Objects#message)>> successCb, failureCb)

##### invokeRPC('methodName', parameters, successCb, failureCb)

> Invokes `methodName(parameters)` within your server JavaScript file.
> The `successCb` is called with the value you return from your function.

> For example, if your server.js contains a function named `makeMove` as follows:
```
makeMove = function(move) {
  if (isValid(move)) {
    kapow.sendData(move);
    kapow.return(true);
  } else {
    kapow.return(false);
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

##### analytics.sendEvent(<String> eventName, {'attribute': 'map'})
>Sends out an analytics event to our servers. We'll provide a section in the Developer Dashboard where these can be queried and visualized.

##### close()
>Closes the web-view and sends the user to the home-screen of Kapow.

#####  Stores
> ##### gameStore.get(key, successCb, failureCb)
> ##### gameStore.set(key, value, successCb, failureCb)
>> `gameStore` is used to store and retrieve data that is shared across multiple rooms. For example, user preferences such as in-game-sound settings (muted or not).

> ##### roomStore.get(key, successCb, failureCb)
> ##### roomStore.set(key, value, successCb, failureCb)
>> `roomStore` is used to store and retrieve data that is specific to a particular room.
If the `key` is missing in store, `successCb` is invoked with a `null` value.

##### getUserInfo(<[`User`](https://github.com/kapow-games/docs/wiki/Objects#user)> successCb, failureCb)
> Returns information regarding the user whose device the game is running on in the `successCb`.

##### getRoomInfo(<[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)> successCb, failureCb)
> Returns information regarding the room in the `successCb`. If a `room` has not been created, the `successCb` is called with `null`.

##### getPlayerInfo(playerId, <[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)> successCb, failureCb)
> Returns information regarding the player, denoted by `playerId` in the `successCb`.

##### social.share(text, medium ('facebook'/'twitter'/null), successCb, failureCb)
Shares the `text` on the selected `medium`. If the `medium` is `null` / `undefined`, the app will display the generic share dialog.

##### boards.displayScoreboard(parameters)
`parameters` is an object that defines the `metric` and the `interval`. For example:
```
{
  'metric': 'coins',
  'interval': 'daily'
}
```
Possible values for `interval` are: `daily`/`weekly`/`monthly`/`alltime`.

Note: Deprecated from JSBridge version 2.x onwards. Instead, pass following as parameter : 
```
{
  'defaultMetric': 'coins',
  'defaultInterval': 'daily',
  'defaultAudience': 'global',
  'metrics': ['coins','stars','distance'], //optional
  'onError': function(error) {...}, //optional
  'onDismiss': function(){...} //optional
}
```
`defaultAudience` can have following values : `[‘friends’, ‘country’, ‘global’]`

`metrics` is to restrict the options in scoreboard metric dropdown list. If null, all metrics will be displayed.

`onError` will be triggered if scoreboard rendering failed.

`onDismiss` will be triggered when the player comes back to game screen from scoreboard screen.

##### waitingScreen.show(parameters)
To be used to show Kapow waiting screen, intended to be rendered when the game is waiting for opponent match(in vsRandom room) or challenge acceptance(in vsFriend room), in a multiplayer room.

`parameters` is an object that defines the `onSuccess` and the `onFailure` callbacks, triggered when the API call is successfully executed or failed, respectively. For example:
```
{
  'onSuccess': function() {
                  console.log("Waiting Screen Shown");
               },
  'onFailure': function(error) {
                  console.log("Waiting Screen not shown due to : ", JSON.stringify(error));
               }
}
```

##### waitingScreen.hide(parameters)
To be used to close the Kapow waiting screen shown earlier.

`parameters` is an object that defines the `onDismiss` and the `onError` callbacks, triggered when the API call is successfully executed or failed, respectively. For example:
```
{
  'onDismiss': function() {
                  console.log("Waiting Screen succesfully dismissed");
               },
  'onError': function(error) {
                  console.log("Waiting Screen dismiss failure: ", JSON.stringify(error));
               }
}
```

## Lifecycle events
Note that each of these functions is to be defined inside the scope of a globally accessible `game` object.

##### onLoad(<[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)>)
> Called when the game is loaded, along with a [`room`](https://github.com/kapow-games/docs/wiki/Objects#room) object (which can be `null` in case a room hasn’t been created yet).
> Your game's code should only start executing from this point. Treat this as the equivalent of `document.onload`.

##### onPause()
> Called when the game loses focus (the app is put in the background). This is an indicator for the game developer to persist the game’s state in the [`roomStore`](https://github.com/kapow-games/docs/wiki/Objects#roomStore).

##### onResume()
> Called when the game gains focus.

##### onBackButtonPressed()
> Called when the user presses the back-button. Please return `true` if you are handling this particular event on your own. If not, Kapow will close the web-view.

##### onGameEnd(<[`Outcome`](https://github.com/kapow-games/docs/wiki/Objects#outcome)>)
> Called when the server signals the end of a game.

##### onTurnChange(<[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)>)
> Called as a result of a [setNextPlayer](https://github.com/kapow-games/docs/wiki/Server-API-Reference#setnextplayerplayerid-roomid-successcb-failurecb) API call. Indicates who the next player to make the move is. You can compare this with the user's own player-id to check if it's his turn currently.

##### onPlayerJoined(<[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)>)
> Called when a new/invited player joins/accepts an invitation to the room.

##### onPlayerLeft(<[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)>)
> Called when an existing player leaves.

##### onInviteRejected(<[`Player`](https://github.com/kapow-games/docs/wiki/Objects#player)>)
> Called when an invited player rejects the invite.

##### onMessageReceived(<[`Message`](https://github.com/kapow-games/docs/wiki/Objects#message)>)
> Called when one of the players sends out game-data.

##### onRoomLockStatusChange(<[`Room`](https://github.com/kapow-games/docs/wiki/Objects#room)>)
> Called when the room's lock status changes.

##### onGameExpiry()
> Called when the invite to a friend/random opponent expires. The room will be closed post this.
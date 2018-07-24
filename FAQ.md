#### Q. What's the format to be followed for sending game states?
Pseudo-code on the client side as follows:
```javascript
game.makeMove = function(move) {
  showProgressDialog();
  kapow.invokeRpc('validateAndBroadcastMove', move, function(success) {
    hideProgressDialog();
    updateMoveOnUi(move);
  }, function(error) {
    hideProgressDialog();
    if (error.cause == 'no_internet') {
      showRetryDialog();
    } else {
      showGenericErrorDialog();
    }
  });
}
```

***

#### Q. How do I save the game state on receiving `onPause` event?
Every time your `onPause` function is called, you should dump the entire game state into the `roomStore`. This can include the last messageId that you have seen and processed to render on UI. Make sure you are not saving messageId before processing it.

***

#### Q. How do I restore the game state after the game was paused?
Every time your `onPause` function is called, you should dump the entire game state into the `roomStore`, and in `onLoad` or `onResume`, fetch this from the `roomStore` and setup the interface appropriately. In addition to this, you should also call `fetchHistorySince` with the last `messageId` you have seen.

***

#### Q. How do I manage turns, nudges and turn-expiry?
On the server side:
1. Validate and broadcast the move the client sent you.
2. Store the timestamp at which the move was made by the player in the DB, in a table where a combination of `room_id` and `player_id` is the primary key.
3. Set the next player id to the opponent's ID.
4. Schedule an RPC to be invoked after a specific period of time, for a function, which when invoked checks if the player has made a move between the time when the RPC was scheduled, and the time it was actually called.
5. If he has not made a move within the duration, send a notification.

Turn expiry works on the same principles, except that you call `kapow.endGame()` instead of sending out this notification.

Pseudo-code for implementing nudges:
```javascript
game.broadcastMove = function(data) {
  if (!isValid(data.move)) {
    kapow.return(null, {
      "cause": "invalid_move"
    });
    return;
  }

  kapow.sendData(data.move, function(success) {
      var timestamp = Date.now();
      db.storeTimestampAtWhichLastMoveWasPlayed(kapow.getRoomInfo().roomId, data.playerId, timestamp);
      kapow.setNextPlayerId(opponentId, function(success) {
          kapow.rpc.scheduleForRoom(roomId, 'notifyIfNecessary', {
            'playerId': opponentId
          }, 
          ALLOWED_INACTIVITY_DURATION_IN_SECONDS,
          function(success) {
            kapow.return(success);
          }, function(failure) {
            kapow.return(null, failure);
          });
        },
        function(failure) {
          kapow.return(null, failure);
        });
    },
    function(failure) {
      kapow.return(null, failure);
    });
}

game.notifyIfNecessary = function(data) {
  db.getTimestampAtWhichLastMoveWasPlayed(kapow.getRoomInfo().roomId, data.playerId, function(timestamp) {
    var currentTimestamp = Date.now();
    var hasPlayerMovedInRoomSinceTimestamp = (currentTimestamp - timestamp) < ALLOWED_INACTIVITY_DURATION_IN_MILLIS;
    if (!hasPlayerMovedInRoomSinceTimestamp) {
      var notification = {
        'title': "Awesome Game",
        'text': "Play your turn!",
        'buttons': [{
          'text': 'Play',
          'action': 'kapow://room/open?roomId=' + kapow.getRoomInfo().roomId
        }]
      };
      kapow.sendNotification(data.playerId, notification, function() {
          kapow.return("success");
        },
        function(error) {
          kapow.return(null, error);
        });
    }
  });

}

db.storeTimestampAtWhichLastMoveWasPlayed = function(roomId, playerId, timestamp) {
  var sql = mysql.createConnection({
    host: process.env.RDS_ENDPOINT,
    user: 'username',
    password: 'password',
    database: 'db_name'
  });
  sql.connect();
  sql.query('INSERT INTO `moves` (`room_id`, `player_id`, `timestamp`) VALUES ('
    roomId + ',' + playerId + ',' + timestamp + ') ON DUPLICATE KEY UPDATE ' +
    '`room_id`=values(`room_id`),' +
    '`player_id`=values(`player_id`),' +
    '`timestamp`=values(`timestamp`);');

  sql.destroy();
}

db.getTimestampAtWhichLastMoveWasPlayed = function(roomId, playerId, callback) {
  var sql = mysql.createConnection({
    host: process.env.RDS_ENDPOINT,
    user: 'username',
    password: 'password',
    database: 'db_name'
  });
  sql.connect();
  sql.query('SELECT `timestamp` FROM `moves` WHERE `room_id`="' + roomId + '" AND `player_id`="' + playerId + '";',
    function(error, results, fields) {
      callback(results[0].timestamp);
    }
  );
  sql.destroy();
}
```

***

#### Q. How do I implement leaderboards?
##### Step 1:
Create a Board from the game details section of the [Developer Dashboard](https://dev.kapow.games).

<a href="https://f.kapowcdn.com/dafe7f11508494656856d83c"><img src="https://f.kapowcdn.com/dafe7f11508494656856d83c" height="300" width="200" ></a>


Parameters:
* Display Name: Title of the metric which will be shown on the Scoreboards interface in-app
* Metric Name: Variable for which you'll be posting the scores for
* Intervals: Intervals for which you want the scoreboards to be re-computed
* Sorting Order: The order in which the posted metrics should be sorted
* Addable Metric: Whether Kapow should add up each posted score
##### Step 2:
Add a function in your `server.js` as follows:
```javascript
game.validateAndPostScores = function(score) {
  var playerId = score.playerId;
  var coins = score.coins;
  if (isValidScore(score)) { // Perform sanity checks to ensure that the score is achievable
    kapow.boards.postScores({
      'playerId': playerId,
      'scores': {
        'total_coins': coins
      }
    }, function() {
      kapow.return("success");
    }, function(error) {
      console.error(error);
      kapow.return(null, error);
    });
  } else {
    kapow.return(null, {
      "error": "invalid_score"
    });
  }
}
```
##### Step 3:
Each time a player finishes a level, send the score to your server to be posted:
```javascript
game.onLevelEnd = function(coins) {
  kapow.getUserInfo(function(user) {
    kapow.rpc.invoke({
      functionName: 'validateAndPostScores',
      parameters: {
        'coins': coins,
        'playerId': user.player.id
      },
      invokeLazily: true
    }, successCallback, failureCallback);
  });
}
```
##### Step 4:
Finally, to display the following interface within the game:

<a href="https://f.kapowcdn.com/dafe7f1150849460878b5dcb"><img src="https://f.kapowcdn.com/dafe7f1150849460878b5dcb" height="350" width="200" ></a>

```javascript
game.showScoreboard = function() {
  kapow.boards.displayScoreboard({
    {
      'defaultMetric': 'total_coins',
      'defaultInterval': 'alltime',
      'defaultAudience': 'global',
      'onError': function(error) {...}, //optional
      'onDismiss': function(){...} //optional
}
  });
}
```
Possible values for interval are:
* `daily`
* `weekly`
* `monthly`
* `alltime`

Possible values for audience are:
* `friends`
* `country`
* `global`

***

#### Q. How do I implement Waiting Screens?
Waiting screen APIs are available on and after jsBridge 2.2.
Platform’s waiting screen api should be used by games when:
* Waiting for other players to accept (in case of friends/rematch scenario)
* Waiting for a random match to happen

##### Usage of `kapow.waitingScreen.show(parameters)`
* After making `startGameWithFriends`, `startGameWithRandom`, `rematch` calls to kapow, games should show a screen with spinner. When callbacks are invoked, do the following:
  * Success: call `waitingScreen.show`
  * Failure: Remove spinner and show appropriate error message
* Handling when room is reopened. After `onLoad` event is triggered:
  * If game has already begun continue with it.
  * If opponent has not joined yet, i.e. `affiliation` is `invited` (friend/rematch) or only one player is in the room (random match): Call `waitingScreen.show`

##### Usage of `kapow.waitingScreen.hide(parameters)`
* When `onPlayerJoined` event is triggered, games should prepare there game play screen and when it is ready call `waitingScreen.hide`

***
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
    if (error.cause == 'network_timeout') {
      showRetryDialog();
    } else {
      showGenericErrorDialog();
    }
  });
}
```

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
      var timestamp = Math.floor(Date.now() / 100);
      db.storeTimestampAtWhichLastMoveWasPlayed(kapow.getRoomInfo().roomId, data.playerId, timestamp);
      kapow.setNextPlayerId(opponentId, function(success) {
          kapow.rpc.scheduleForRoom(roomId, 'notifyIfNecessary', {
            'playerId': opponentId
          }, 
          Math.floor(ALLOWED_INACTIVITY_DURATION_IN_MILLIS/100),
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
    var currentTimestamp = Math.floor(Date.now() / 100);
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

  sql.end();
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
  sql.end();
}
```

***

#### Player
```
{
    name: "Kapow User",
    id: "kapow_user_identifier",
    profileImage: "https://example.com/photo.jpg",
    affiliation: invited/accepted/left/rejected/unknown
}
```
You can append `height` and `width` as query parameters to the `profileImage` URL to fetch the image in a specified resolution. Eg: `https://example.com/photo.jpg?height=200&width=200`.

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
    type: "solo" (will be absent if it is not solo)
    nextPlayerId: "nextPlayer@kapow.games",
    players: [
        ...
    ]
}
```

#### Message
```
{
    messageId: "12381239182312",
    type: move / outcome / turn_change / affiliation_change / room_lock_status
    data: {...} / [...]
    senderId: player_id
}
```

#### Ranks
```
{
    'player_1_id': 1,
    'player_2_id': 2,
    'player_3_id': 3
}
```

#### Outcome
```
{
    'type': 'result'/'resignation'/'draw'/'timeout'
    'ranks': {
        'player_1_id': 1,
        'player_2_id': 2
    },
    'data': {
        'extraData': 'toBeBroadcasted'
    }
}
```
`type` is to be set to `result` in case there was a conclusive outcome (win/loss).

#### FeedPost
```
{
    'playerId': 'player@kapow.games',
    'templateValues': {
        'templateKey1': 'value1",
        'templateKey2': 'value2'
    }
}
```
For a string like `{player} cleared level {level} with {starCount} stars.`, the `FeedPost` will look like:
```
{
    'playerId': 'dave@kapow.games',
    'templateValues': {
        'player': 'Dave',
        'level': '10',
        'starCount': 3
    }
}
```

#### Scores
```
{
    'playerId': 'player@kapow.games',
    'scores': {
        'metricName': value,
        'anotherMetric': anotherValue
    }
}
```
For a game that measures metrics like `gold`, `points`, and `time` for each game instance this is what the `Scores` object would look like:
```
{
    'playerId': 'player@kapow.games',
    'scores': {
        'gold': 50,
        'points': 100,
        'time': 43.21 
    }
}
```

#### Notification
```
{
    'id': 'unique_identifier', // Optional
    'title': 'My Awesome Game',
    'text': 'Hello, World!',
    'buttons': [
        {
            'text': 'Ok',
            'action': 'action'
        },
        {
            'text': 'Cancel',
            'action': 'action'
        }
    ]
}
```
`id` is an optional attribute, which when specified, will overwrite a previous notification sent to the player with the same `id`. If unspecified, Kapow will create a new notification for the player.

For example, if you've to send a nudge or turn-change notification to a player in a room, where in at any point you only want the player to have a single notification in a particular room, it would make sense to use an identifier like `nudge_{room_id}` which will over-write a previous notification for the same player if there was one.

##### Available `action`s:
* Open game: `kapow://game/open?gameId=<gameId>`
* Open a specific room: `kapow://room/open?roomId=<roomId>`
* Create a new room with a set of players: `kapow://room/create?gameId=<gameId>&playerIds=[player_1_id,player_2_id]`
* External links: `https://yoursite.com`
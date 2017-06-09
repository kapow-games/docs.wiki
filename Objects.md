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
#### Notification
```
{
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
##### Available `action`s:
* Open game: `kapow://game/open?gameId=<gameId>`
* Open a specific room: `kapow://room/open?roomId=<roomId>`
* Create a new room with a set of players: `kapow://room/create?gameId=<gameId>&playerIds=[player_1_id,player_2_id]`
* External links: `https://yoursite.com`
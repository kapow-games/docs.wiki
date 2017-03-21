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
    type: move / outcome / turn_change / affiliation_change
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
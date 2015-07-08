## Join a game

### Connect to the Server using Websockets

### Choose player name

The server asks the client for the player name:

```
{
	"type" : "REQUEST_PLAYER_NAME"
}
```

The client answers with this message:

```
{
	"type" : "CHOOSE_PLAYER_NAME",
	"data" : "Client 1"
}
```

`data`: Player name as string

### Join a Game (aka Session)

Server asks client for session:

```
{
	"type" : "REQUEST_SESSION_CHOICE",
	"data" : []
}
```

`data`: Existing sessions (games) as array of strings.

The client joins a session by sending: 

```
{
	"type" : "CHOOSE_SESSION",
	"data" : {
		"sessionChoice" : "CREATE_NEW",
		"sessionName" : "Session 1"
	}
}
```

`sessionChoice` can be: `undefined`, `CREATE_NEW`, `AUTO_JOIN` or `JOIN_EXISTING`. When using `AUTO_JOIN` the session is automatically created if it does not exist yet.


## Play the Game

### Receive cards

The server deals cards and sends 9 cards to each player:

```
{
	"type" : "DEAL_CARDS",
	"data" : [{
			"number" : 13,
			"color" : "SPADES"
		}, {
			"number" : 9,
			"color" : "DIAMONDS"
		}, {
			"number" : 12,
			"color" : "HEARTS"
		}, {
			"number" : 11,
			"color" : "HEARTS"
		}, {
			"number" : 10,
			"color" : "HEARTS"
		}, {
			"number" : 8,
			"color" : "CLUBS"
		}, {
			"number" : 11,
			"color" : "SPADES"
		}, {
			"number" : 9,
			"color" : "HEARTS"
		}, {
			"number" : 9,
			"color" : "CLUBS"
		}
	]
}
```

### Choose trumpf

One player receives the `REQUEST_TRUMPF` message. He has to choose a trumpf by sending back the `CHOOSE_TRUMPF` message.

```
{
	"type" : "REQUEST_TRUMPF",
	"data" : false
}
```

```
{
	"type" : "CHOOSE_TRUMPF",
	"data" : {
		"mode" : "TRUMPF",
		"trumpfColor" : "SPADES"
	}
}
```

Note: mode can be: "TRUMPF", "OBEABE", "UNDEUFE" or "SCHIEBE". trumpfColor is mandatory for mode TRUMPF

When the player chooses `SCHIEBE` as trumpf, his partner player receives the `REQUEST_TRUMPF` message, this time with `data` set to true to indicate that he can not use `SCHIEBE` again and actually has to choose a trumpf.

```
{
	"type" : "REQUEST_TRUMPF",
	"data" : true
}
```

When the trumpf is chosen, it is broadcasted to all players:

```
{
	"type" : "BROADCAST_TRUMPF",
	"data" : {
		"mode" : "TRUMPF",
		"trumpfColor" : "SPADES"
	}
}
```


### Play cards

#### Request: From Server
#### Receive: To Server

<-- Start request -->

`{"type":"REQUEST_CARD","data":[]}`

<-- End request -->

<-- Start receive -->

`{"type":"CHOOSE_CARD","data":{"number":13,"color":"SPADES"}}`

<-- End receive -->

<-- Start Broadcast -->

 <-- Start Send --> 

`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"SPADES"}]}`

 <-- End Send -->

 <-- Start Send --> 

`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"SPADES"}]}`
 <-- End Send -->

 <-- Start Send --> 

`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"SPADES"}]}`

 <-- End Send -->

 <-- Start Send --> 

`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"SPADES"}]}`

 <-- End Send -->

<-- End broadcast -->

<-- Start request -->

`{"type":"REQUEST_CARD","data":[{"number":13,"color":"SPADES"}]}`

<-- End request -->

<-- Start receive -->

`{"type":"CHOOSE_CARD","data":{"number":9,"color":"SPADES"}}`

<-- End receive -->



<-- Start Broadcast -->

[....]

`{"type":"BROADCAST_STICH","data":{"name":"Client 2","id":1,"playedCards":[{"number":13,"color":"SPADES"},{"number":9,"color":"SPADES"},{"number":12,"color":"SPADES"},{"number":6,"color":"SPADES"}],"teams":[{"name":"Team 2","points":42,"currentRoundPoints":42},{"name":"Team 1","points":0,"currentRoundPoints":0}]}}`

[.....]

<-- End Broadcast -->






<-- Start Broadcast -->

 <-- Start Send --> 

{"type":"BROADCAST_GAME_FINISHED","data":[{"name":"Team 2","points":2178,"currentRoundPoints":2128},{"name":"Team 2","points":2178,"currentRoundPoints":2128}]}

 <-- End Send -->

 <-- Start Send --> 

{"type":"BROADCAST_GAME_FINISHED","data":[{"name":"Team 2","points":2178,"currentRoundPoints":2128},{"name":"Team 2","points":2178,"currentRoundPoints":2128}]}

 <-- End Send -->

 <-- Start Send --> 

{"type":"BROADCAST_GAME_FINISHED","data":[{"name":"Team 2","points":2178,"currentRoundPoints":2128},{"name":"Team 2","points":2178,"currentRoundPoints":2128}]}

 <-- End Send -->

 <-- Start Send --> 

{"type":"BROADCAST_GAME_FINISHED","data":[{"name":"Team 2","points":2178,"currentRoundPoints":2128},{"name":"Team 2","points":2178,"currentRoundPoints":2128}]}

 <-- End Send -->

<-- End broadcast -->

<-- Start Broadcast -->

 <-- Start Send --> 

{"type":"BROADCAST_WINNER_TEAM","data":{"name":"Team 1","points":2532,"currentRoundPoints":2432}}

 <-- End Send -->

 <-- Start Send --> 

{"type":"BROADCAST_WINNER_TEAM","data":{"name":"Team 1","points":2532,"currentRoundPoints":2432}}

 <-- End Send -->

 <-- Start Send --> 
{"type":"BROADCAST_WINNER_TEAM","data":{"name":"Team 1","points":2532,"currentRoundPoints":2432}}

 <-- End Send -->

 <-- Start Send --> 

{"type":"BROADCAST_WINNER_TEAM","data":{"name":"Team 1","points":2532,"currentRoundPoints":2432}}

 <-- End Send -->

<-- End broadcast -->
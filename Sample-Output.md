* Setup Game

`{"type":"REQUEST_PLAYER_NAME"}`

`{"type":"CHOOSE_PLAYER_NAME","data":"Client 1"}`

`{"type":"REQUEST_SESSION_CHOICE","data":[]}`


`{"type":"CHOOSE_SESSION","data":{"sessionChoice":"CREATE_NEW","sessionName":"Session 1"}}`

Note: sessionChoice can be: `undefined`, "CREATE_NEW", "AUTO_JOIN" or "JOIN_EXISTING"

* Start Game Cycle

`{"type":"DEAL_CARDS","data":[{"number":13,"color":"spades"},{"number":9,"color":"diamonds"},{"number":12,"color":"hearts"},{"number":11,"color":"hearts"},{"number":10,"color":"hearts"},{"number":8,"color":"clubs"},{"number":11,"color":"spades"},{"number":9,"color":"hearts"},{"number":9,"color":"clubs"}]}`

`{"type":"REQUEST_TRUMPF","data":false}`

`{"type":"CHOOSE_TRUMPF","data":{"mode":"Trumpf","trumpfColor":"spades"}}`

`{"type":"BROADCAST_TRUMPF","data":{"mode":"Trumpf","trumpfColor":"spades"}}`


<-- Start request -->

`{"type":"REQUEST_CARD","data":[]}`

<-- End request -->
<-- Start receive -->
`{"type":"CHOOSE_CARD","data":{"number":13,"color":"spades"}}`
<-- End receive -->

<-- Start Broadcast -->
 <-- Start Send --> 
`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"spades"}]}`
 <-- End Send -->
 <-- Start Send --> 
`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"spades"}]}`
 <-- End Send -->
 <-- Start Send --> 
`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"spades"}]}`
 <-- End Send -->

 <-- Start Send --> 

`{"type":"PLAYED_CARDS","data":[{"number":13,"color":"spades"}]}`

 <-- End Send -->
<-- End broadcast -->

<-- Start request -->
`{"type":"REQUEST_CARD","data":[{"number":13,"color":"spades"}]}`
<-- End request -->

<-- Start receive -->
`{"type":"CHOOSE_CARD","data":{"number":9,"color":"spades"}}`
<-- End receive -->



<-- Start Broadcast -->

[....]

`{"type":"BROADCAST_STICH","data":{"name":"Client 2","id":1,"playedCards":[{"number":13,"color":"spades"},{"number":9,"color":"spades"},{"number":12,"color":"spades"},{"number":6,"color":"spades"}],"teams":[{"name":"Team 2","points":42,"currentRoundPoints":42},{"name":"Team 1","points":0,"currentRoundPoints":0}]}}`

[.....]

<-- End Broadcast -->

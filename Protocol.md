To see the message content please refer to https://github.com/webplatformz/challenge/blob/master/shared/messages/messages.js

* DEAL_CARDS to all 4 players (each player receives 9 cards)
* REQUEST_TRUMPF to player 0
* CHOOSE_TRUMPF from player 0 to Server
* BROADCAST_TRUMPF to all four players
* REQUEST_CARD to all four players, one by one, players respond by CHOOSE_CARD
* BROADCAST_STICH to all four players
* REQUEST_CARD starting from player that made the "Stich"
* and so forth until all cards are played
* BROADCAST_GAME_FINISHED
* then more games are played until one player has 2500 points
* BROADCAST_WINNER_TEAM
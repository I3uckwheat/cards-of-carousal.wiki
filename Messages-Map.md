# Introduction
Messages are the primary mean of communication between the Host and the Player. Either of them can send over a message through the socket which will in turn be relayed from server to the message recipient (or, in the case of a message coming from the host, broadcast to every connected player socket if no recipient is specified). The message is then picked up in the appropriate `Context` declaration, be it Host or Player, that parses it and dispatches the relevant Action in the `Reducer`. 

Similarly, the Server can also send messages to both the Player and the Host, thus this document aims to aggregate all information that transits in the socket no matter the source.


# Map
Here follows a brief description of the numerous messages in the application as well as the events/actions that related to them.

## Messages

### `lobby-created`:
  - Server → Host
  - Acknowledges the successful lobby creation and sets the Lobby ID (Join Code)

### `update`:
  - Host → Player
  - Updates the player's internal state to the payload passed in.


## Host Actions

### `CLOSE_GAME`:
  - Closes the host socket.

### `CREATE_LOBBY`:
  - Initializes the host socket, signalizing to the server that a lobby is to be created.

### `PLAYER_CONNECTED`:
  - Sends a confirmation to the player that they have successfully joined the lobby.


## Player Actions

### `JOIN_LOBBY`:
  - Initializes the player socket, signalizing to the server that the player has requested to join a lobby.
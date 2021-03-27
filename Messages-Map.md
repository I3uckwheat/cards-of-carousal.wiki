# Introduction
Messages are the primary mean of communication between the Host and the Player. Either of them can send over a message through the socket which will in turn be relayed from server to the message recipient (or, in the case of a message coming from the host, broadcast to every connected player socket if no recipient is specified). The message is then picked up in the appropriate `Context` declaration, be it Host or Player, that parses it and dispatches the relevant Action in the `Reducer`.

# Messages

### `update`:
  - Host → Player
  - Updates the player's internal state to the payload passed in.


# Host Actions

### `PLAYER_CONNECTED`:
  - Sends a confirmation to the player that they have successfully joined the lobby.

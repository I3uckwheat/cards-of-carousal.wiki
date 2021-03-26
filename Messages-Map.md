# Introduction
Messages are the primary mean of communication between the Host and the Player, either of them can send over a message through the socket and such message is relayed from backend to the message recipient. The messages are picked up in the appropriate `Context` declaration and parsed to be treated at the `Reducer`.

# Messages

### Update

<table class="tg">
<tbody>
  <tr>
    <td class="tg-0pky"><strong>Flow</strong></td>
    <td class="tg-0pky">From Host to Player</td>
  </tr>
  <tr>
    <td class="tg-0pky"><strong>Objective</strong></td>
    <td class="tg-0pky">To update player's internal state</td>
  </tr>
</tbody>
</table>


# Usages

### Update
- On PLAYER_CONNECTED action in `HostReducer`: Used to send a confirmation that the player has successfully joined the lobby and update its display message.
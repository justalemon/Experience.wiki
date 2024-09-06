# Server

## /xpadd \<id\> \<amount\>

* Parameters:
  * id (int): The ID of the Player
  * amount (int): The amount of XP to add to a player
* Restricted: Yes

Adds a specific amount of XP to a player.

## /xpremove \<id\> \<amount\>

* Parameters:
  * id (int): The ID of the Player
  * amount (int): The amount of XP to remove to a player
* Restricted: Yes

Removes a specific amount of XP to a player.

## /xpinfo \<id\>

* Parameters:
  * id (int): The ID of the Player
* Restricted: Yes

Gets the XP and Level of a player that is connected to the server.

## /xpinfo \<license\>

* Parameters:
  * license (int): The license of a Player
* Restricted: Yes

Gets the XP and Level of a player by it's license. They don't need to be connected to the server.

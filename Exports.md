# Client

The client has no exports.

# Server

## addXP(int, int)

* Return Type: null
* Parameters:
  * src (int): The Server ID of the Player
  * amount (int): The amount to add

Adds a specific amount of experience to a player. The amount can't be under or equal to zero.

## removeXP(int, int)

* Return Type: null
* Parameters:
  * src (int): The Server ID of the Player
  * amount (int): The amount to remove

Removes a specific amount of experience from a player. The amount can't be under or equal to zero.

## getXP(int)

* Return Type: int
* Parameters:
  * src (int): The Server ID of the Player

Gets the current experience of a player.

## getLevel(int)

* Return Type: int
* Parameters:
  * src (int): The Server ID of the Player

Gets the current level of a player.

## setLevelCalculators(function, function)

* Return Type: null
* Parameters:
  * levelForXP (function): The function that gets the level of a specific experience amount, it takes a single parameter which is the experience amount
  * XPForLevel (function): The function that gets the amount of experience for a specific level, it takes a single parameter which is the target level

Sets the functions or callbacks used to modify the amount of experience per level. They should return valid integers, not floating point numbers.

> [!TIP]
> It is recommended to add edge cases for invalid parameters like null (C#, JS), undefined (JS), nil (Lua) and NaN (C#, JS, Lua).

## getLevelForXP(int)

* Return Type: int
* Parameters:
  * xp (int): The amount of experience to calculate

Calculates the level for a specific amount of experience.

## getXPForLevel(int)

* Return Type: int
* Parameters:
  * level (int): The level to get

Gets the experience required to reach a specific level.

## setMultiplier(int)

* Return Type: null
* Parameters:
  * mult (int): The multiplier to set

Sets the multiplier for every experience given. This can be used to give 2x XP during specific times.

> [!IMPORTANT]  
> This value needs to be set to 1 or higher.

## getMultiplier()

* Return Type: null
* Parameters:
  * This function has no parameters

Gets the current experience multiplier.

## getPlayerMultiplier(int)

* Return Type: int
* Parameters:
  * src (int): The Server ID of the Player

Gets the player-specific experience multiplier.

## setPlayerMultiplier(int, int)

* Return Type: null
* Parameters:
  * src (int): The Server ID of the Player
  * mult (int): The multiplier to set

Sets a multiplier for a specific player.

> [!IMPORTANT]  
> This will only take effect if the multiplier for the other players is set to 1. This is done to prevent players from stacking bonusses.

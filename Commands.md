Command usage is printed to the console/chat whenever invalid arguments are provided.  
**Simply typing** `/ah` will list all commands a user has permission to use.
# Overview
## Arguments:
* \[required\] - These parameters are required by the command and won't work without.
* *(optional)* - As the name implies, these parameters are optional. If left out a default value will be used.
## General Commands
#### `/revive [player]`
**Permission:** `augmentedhardcore.revive`  
**Alias:** `/rev`  
**Arguments:**
* `[player]` - The player you want to give a life to.

Give a life of your own to someone else.
***
#### `/mystats (player)`
**Permission:** `augmentedhardcore.mystats` | `augmentedhardcore.mystats.other`  
**Alias:** `/ms`  
**Arguments:**
* *`(player)`* - The player you want to see the mystats GUI of.

Check your current AugmentedHardcore statistics.
***
#### `/nextlifepart (player)`
**Permission:** `augmentedhardcore.nextlifepart` | `augmentedhardcore.nextlifepart.other`  
**Alias:** `/nlp`  
**Arguments:**
* *`(player)`* - The player you want to see the time till next life part of.

Check when you will receive your next life part.
***
#### `/nextmaxhealth (player)`
**Permission:** `augmentedhardcore.nextmaxhealth` | `augmentedhardcore.nextmaxhealth.other`  
**Alias:** `/nmh`  
**Arguments:**
* *`(player)`* - The player you want to see the time till next max health of.

Check when you will receive your next max health increase.
***
#### `/nextrevive (player)`
**Permission:** `augmentedhardcore.nextrevive` | `augmentedhardcore.nextrevive.other`  
**Alias:** `/nr`  
**Arguments:**
* *`(player)`* - The player you want to see the time till next revive of.

Check how much cooldown is left on the revive command.
***
#### `/lifeparts (player)`
**Permission:** `augmentedhardcore.lifeparts` | `augmentedhardcore.lifeparts.other`  
**Alias:** `/lp`  
**Arguments:**
* *`(player)`* - The player you want to see the amount of life parts of.

Check how many life parts you currently own.
***
#### `/lives (player)`
**Permission:** `augmentedhardcore.lives` | `augmentedhardcore.lives.other`  
**Arguments:**
* *`(player)`* - The player you want to see the amount of lives of.

Check how many lives you currently own.
***
#### `/deathbans (player)`
**Permission:** `augmentedhardcore.deathbans` | `augmentedhardcore.deathbans.other`  
**Alias:** `/db`  
**Arguments:**
* *`(player)`* - The player you want to see the death bans GUI of.

Check your current death bans.
## Admin Commands
#### `/augmentedhardcore help`  
**Permission:** `augmentedhardcore.help`  
**Alias:** `/ah help`  

List of AugmentedHardcore commands.
***
#### `/augmentedhardcore reload`  
**Permission:** `augmentedhardcore.reload`  
**Alias:** `/ah reload`  

Reload the AugmentedHardcore plugin.
***
#### `/augmentedhardcore addlives [player] [amount]`
**Permission:** `augmentedhardcore.addlives` 
**Alias:** `/ah addlives`  
**Arguments:**
* `[player]` - The player you want to add lives to.
* `[amount]` - The amount of lives you want to add to the player.

Add lives to a player.
***
#### `/augmentedhardcore addlifeparts [player] [amount]`
**Permission:** `augmentedhardcore.addlifeparts` 
**Alias:** `/ah addlifeparts`  
**Arguments:**
* `[player]` - The player you want to add life parts to.
* `[amount]` - The amount of life parts you want to add to the player.

Add life parts to a player.
***
#### `/augmentedhardcore setlives [player] [amount]`
**Permission:** `augmentedhardcore.setlives` 
**Alias:** `/ah setlives`  
**Arguments:**
* `[player]` - The player you want to set the lives of.
* `[amount]` - The amount of lives you want the player to have.

Set the lives of a player.
***
#### `/augmentedhardcore setlifeparts [player] [amount]`
**Permission:** `augmentedhardcore.setlifeparts` 
**Alias:** `/ah setlifeparts`  
**Arguments:**
* `[player]` - The player you want to set the life parts of.
* `[amount]` - The amount of life parts you want the player to have.

Set the life parts of a player.
***
#### `/augmentedhardcore addmaxhealth [player] [amount]`
**Permission:** `augmentedhardcore.addmaxhealth` 
**Alias:** `/ah addmaxhealth`  
**Arguments:**
* `[player]` - The player you want to add max health to.
* `[amount]` - The amount of max health you want to add to the player.

Add max health to a player.
***
#### `/augmentedhardcore setmaxhealth [player] [amount]`
**Permission:** `augmentedhardcore.setmaxhealth` 
**Alias:** `/ah setmaxhealth`  
**Arguments:**
* `[player]` - The player you want to set the max health of.
* `[amount]` - The amount of max health you want the player to have.

Set the max health of a player.
***
#### `/augmentedhardcore reset [player]`  
**Permission:** `augmentedhardcore.reset`  
**Alias:** `/ah reset`  
**Arguments:**
* `[player]` - The player you want to reset it's from.

Reset the statistics of a player to their initial state.
***
#### `/undeathban [player]`  
**Permission:** `augmentedhardcore.undeathban`  
**Alias:** `/udb`  
**Arguments:**
* `[player]` - The player you want to unban from a death ban.

Unban a player that was death banned.
***
#### `/serverdeathbans`  
**Permission:** `augmentedhardcore.serverdeathbans`  
**Alias:** `/sdb`  

Check the current ongoing death bans on the server.
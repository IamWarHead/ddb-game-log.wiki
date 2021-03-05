### The Core Settings panel

![Core setup](http://ddbgamelog.datapoint.hu/images/tutorial/core_config_empty_advanced.png)

---

### Advanced Settings

In this section you can create the link between the `D&D Beyond Player IDs` and `Player Characters of Foundry VTT`.

#### What is it good for?

D&D Beyond sends only a player id with the roll data so displaying the name of the character is tricky a bit. Especially if your player has a different name for his/her character in Foundry than on D&D Beyond. The solution to this problem is that you have to create a link between his/her D&D Beyond Player ID and the Player Character used by him/her in Foundry manually.

#### How can I do the links?

> 1. Click on the **+** sign in the upper right corner.
> 2. Check your player's D&D Beyond Player ID on dndbeyond.com:
  > - The most easiest way is to go [your campaigns](https://www.dndbeyond.com/my-campaigns), select the ongoing campaign and open the character sheets of each player on an individual browser tab. You will find their player id in the last part of the character sheet url (eg. `https://www.dndbeyond.com/profile/WarHead/characters/37433508` where `37433508` is the ID you are looking for.
> 3. Copy this number to the input field on the left
> 4. Select the corresponding Foundry Player name on the right.
> 5. Click on Save Changes button

**Good to know:**
- If the player has an assigned character the module will display the name of the character instead of the player.
- If the player character cannot be determined in Foundry the name of the player will be displayed instead of the character.
- If no connection found between the D&D Beyond player id and the Foundry Player Character a generic text will be displayed (`DDB Player#XXXXXXX`) where `XXXXXX` means the D&D Beyond player id. A yellow warning notification will be displayed every time when someone rolls without an active `D&D Beyond Player ID / Foundry PC` link.

![How to do Mapping](http://ddbgamelog.datapoint.hu/images/tutorial/core_config_adding_player_id_links.gif)

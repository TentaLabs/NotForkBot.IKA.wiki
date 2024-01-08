## Standard Use
`!trade <pokemon>` 

Request a Pokemon, and the bot will generate a legal Pokemon and send it to you via in-game trade. The bot only trades legal Pokemon, so you don’t have to worry about getting banned. The trade bot is supported with all games, but current can only run one game at a time. If you’d like to have the bot switched to a specific game, please ping Marina.


If you request a Pokemon that is only available via Pokemon Home, the Pokemon will not be able to get sent to **your** Pokemon Home. Home adds a tracker to any Pokemon deposited in Home to prevent cloning. You can get around this via Pokemon Sword and Shield, as they do not work integrate Home trackers.


### Command Example

If you want something more specific, you can post a `!trade` command with a [Pokemon Showdown set](https://play.pokemonshowdown.com/teambuilder). 


    !trade DavyJones (Vaporeon) (M) @ Leftovers
    Ability: Water Absorb
    Shiny: Yes
    Level: 69
    Ball: Dive Ball
    Tera Type: Ghost
    EVs: 252 HP / 252 Def / 4 SpD
    Bold Nature
    - Surf
    - Calm Mind
    - Wish
    - Shadow Ball



***



## Ditto Bot (⚠️ Currently Broken)
Need a Ditto so you can breed your Pokemon legitimately? This bot's got you covered!

`!dittotrade/!ditto/!dt <stat modifiers> <language> <nature>`
Will initiate a trade for a Ditto with the requested parameters.

### Stat Modifiers
`6IV`, `ATK`, `SPE`, `SPA` adjust the IVs. 6IV is fairly straightforward, as it just gives you a perfect Pokemon. Including `ATK`, `SPE`, or `SPA` will set those respective IVs to 0, while leaving all other stats at 31. This is useful for Special Sweeper and Trick Room builds.

Example below will result in a Japanese, 0 Attack, 0 Speed, Modest Ditto.

`!ditto ATKSPE Japanese Modest`

### Common Ditto Sets

Most Dittos you need can be found using the chart below. Copy and paste the Fully Qualified Command in the trade bot channel, and you’re all set!

| Set Name                     | Increases | Decreases | Fully Qualified Command     |
| ------------------------------- | ------------ | ------------ | ------------------------------ |
| Adamant (+Attack, -Sp. Atk) 6IV | Attack       | Sp. Atk      | `!ditto 6IV Japanese Adamant`  |
| Bold 6IV                        | Defense      | Attack       | `!ditto 6IV Japanese Bold`     |
| Bold 5IV (0 Attack)             | Defense      | Attack       | `!ditto ATK Japanese Bold`     |
| Brave 6IV                       | Attack       | Speed        | `!ditto 6IV Japanese Brave`    |
| Brave 5IV (0 Speed)             | Attack       | Speed        | `!ditto SPE Japanese Brave`    |
| Calm 6IV                        | Sp. Def      | Attack       | `!ditto 6IV Japanese Calm`     |
| Calm 5IV (0 Attack)             | Sp. Def      | Attack       | `!ditto ATK Japanese Calm`     |
| Careful 6IV                     | Sp. Def      | Sp. Atk      | `!ditto 6IV Japanese Careful`  |
| Docile 6IV                      | Defense      | Defense      | `!ditto 6IV Japanese Docile`   |
| Gentle 6IV                      | Sp. Def      | Defense      | `!ditto 6IV Japanese Gentle`   |
| Hasty 6IV                       | Speed        | Defense      | `!ditto 6IV Japanese Hasty`    |
| Impish 6IV                      | Defense      | Sp. Atk      | `!ditto 6IV Japanese Impish`   |
| Jolly 6IV                       | Speed        | Sp. Atk      | `!ditto 6IV Japanese Jolly`    |
| Lax 6IV                         | Defense      | Sp. Def      | `!ditto 6IV Japanese Lax`      |
| Lonely 6IV                      | Attack       | Defense      | `!ditto 6IV Japanese Lonely`   |
| Mild 6IV                        | Sp. Atk      | Defense      | `!ditto 6IV Japanese Mild`     |
| Mild 5IV (0 Attack)             | Sp. Atk      | Defense      | `!ditto ATK Japanese Mild`     |
| Modest 6IV                      | Sp. Atk      | Attack       | `!ditto 6IV Japanese Modest`   |
| Modest 5IV (0 Attack)           | Sp. Atk      | Attack       | `!ditto ATK Japanese Modest`   |
| Naive 6IV                       | Speed        | Sp. Def      | `!ditto 6IV Japanese Naive`    |
| Naughty 6IV                     | Attack       | Sp. Def      | `!ditto 6IV Japanese Naughty`  |
| Quiet 6IV                       | Sp. Atk      | Speed        | `!ditto 6IV Japanese Quiet`    |
| Quiet 4IV (0 Attack, 0 Speed)   | Sp. Atk      | Speed        | `!ditto ATKSPE Japanese Quiet` |
| Quirky 6IV                      | -            | -            | `!ditto 6IV Japanese Quirky`   |
| Rash 6IV                        | Sp. Atk      | Sp. Def      | `!ditto 6IV Japanese Rash`     |
| Relaxed 6IV                     | Defense      | Speed        | `!ditto 6IV Japanese Relaxed`  |
| Relaxed 5IV (0 Speed)           | Defense      | Speed        | `!ditto SPE Japanese Relaxed`  |
| Sassy 6IV                       | Sp. Def      | Speed        | `!ditto 6IV Japanese Sassy`    |
| Sassy 5IV (0 Speed)             | Sp. Def      | Speed        | `!ditto SPE Japanese Sassy`    |
| Timid 6IV                       | Speed        | Attack       | `!ditto 6IV Japanese Timid`    |
| Timid 5IV (0 Attack)            | Speed        | Attack       | `!ditto ATK Japanese Timid`    |



***


## Item Bot (⚠️ Currently Broken)
The bot can also be used to trade for items. This works with any item that can normally be held/traded by a Pokemon.

**Example:** `!itemtrade Rare Candy`

The bot will send over a helpful delivery Pokemon holding the requested item via a standard trade. 

***



## Fix OT (⚠️ Currently Broken)
`!fixot/!fix/!f`
Will add a user to the FixOT queue. The bot will attempt to fix a legal Pokémon's OT name and nickname if an advert (such as a bit.ly link) was detected. 

If an illegal Pokémon was detected, it will instead attempt to regenerate a legalized one. Some attributes may change in this case. To successfully trade, offer a Pokémon and confirm the trade, just like with LinkTrade.


***


## Back Up Your Pokemon
If you want to use the bot to make a backup of your Pokemon (in case you lose your save data or console) it's SUPER easy to do so! 

1. Initiate a trade with the bot (!trade Pikachu if you just need something easy)
1. Trade the bot a Pokemon you wish to back up, and the bot will send you a .PK9 of your Pokemon.
1. Save this file in a safe location, like Dropbox or Google Drive
1. Send the Pokemon back to yourself using !trade and attach the .PK9 you were sent, to send the Pokemon back to your game.

You can also do this to check a Pokemon's legality. If the bot gives you an error when trading back a Pokemon, that Pokemon is hacked. PKHeX can usually figure out what's wrong with it. 
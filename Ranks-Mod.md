# Creating a new rank:
After launching the server with the mod enabled for the first time it will generate folders in your {galaxy folder}/moddata.
To add a new rank create a new lua file(text file with the .lua suffix) inside the moddata/ranks/ranks folder.
You can also overwrite the default rank by naming your file `default.lua`
### The file should look a bit like this:  
```
return {
    name = "Your Rank Name Here",  
    power = 5, -- EXAMPLE NUMBERS: 0 being owner, 1 being super admin, 2 being admin, 3 being moderator, 4 being trial moderator, 5 donator -- Used when comparing power over other users
}
```

### Optional contents for inside the return are:  
```
    mail = welcome -- a reference to a previously defined mail  
    daily = {mail = welcome, seconds = 60*60*24} -- kind of the same thing as mail but happens every x seconds  
    commands = {"back"}, -- commands this rank can use, a table of strings  
    privileges = {"sectoroverview","resource_display","sectormanager","gate_founder"}, -- permissions this rank has for use in other mods, a table of strings  
    Any number of other values from addon mods -- ex: sectorManager_maxSectors = 7  
```

### Defining a mail:
Its important to remember this file is a regular lua file which means we have full access to the games api, we're going to construct a mail object and fill it with the contents we want, this should appear prior to the final return statement.
The api for the mail object is located here: `Steam/steamapps/common/Avorion/Documentation/Mail.html`
```
local SectorTurretGenerator = include ("sectorturretgenerator")
local stg = SectorTurretGenerator()
local welcome = Mail()
welcome.header = "Welcome to our server." -- This is the title of the message, this is probably the only required field
welcome.text = "Something to start you off." -- The body of the message, the next collection time is suffixed at the bottom of daily messages
-- welcome.sender will be overwrote by ranks mod
welcome.money = 500000
welcome:setResources(50000,25000,15000,7500,3000,0,0) -- Iron to Avorion values
-- for help with the sector turret generator you are going to have to look at the game files.
welcome:addTurret(stg:generate(0, 0, 0, Rarity(RarityType.Rare), WeaponType.RawMiningLaser, Material(MaterialType.Trinium)))
welcome:addTurret(stg:generate(0, 0, 0, Rarity(RarityType.Rare), WeaponType.RawSalvagingLaser, Material(MaterialType.Naonite)))
```
### Generating turrets with fixed stats:
You're going to want to use `TurretGenerator` instead of `SectorTurretGenerator` because TurretGenerator has a `generateSeeded` function which guarantees the same turret every time.
An important thing to note about this is that TurretGenerator does not need to be called before it can be used.
An example of what this would look like:
```
local tg = include("turretgenerator")
-- tg.generateSeeded(seed, weaponType, dps, tech, rarity, material)
local turret = tg.generateSeeded(Seed(123), WeaponType.RawMiningLaser, 12, 5, RarityType.Common, Material(MaterialType.Iron))
welcome:addTurret(turret)
```
If you wanted to fix some of the stats on your turret you can add this before the addTurret:
```
local weapons = {turret:getWeapons()}
turret:clearWeapons()
for index, weapon in pairs(weapons) do
  weapon.stoneRawEfficiency = 0.75
  turret:addWeapon(weapon)
end
```
### Using [Ship In A Bottle](https://steamcommunity.com/sharedfiles/filedetails/?id=2547487699):
UsableInventoryItem("shipinabottle.lua", Rarity(RarityType.Whateveryouwant), "Full path to xml", "Ship title when spawned")
```
welcome:addItem(UsableInventoryItem("shipinabottle.lua", Rarity(RarityType.Exceptional), "C:/Users/Bubbet/AppData/Roaming/Avorion/ships/Huge Boy0.xml", "Big Boy"))
```

# Introduction to the builtin commands:
Commands in ranks mod are prefixed with `!`
The mod uses a text parser to find when someone has said that, as its impossible to detect slash prefixed commands.
This is what allows us to bypass the admin.xml aswell.
Without avorion announcer, you can only invoke lua defined commands, so built in ones like kick do not work. When avorion announcer is installed if the user has permission to use the command it will rcon the command to the server. Currently this has no argument checking, meaning a moderator with the ban command could ban admins. Regular commands should properly check that.
```
!help - Pretty self explanatory. An in-game copy of this page.
!adduser - Adds a user to a rank. Usage: !adduser rank in_game_name/steamid64
!givedailymail - Force deliver daily mail of group to player. Usage: !givedailymail rank in_game_name
!givemail - Force deliver mail of group to player. Usage: !givemail rank in_game_name
!listranks - Lists the ranks of a user or all the ranks if no args. Usage: !listranks in_game_name/steamid64
!listusers - Lists the users of a rank, for usage with the bot. Usage: !listusers rank_name
!reloadrank - Force the reload of a rank. Useful for updating changes to rank files during runtime. Usage: !reloadrank rank
!removeuser - Remove user from rank. Usage: !removeuser rank in_game_name/steamid64
!resetmail - Force the redeliver of mail to group over time. Usage: !resetmail rank -- Basically clears the mail cache on who has got their mail 
already, doesn't work with the default rank because default rank does not track users.
```
# Discord Bot:
Its a hand wrote, currently private source discord bot wrote in python that interfaces with a database populated via [heroku](https://avorionoauth2bot.herokuapp.com/) for connecting steamids to discord ids.
I would have avoided using heroku all-together if discord bots were allowed to access connections. But that is not a endpoint for bots so i had to do this workaround, manually collecting connections via oauth2.
I host the bot on my own machine, you plug in your rcon address and password to the bot and it automatically syncs the ranks in discord to in-game.
Works quite well with other bots that give discord ranks based on donations, like the [Patreon Bot](https://support.patreon.com/hc/en-us/articles/213552323-Add-Discord-roles-to-my-tiers) or [Upgrade.Chat](https://upgrade.chat/) or [Donate Bot](https://donatebot.io/)
If you're interested in having it in your server you've got to contact me via discord(Bubbet#2639) or via [steam](https://steamcommunity.com/id/Bubbet/).

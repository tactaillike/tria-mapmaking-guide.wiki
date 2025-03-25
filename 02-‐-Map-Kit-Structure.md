![](https://github.com/tactaillike/tria-mapmaking-guide/blob/main/images/02_1.png)

Here’s the map kit model as it’s shown inside the Explorer window. When TRIA.OS loads your map (which for now is just a map kit), it is loading this model into the game.

At the base level, the map kit structure is fairly simple, with most of the folders being self-explanatory except for the `Special` folder. The kit also contains a few different scripts by default which will run inside TRIA.os once the map is loaded, the most important one being `MapScript`.

# Detail

The Detail folder is for, well, map detail. Basically any non-essential things like small props and stuff that have nothing to do with gameplay can go under here. Everything inside the Detail folder will not be loaded for players in Medium detail mode or lower. Low detail mode (LDM) additionally disables materials. A player's detail mode setting can be read as shown:
``` luau
local SettingsFeature = MapLib:GetFeature("Settings")

local detailMode = SettingsFeature:GetSetting("Level of Detail")
```
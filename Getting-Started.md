#Install

##Mod setup (Client)
Extract into the ArmA 2 OA Directory, by default this is located in:

```32-Bit - C:/Program Files/Steam/Steamapps/Common/ArmA 2 operation arrowhead/```

```64-Bit - C:/Program Files (x86)/Steam/Steamapps/Common/ArmA 2 operation arrowhead/```

After extraction it should look like this: Steam/Steamapps/Common/ArmA 2 operation arrowhead/@hull

You'll also need to add a Launch Parameter to Steam, in order to do so right-click on ArmA 2 OA and click Properties and then Set Launch Options. In the window that opens enter the following:```-mod=@hull```

***
_Mandatory adddon installing tutorial_

Copy the sample Hull mission's `description.ext` and `hull\` folder into your mission's root folder.

##Changing Briefing

Default Hull briefing templates can be found in the `hull\briefing` folder, where you can edit the briefings of your choice.

##Gear Teamplates

Gear templates are collections of gear classes, that are used to assign gear to units, vehicles and ammoboxes.
Hull has a number of default gear templates available, that you can find at [gear folder](https://github.com/kami-/hull/tree/master/hull/gear).

##Faction mapping

Faction mapping lets you assign a default gear template to a faction. This lets you omit the gear template argument from the unit's initialization, which will use the gear template defined by the faction mapping.
The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

##Easier Mission Creation

If you are tired of deleting all the unnecessary factions from the sample mission, try using our [Mission Parser](http://ark-group.org:5000/mission-parser). It will generate a Hull ready `mission.sqm` file with the selected factions only.
#Install

_Mandatory adddon istalling tutorial_

Copy the sample Hull mission's `description.ext` and `hull\` folder into your mission's root folder.

##Changing Briefing

Default Hull briefing templates can be found in the `hull\briefing` folder, where you can edit the briefings of your choice.

##Gear Teamplates

Gear templates are collections of gear classes, that are used to assign gear to units, vehicles and ammoboxes.
Hull has a number of default gear templates available, that you can find at [gear folder](https://github.com/kami-/hull/tree/master/hull/gear).

##Faction mapping

Faction mapping lets you assign a default gear template to a faction. This lets you to ommit the gear template argument from the unit's initialization, which will use the gear template definded by the faction mapping.
The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

##Creating mission easier

If you are tired of deleting all the unnecessary factions from the sample mission, try using our [Mission Parser](http://ark-group.org:5000/mission-parser). It will generate you a Hull ready `mission.sqm` file with only the selected factions.
#Install

* Copy the `hull\` folder to the mission's root directory.
* Insert `#include "hull\hull.h"` line into the `description.ext` file.

##Adding gear template

Lets say you want to add the `AK67D` template.

* Create a file named `AK67D.h` (case-sensitive) in the `hull\gear\` folder
* Add these lines
```c++
class AK74 {
    class Rifleman {
    };
};
```
* `Rifleman` is the base class, that should be used as the base class of all other classes. Hull also defaults to this class if a given class is not found. Fill it with the necessary gear you think you will need. Look at the other templates for examples.
* Add more classes if you wish
* Now to be able to use the template you must add `#include "gear\AK67D.h"` in `hull\hull.h` like this
```c++
#include "hull_xeh.h"

class Hull {
    #include "mission_params.h"

    class Gear {
        #include "gear\factions.h"

        #include "gear\AK103.h"
        ...
        #include "gear\XM8.h"
        #include "gear\AK67D.h" 
    };
};
```
You can now use the gear template.

##Faction mapping

The file `hull\gear\factions.h` configures the default gear templates for the different factions. The lines follow the `{"<faction name>", "<gear template>"}` format.

Lets say you want to change the default gear template of the Russian faction to `AK67D`. The name of the faction is `RU`.

* Find the line that has the entry with `RU` and cahnge the second entry from `AK74` to `AK67D`. It should like this:
```c++
factions[] = {
    {"BIS_BAF", "L85"},
    ...
    {"PMC_BAF", "XM8"},
    {"RU", "AK67D"},
    {"USMC", "M4SOC"}
};
```

Now if you want to add a new faction `HU` with gear template `AK67D`. 

* Add a comma at the end of the last entry's line
* Append a new line after the last entry's in this format `{"<faction name>", "<gear template>"}`. It should look like this:
```c++
factions[] = {
    {"BIS_BAF", "L85"},
    ...
    {"PMC_BAF", "XM8"},
    {"RU", "AK74"},
    {"USMC", "M4SOC"},
    {"HU", "AK67D"}
};
```

## Assign gear and group/medic marker to units

This is done by the `hull_unit_fnc_init` function. Use this in the units init field in the editor.

`[_unit, _gearConfig, _markerConfig] call hull_unit_fnc_init` where
* `_unit` - The unit to to be initialized
* `_gearConfig` - An array to configure the gear assigned with the format `[_class, _template]` where
    * `_class` - The gear class from the template
    * `_template` *optional* - The gear template to be used, if ommited the faction's default template will be used
* `_markerConfig` *optional* - An array to configure the group/medic marker created with the format `[_text, _color]` where
    * `_text` - The text of the marker
    * `_color` - The color of the marker

There can only be one group marker per group and that is assigned to the fireteam leader. Medic markers are identified by the gear class `Medic` and can be created per unit.

##Create custom marker

Custom markers can be created for any object that has a position.

####Create
Creates a marker with given configuration, that will "follow" the object with given delay.

`_markerId = [_object, _delay, _shape, _type, _color, _size, _text] call hull_marker_fnc_addCustomMarker` where
* `_object` - The object that the marker will follow (unit, vehicle, trigger).
* `_delay` *optional* - The delay in secionds between marker updates.
* `_shape` *optional* - The _shape of the marker. See [setMarkerShape](https://community.bistudio.com/wiki/setMarkerShape).
* `_type` *optional* - The type of marker. See [marker types](https://community.bistudio.com/wiki/cfgMarkers).
* `_color` *optional* - The color of the marker. See [setMarkerColor](https://community.bistudio.com/wiki/setMarkerColor).
* `_size` *optional* - The size of the marker. See [setMarkerSize](https://community.bistudio.com/wiki/setMarkerSize).
* `_text` *optional* - The text of the marker.
* `markerId` **return** - The id of the marker. This can be used to de/activate, delete the marker.

Note that, optional here means, that you can only ommit the arguments after last argument you specified. For example if you cannot call the function like this `[_unit, 2, "ColorGreen"] call hull_marker_fnc_addCustomMarker`. You have to specify every argument before the color.

####Deactivate
Deactivates the marker, meaning that the position of the marker won't be updated.

`[_markerId ] call hull_marker_fnc_deactivateCustomMarker` where
* `_markerId ` - The id returned when the marker was created.

####Activate
Activates the marker, meaning that the position of the marker will be updated again.

`[_markerId ] call hull_marker_fnc_activateCustomMarker` where
* `_markerId ` - The id returned when the marker was created.

####Delete
Deletes the marker. It cannot be activated after it has been deleted.

`[_markerId ] call hull_marker_fnc_deleteCustomMarker` where
* `_markerId ` - The id returned when the marker was created.
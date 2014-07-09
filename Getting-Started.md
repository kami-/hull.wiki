#Install

* Copy the `hull\` folder to the mission's root directory.
* Insert `#include hull\hull.h` line into the `description.ext` file.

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



### Modifying a default gear template

For mission-specific purposes you may want to change the default gear for the sake of mission context (no radios/less ammo/different weapons etc). To do this you'll need to manually include a local copy of your custom gear file in your mission. The default load outs are available here: [Default Gear](https://github.com/kami-/hull/tree/master/hull/gear). Chose the load out file you wish to modify from here and place it in your `hull\` folder.

Open the file in your preferred text editor. All the gear is inherited on a class based system. This works as follows:
```c++
 class Leader : Rifleman {
```
Leader inherits the gear from Rifleman class. This means if you don't define anything in the Leader class then it will have the exact same gear as the Rifleman. This applies to each aspect of the gear, take the example below:

```c++
class Rifleman {
weapons[] = {"ACE_M4A1_F"};
magazines[] = {
{"30Rnd_556x45_Stanag", 9},
{"HandGrenade_West", 2},
{"SmokeShell", 1}
};
ruck = "ACE_CharliePack";

class Leader : Rifleman {
weapons[] = {"ACE_M4A1_GL"};
magazines[] = {
{"30Rnd_556x45_Stanag", 6},
{"ACE_30Rnd_556x45_T_Stanag", 3},
{"HandGrenade_West", 1},
{"SmokeShell", 2},
{"1Rnd_HE_M203", 4},
{"1Rnd_Smoke_M203", 2},
{"1Rnd_SmokeRed_M203", 1},
{"1Rnd_SmokeGreen_M203", 1}
};
```

Because ```ruck = "ACE_CharliePack";``` is defined in the base class, we don't need to call it again for the leader, it will inherit. This works well for not having to assign the same base gear to every unit or only customisng a few specific classes. It's worth noting that it doesn't do partial inheritance for example if you have ```items[] = {"ACRE_PRC343"};``` in the Rifleman base class and you add ```items[] = {"Binocular"};``` to the Leader class, it will only have the specified gear, not both items.

### Overwrite gear template of default faction with custom gear template

Lets say you want to overwrite the default gear template of faction `USMC` from `M4SOC` to a custom template you've created called `delta_force`. The template should be in the `hull\` folder and the file should be called `delta_force.h`. The class should be named `delta_force` and should have the base gear classes `Rifleman` and `Vehicle` defined, it should look like this:

```c++
class delta_force {
    ...
    class Rifleman {
        ....
    };
    ...
    class Vehicle {
        ....
    };
};
```

* Open file `hull\hull.h`
* Include the gear template file with `#include "delta_force.h"` in the `Hull >> Gear` class.
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"USMC", "delta_force"}`. It should look like this:

```c++
class Hull {
    ...
    class Gear {
        #include "delta_force.h"
        factions[] = {
            {"USMC", "delta_force"}
        };
    };
    ...
};
```

### Making changes while editing

Please make note that if you edit ```hull\hull.h``` while in the editor map overview, you need to reload the editor by going back to the main menu and selecting Editor again for the changes to take effect. Arma initializes some hull files before you actively preview the mission.
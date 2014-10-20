Faction mapping lets you assign a default gear template to a faction. This lets you to ommit the gear template argument from the unit's initialization, and instead will use the gear template definded by the faction mapping.
The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

To add or change a faction mapping you have to edit the field `faction[]` of the `Hull >> Gear` class hierarchy in file `hull\hull.h` of your mission.

### Add new faction

Lets say you want to add a new faction named `HU` with default gear template `AK63D`.

* Open file `hull\hull.h`
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"HU", "AK63D"}`. It should look like this:

```c++
class Hull {
    ...
    class Gear {
        ...
        factions[] = {
            {"HU", "AK63D"}
        };
    };
    ...
};
```

### Overwrite gear template of default faction

The default faction mapping can be found at [factions.h](https://github.com/kami-/hull/blob/master/hull/gear/factions.h).

Lets say you want to overwrite the default gear template of faction `USMC` from `M4SOC` to `M4`.

* Open file `hull\hull.h`
* Find field `factions[]` in the `Hull >> Gear` class hierarchy.
* Append a new line in this format `{"<faction name>", "<gear template>"}`, in our case `{"USMC", "M4"}`. It should look like this:

```c++
class Hull {
    ...
    class Gear {
        ...
        factions[] = {
            {"USMC", "M4"}
        };
    };
    ...
};
```

### Making changes while editing

Please make note that if you edit ```hull\hull.h``` while in the editor map overview, you need to reload the editor by going back to the main menu and selecting Editor again for the changes to take effect. Arma initializes some hull files before you actively preview the mission.
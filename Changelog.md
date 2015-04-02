###[v0.7.1](https://github.com/kami-/hull/releases/tag/v0.7.1)
* *[Enhancement]* - No confirmation and countdown for safety timer in SP.
* *[Fix]* - Playable units are ignored by GC, which should fix ACRE spectator issues.

---

###[v0.7.0](https://github.com/kami-/hull/releases/tag/v0.7.0)
* *[Enhancement]* - Confirmation for weapon safety disabling
* *[Feature]* - Run code on Hull [events](https://github.com/kami-/hull/wiki/Events)
* *[Enhancement]* - GC was reimplemented, no longer imitates useless Arma 3 implementation

---

###[v0.6.2](https://github.com/kami-/hull/releases/tag/v0.6.2)
* *[Feature]* - Added Arma 3 like corpse and wreck removal. See [decription.ext](https://community.bistudio.com/wiki/Description.ext#corpseManagerMode) values 
* *[Fix [#15](https://github.com/kami-/hull/issues/15)]* - Fixed duplicate radio assignment
* *[Fix]* - Fixed error on emtpy string for ruck in gear templates

---

###[v0.6.1](https://github.com/kami-/hull/releases/tag/v0.6.1)
* *[Fix]* - Fixed function name causing server not initializing properly
* *[Fix]* - Typo fix in gear log message

---

###[v0.6.0](https://github.com/kami-/hull/releases/tag/v0.6.0)
* *[Feature]* - Vehicle init can now use factions too
* *[Enhancement]* - Informs player to restart TS when player is JIP
* *[Enhancement]* - Added all factions to sample mission from Hull Factions
* *[Fix #10]* - Added GPMG for BAF MMG
* *[Fix #11]* - Using class with full inventory slots
* *[Fix #12]* - Can disable weapon safety in local MP and SP
* *[Fix #14]* - XO markers are properly removed with module
* *[Fix]* - Readded missing 343s for AARs
* *[Fix]* - Possible fix for medical gear in JIP slots

---

###[v0.5.1](https://github.com/kami-/hull/releases/tag/v0.5.1)
* *[Enhancement]* - Individual gear fields are now read from mission config, instead of class only
* *[Fix]* - JIP and spectator ACRE issue possible fix
* *[Fix]* - Fixed weather sync

---

###[v0.5.0](https://github.com/kami-/hull/releases/tag/v0.5.0)
* *[Enhancement]* - Addonized
* *[Enhancement]* - Safety Timer now counts upwards and can only be disabled by host
* *[Enhancement]* - 4 man command group
* *[Enhancement]* - HC slot added
* *[Enhancement]* - ORBAT now contains Hull version
* *[Feature]* - Editor modules to disable fire team and group markers
* *[Feature]* - Vehicle and ammobox gear teamplates and assignment

---

###[v0.4.0](https://github.com/kami-/hull/releases/tag/v0.4.0)
* *[Enhancement]* - Default weather is now random
* *[Enhancement]* - JIP detection with date, weather and safety timer sync
* *[Enhancement]* - ORBAT now contains all units with their classes
* *[Fix]* - Fixed isse [#3](https://github.com/kami-/hull/issues/2) causing stuttering
* *[Fix]* - Non-Hull units won't spam RPT with errors

---

###[v0.3.1](https://github.com/kami-/hull/releases/tag/v0.3.1)
* *[Fix]* - Fixed duplicated notes

---

###[v0.3.0](https://github.com/kami-/hull/releases/tag/v0.3.0)
* *[Enhancement]* - Reorganized header files
* *[Enhancement]* - Event system
* *[Feature]* - Custom markers
* *[Enhancement]* - Now time is synchronized from the server

---

###[v0.2.4](https://github.com/kami-/hull/releases/tag/v0.2.4)
* *[Fix]* - Wierd ACRE issue with INDEPENDENT side, where long range radios where broadcasting on short range radios.

---

###[v0.2.3](https://github.com/kami-/hull/releases/tag/v0.2.3)
* *[Fix]* - Gear errors
* *[Enhancement]* - Various gear and sqm changes

---

###[v0.2.2](https://github.com/kami-/hull/releases/tag/v0.2.2)
* *[Fix]* - Radios weren't assigned correctly

---

###[v0.2.1](https://github.com/kami-/hull/releases/tag/v0.2.1)
* *[Fix]* - Host safety timer stopping
* *[Fix]* - ACE Ruck locality
* *[Feature]* - Added ACE Cookoff and AI grass viewblock modules

---

###[v0.2.0](https://github.com/kami-/hull/releases/tag/v0.2.0)
* *[Feature]* - Mission param for date/moon cycle
* *[Feature]* - Mission param for time of day
* *[Feature]* - Mission param for weather
* *[Feature]* - Mission param for safety timer
* *[Feature]* - Spectator mode after death
* *[Fix]* - ACE IFAK locality

---

###[v0.1.0](https://github.com/kami-/hull/releases/tag/v0.1.0)
* *[Feature]* - Briefing
* *[Feature]* - Gear
* *[Feature]* - Group markers
* *[Feature]* - Fireteam markers
* *[Feature]* - ACRE initializaton
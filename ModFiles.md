This is a reference guide to the various mod data files available in FrEee. Feel free to fill in any missing details with information about [SE4](SpaceEmpiresIV) data files; we will make the necessary adjustments to account for any FrEee-specific enhancements.

* [AbilityRules.txt](DataFiles/AbilityRules.txt) - Specifies grouping and stacking rules for [abilities](Abilities). Not present in SE4; ability rules were hard coded.
* [CompEnhancement.txt](DataFiles/CompEnhancement.txt) - Defines [mounts](Mounts) which can modify [components](Components).
* [Components.txt](DataFiles/Components.txt) - Defines [components](Components) which can be installed on [vehicles](Vehicles).
* [Cultures.txt](DataFiles/Cultures.txt) - Defines [cultures](Cultures) that empires can choose in game setup.
* [DamageTypes.txt](DataFiles/DamageTypes.txt) - Defines [damage types](DamageTypes) which can be used by weapons (as defined in [Components.txt](DataFiles/Components.txt)). Not present in SE4; damage type were hardcoded.
* [DefaultColonyTypes.txt](DataFiles/DefaultColonyTypes.txt) - Specifies the roles that empires can assign to their colonies. (Not yet implemented)
* [DefaultDesignTypes.txt](DataFiles/DefaultColonyTypes.txt) - Specifies the roles that empires can assign to their [vehicle designs](VehicleDesign).
* [DefaultStrategies.txt](DataFiles/DefaultStrategies.txt) - Used in SE4 to define combat strategies. This file will probably be ignored by FrEee in favor of [scriptable](Scripting) combat strategies.
* Demeanors.txt - Used in SE4 to specify the "demeanors" that empires could choose from in game setup, as a form of flavor text. Not used by FrEee.
* [EmperorNames.txt](DataFiles/EmperorNames.txt) - Specifies a list of leader names for empires to choose from, for [minor empires](MinorEmpires) or if the player doesn't want to come up with one himself. (Not yet implemented)
* [EmperorTitles.txt](DataFiles/EmperorTitles.txt) - Specifies a list of leader titles (e.g. "King") for empires to choose from, for [minor empires](MinorEmpires) or if the player doesn't want to come up with one himself. (Not yet implemented)
* [EmpireNames.txt](DataFiles/EmpireNames.txt) - Specifies a list of empire names for empires to choose from, for [minor empires](MinorEmpires) or if the player doesn't want to come up with one himself. (Not yet implemented)
* [EmpireTypes.txt](EmpireTypes.txt) Specifies a list of empire types (e.g. "Hegemony") for empires to choose from, for [minor empires](MinorEmpires) - or if the player doesn't want to come up with one himself. (Not yet implemented)
* [Events.txt](DataFiles/Events.txt) - Used in SE4 to define random events that can occur in the game. FrEee will eventually use this file as input for the event [scripts](Scripting) for SE4 mod compatibility.
* [Facility.txt](DataFiles/Facility.txt) - Defines [facilities](Facilities) which can be built on colonies.
* [Formations.txt](DataFiles/Formations.txt) - Defines [battle](Combat) formations for [fleets](Fleets). (Not yet implemented)
* [Happiness.txt](DataFiles/Happiness.txt) - Defines [happiness](Happiness) models for empires to choose at game setup.
* [IntelProjects](DataFiles/IntelProjects.txt) - Used in SE4 to define [intelligence](Intelligence) projects that empires can perform. FrEee will eventually use this file as input for the event [scripts](Scripting) for SE4 mod compatibility.
* [PlanetSize.txt](DataFiles/PlanetSize.txt) - Defines [planet](Planets) sizes and their storage capacities.
* [QuadrantTypes.txt](DataFiles/QuadrantTypes.txt) - Defines templates for galaxies, such as a clustered galaxy or a galaxy with randomly placed star systems. References [SystemTypes.txt](SystemTypes.txt) to specify which types of star systems can be found in a galaxy in what proportions.
* [RacialTraits.txt](DataFiles/RacialTraits.txt) - Defines special [traits](Traits) that empires can choose at game setup.
* RepairPriorities.txt - Used in SE4 to specify the default priority for [component](Components) [repair](Repair) by component category. Not used by FrEee; we will implement more fine grained control over repair priorities
* [SectType.txt](DataFiles/SectType.txt) - Defines [stellar objects](StellarObjects) such as [planets](Planets) and [stars](Stars) that can be found in the game.
* [Settings.txt](DataFiles/Settings.txt) - Specifies general game settings.
* [StellarAbilityTypes.txt](DataFiles/StellarAbilityTypes.txt) - Specifies which types of [stellar objects](StellarObjects) can get which [abilities](Abilities).
* [SystemNames.txt](DataFiles/SystemNames.txt) - Specifies a list of names used for star systems.
* [SystemTypes.txt](DataFiles/SystemTypes.txt) - Defines the various types of star systems found in the game, such as binary stars and black holes. References [StellarAbilityTypes.txt](StellarAbilityTypes.txt) to specify which types of [stellar objects](StellarObjects) are found in each system type.
* [TechArea.txt](DataFiles/TechArea.txt) - Defines [technologies](Research) which can be researched.
* [VehicleSize.txt](DataFiles/VehicleSize.txt) - Defines [vehicle](Vehicles) [hulls](Hulls) which can be used in [designs](VehicleDesign).
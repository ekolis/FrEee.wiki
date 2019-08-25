This is the order of processing for turns in FrEee. It is included as a reference for [scripters](Scripting).

* Clear list of previous [battles](Combat)
* Clear script engine variables
* [AI](AI) turns
* Load human player commands
* Advance turn number
* [Population](Population) reproduction and replenishment from colony [cargo](cargo)
* [Resource](Resources) generation
* [Empire](Empires) maintenance
	* [Ship](Ships) [maintenance](Maintenance)
	* Perform actions required by [treaties](Diplomacy)
	* Set stored resources to zero if they fall below zero
	* Execute empire [commands](Commands)
	* [Research](Research)
* Validate [fleets](Fleets)
* Replenish [shields](Shields)
* [Movement](Movement) and [combat](Combat)
* [Construction](Construction)
* Replenish population from cargo again (in case [colony](Colonization) population took damage)
* Replenish shields again (so players can see full shield amount in the GUI)
* Fully [repair](Repair) all [facilities](Facilities) that have not been destroyed
* Resource [spoilage](Spoilage)
* Clear empire commands
* Clear completed orders
* Clear obsolete [sensor ghosts](FogOfWar)
* Check for empire [victory](Victory)/[defeat](Defeat)
* Run end of turn [scripts](Scripting) (including [event](Events) scripts)

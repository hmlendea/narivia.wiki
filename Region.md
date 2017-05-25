A region is the smallest division visible on the map.

They can contain multiple [[holdings|Holding]], such as [[fortresses|Holding#fortress]], [[temples|Holding#temple]],
 and [[cities|Holding#city]]. 

[[Religion]] and [[culture|Culture]] spread happens on the region level.

# Data Structure

* **Id** _(String)_
  * Unique identifier of the region
  * It can contain a minimum of 3 characters, and a maximum of 40
* **Name** _(String)_
  * The name of the region
  * It can contain a minimum of 3 characters, and a maximum of 20
* **Description** _(String)_
  * The description of the region
  * It can contain a minimum of 3 characters, and a maximum of 300
* **Colour** _(Colour)_
  * Representative RGB colour of the region
  * It is used as an identifier when loading the region map
* **Type** _(Enumeration)_
  * The [[type|Region#types]] of the region
* **State** _(Enumeration)_
  * The [[state|Region#states]] of the region
* **ResourceId** _(String)_
  * Unique identifier of the [[resource|Resource]] present in the region
  * It can contain a minimum of 3 characters, and a maximum of 40
* **FactionId** _(String)_
  * Unique identifier of the [[faction|Faction]] that controls the region
  * It can contain a minimum of 3 characters, and a maximum of 40
* **OriginalFactionId** _(String)_
  * Unique identifier of the [[faction|Faction]] of which this region is part of the core territory
  * It can contain a minimum of 3 characters, and a maximum of 40
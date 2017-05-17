The Border is an entity that represents two adjacent regions, or regions close enough that armies can travel from one to the other directly.

# Data Structure

* **Id** _(Read-only String)_
  * Unique identifier of the border
  * It's value is always the concatenation of the region identifiers separated by a colon (":")
  * It can contain a minimum of 7 characters, and a maximum of 81
* **Region1Id** _(String)_
  * The unique identifier of one of the regions.
  * It can contain a minimum of 3 characters, and a maximum of 40
* **Region2Id** _(String)_
  * The unique identifier of the other region.
  * It can contain a minimum of 3 characters, and a maximum of 40
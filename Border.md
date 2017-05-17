The Border is an entity that represents two adjacent regions, or regions close enough that armies can travel from one to the other directly.

# Data Structure

* **Id** _(Read-only String)_
  * Unique identifier of the border
  * It's value is always the concatenation of the region identifiers separated by a colon (":")
* **Region1Id** _(String)_
  * The unique identifier of one of the regions.
* **Region2Id** _(String)_
  * The unique identifier of the other region.
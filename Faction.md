The Faction is an entity that represents a country, or the ruling body that governs a set of regions.

Each faction represents a player in the game.

# Data Structure

* **Id** _(String)_
  * Unique identifier of the faction
  * It can contain a minimum of 3 characters, and a maximum of 40
* **Name** _(String)_
  * The name of the faction
  * It can contain a minimum of 3 characters, and a maximum of 20
* **Description** _(String)_
  * The description of the faction
  * It can contain a minimum of 3 characters, and a maximum of 300
* **Colour** _(Colour)_
  * Representative RGB colour of the faction
* **Wealth** _(Decimal)_
  * The amount of money owned by the faction
  * It's minimum value is 0, and its maximum value is 100,000
A **resource** is a special bonus that applies to a [[region|Region]].

# Types

## Economic

Those resources offer economic bonuses.

## Military

Those resources offer military bonuses.

# Data Structure

* **Id** _(String)_
  * Unique identifier of the resource
  * It can contain a minimum of 3 characters, and a maximum of 40
* **Name** _(String)_
  * The name of the resource
  * It can contain a minimum of 3 characters, and a maximum of 20
* **Description** _(String)_
  * The description of the resource
  * It can contain a minimum of 3 characters, and a maximum of 300
* **Type** _(Enumeration)_
  * The [[type|Resource#types]] of the resource
* **Output** _(Integer)_
  * The state of the resource
  * It's minimum value is 0, and its maximum value is 100

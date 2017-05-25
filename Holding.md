Each [[Region]] is comprised of one or more **holdings**, and are the main source of troops and income.

# Data Structure

* **Id** _(String)_
  * Unique identifier of the holding
  * It can contain a minimum of 3 characters, and a maximum of 40
* **Name** _(String)_
  * The name of the holding
  * It can contain a minimum of 3 characters, and a maximum of 20
* **Description** _(String)_
  * The description of the holding
  * It can contain a minimum of 3 characters, and a maximum of 300
* **Type** _(Enumeration)_
  * The type of the holding
  * It can be either [[Fortress|Holding#Fortress]], [[City|Holding#City]], [[Temple|Holding#Temple]], [[Fort|Holding#Temple]]

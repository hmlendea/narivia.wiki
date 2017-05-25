Each [[Region]] is comprised of one or more **holdings**, which are the main source of troops and income.

# Types

## Fortress

The fortresses are military-oriented holdings.

| Defence | Recruitment | Economy |
| ------- | ----------- | ------- |
| High    | High        | Low     |

## City

The cities are economy-oriented holdings.

| Defence | Recruitment | Economy |
| ------- | ----------- | ------- |
| Low     | Low         | High    |

## Temple

The temples are economy-oriented holdings.

| Defence | Recruitment | Economy |
| ------- | ----------- | ------- |
| Medium  | Medium      | Medium  |

## Village

The villages are recruitment-oriented holdings.

| Defence | Recruitment | Economy |
| ------- | ----------- | ------- |
| Low     | High        | Medium  |

## Port

The ports are economy-oriented holdings.

| Defence | Recruitment | Economy |
| ------- | ----------- | ------- |
| None    | None        | High    |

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
  * It can be either [[Fortress|Holding#gortress]], [[City|Holding#vity]], [[Temple|Holding#temple]], [[Port|Holding#Port]]
* **RegionId** _(String)_
  * Unique identifier of the [[region|Region]] to which this holding belongs to
  * It can contain a minimum of 3 characters, and a maximum of 40
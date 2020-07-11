## LogBook Data Model Specification

For each event, the following list of values (if available) will be stored into the `logbook` database. If one is navigating through waters without a connection to the server, all of the listed values below are not going to be available, then only the values such as `time`, `position`, `CoG` and `SoG` which can be retrieved from a smart phone will be stored. Important values from the server are:

* `time` which is stored in the [RFC 3339](https://tools.ietf.org/html/rfc3339) extension format
* `position` composed of `longitude(deg)` and `latitude(deg)`
  * `navigation.position` The position of the vessel
* `heading` in Radian
  * `navigation.headingMagnetic` Current magnetic heading of the vessel 
* `COG` in Radian
  * `navigation.courseOverGroundMagnetic` or `navigation.courseOverGroundTrue`
* `STW`  in m/s
  * `navigation.speedThroughWater` the vessel's speed through the water
* `SOG` in m/s
  * `navigation.speedOverGround` the vessel's speed over ground
* `depth` in m
  * `environment.depth.belowTransducer` the vessel's depth below the transducer
* `True wind speed` in m/s
  * `environment.wind.speedTrue` wind speed over water or `environment.wind.speedApparent`
* `Apparent wind speed` in m/s
  * `environment.wind.speedApparent`
* `Apparent wind angle` in rad
  * `environment.wind.angleApparent`
* `Angle wind water` in rad
  * `environment.wind.angleTrueWater`
* `Wind direction` in m/s
  * `environment.wind.directionTrue`
* `water temperature` in K (Kelvin)
  * `environment.water.temperature` current water temperature
---
The syntax describes how the message should be formatted in the signalk's syntax. The discussion is still open if one should use this newly created `logbook` object or use an existing `notification` message from signalk.

**/logbook**

**Description:** A wrapper object for logbook entries, primarily intended for `vessels` .

---

**/logbook/\<RegExp\>**

**Title:** logbook

**Description:** The regular expression (regex) pattern is used for validation of an MMSI or Signal K UUID identifier for the vessel.

------

**/logbook/\<RegExp\>/\<events\>**

**Description:** Different possible events that are either `automatically` triggered or `triggered` by a user on the `vessel`. 

**Enum:** [AUTO, GROUNDING, REEFING, ANCHORING, MOB, FIRE, SINKING, FLOODING, COLLISION, ABANDON, ADRIFT, PIRACY, ...]

------

**/logbook/\<RegExp\>/auto**

**Title:** auto

**Description:** This is an `automatic` generated log message that repeats after a `user specified` time period; For example every 30 minutes.

------

**/logbook/\<RegExp\>/grounding**

**Title:** grounding (deliberate or accidental???)

**Description:**  This is an `event` triggered message which signals that the `vessel` ... finish description based on definition of grounding.

------

**/logbook/\<RegExp\>/reefing**

**Title:** reefing

**Description:** This is an `event` triggered message which signals that the `vessel` has reduced or increased the area of a sail.

------

**/logbook/\<RegExp\>/anchoring**

**Title:** anchoring

**Description:** This is an `event` triggered message which signals that the `vessel` is performing `anchoring operations` to safely hold the `vessel` in place in the middle of the water.

------

**/logbook/\<RegExp\>/docking**

**Title:** docking

**Description:** This is an `event` triggered message which signals that the `vessel` is about to be secured to a `dock`. 

------

##### Abbreviations

* `SOG` Speed over Ground
* `STW` Speed through Water
* `GPS` Global Positioning System 
* `COG` Course over Ground
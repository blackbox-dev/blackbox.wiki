## LogBook Data Model Specification

For each event, the following list of values (if available) will be stored into the `logbook` database. If one is navigating through waters without a connection to the server, all of the listed values below are not going to be available, then only the values such as `time`, `position`, `CoG` and `SoG` which can be retrieved from a smart phone will be stored. _This functionality has not been implemented and would need to be realized within the frontend_. Important values from the server to be persisted to the logbook are:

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
##### Abbreviations

* `SOG` Speed over Ground
* `STW` Speed through Water
* `GPS` Global Positioning System 
* `COG` Course over Ground
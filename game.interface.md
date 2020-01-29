# Introduction
This entity contains a lot of functions to interact with the game engine.

## Construction
### buildConstruction(cons, parms, pos)
Builds track (or something else?)
* `cons`: `industry/tracklist.con`
* `parms`: 
  * `{ productionLevel = 0, tracklist = params.tracklist_north }`
* `pos`: `transf.rotZTransl(0.0, vec3.new(table.unpack(params.tracklist_north[1].node0pos)))`

### upgradeConstruction(cons, parms)
Upgrades track (or something else?)
* `cons`: `industry/tracklist.con`
* `parms`: 
  * `{ productionLevel = 0, tracklist = params.tracklist_north }`
  * `{ productionLevel = 0, tracklist = params.tracklist_mid, edgeType = "TUNNEL" }`
  * `{ productionLevel = 0, inputEnabled = 0 }`

## Entities
### getDepots()
returns the ids of all the depots

### getEntities(zone, parms)
returns the ids of all the entities in the specified zone
* `zone`: `{ pos = params.pos_virginiaCity, radius = 200 }`
* `parms`: 
  * `{ type = "CONSTRUCTION" }`
  * `{ type = "STATION" }`
  * `{ type = "STATION_GROUP" }`
  * `{ type = "VEHICLE" }`
  * `{ type = "VEHICLE_DEPOT" }`
  * `{ type = "CONSTRUCTION" }`

### getLines(parms)
returns the ids of all the lines

* `parms`: Filters the lines (optional)
  * `{ stationGroup = stations[j] }`

### getEntity(id)
Returns the entity with the specified id

### getStations(filter)
returns the ids of all the towns
* `filter` (optional): `{ town = town, carrier = "ROAD" }`

### getTowns()
returns the ids of all the towns

### getVehicles()
returns the ids of all the vehicles

### getWorld(?)
Presumably gets the world entity?

## Network
### findPath(entityId1, entityId2)
tries to find a path between the two entities. Will return nil if no path is present.

## Transport model
### getTownTransportSamples(townId)
Returns an array { numberOfPassengersArrived, numberOfPassengersSent }

### getStationTransportSamples(stationId)
Returns an array { numberOfPassengersArrived, numberOfPassengersSent }


## Game time
### getGameTime()
* Current year: `game.interface.getGameTime().date.year`
* Current time (s): `game.interface.getGameTime().time`

### getGameTime()
* milliseconds per game day: `game.interface.getMillisPerDay()`

### TODO:

function: 000002366C0869A0


clearJournal	function: 000002366C085620
spawnAnimal	function: 000002366C085520
getLog	function: 000002366C085220
setDate	function: 000002366C086CE0
setMarker	function: 000002366C0863E0
setName	function: 000002366C085560
getCompanyScore	function: 000002366C086EE0
getCargoTypes	function: 000002366C0860A0
getDateFromNowPlusOffsetDays	function: 000002366C086660
replaceVehicle	function: 000002366C085BE0
getBuildingType	function: 000002366C0853E0
getGameDifficulty	function: 000002366C0857A0
getTownCargoSupplyAndLimit	function: 000002366C0869E0
getIndustryTransportRating	function: 000002366C086BA0
bulldoze	function: 000002366C0859E0
getIndustryShipping	function: 000002366C086A20
getIndustryProductionLimit	function: 000002366C086E60
getIndustryProduction	function: 000002366C086B60
getTownReachability	function: 000002366C0862E0
getTownTrafficRating	function: 000002366C086360
getTownEmission	function: 000002366C086C60
setGameSpeed	function: 000002366C0859A0
setTownCapacities	function: 000002366C086DE0
getPlayer	function: 000002366C085D60
getHeight	function: 000002366C085BA0
getMillisPerDay	function: 000002366C086E20
getBuildingTypes	function: 000002366C0860E0
getEntities	function: 000002366C085460
addPlayer	function: 000002366C0865A0
getConstructionEntity	function: 000002366C086860
setZone	function: 000002366C086560
setMaximumLoan	function: 000002366C0865E0
getGameSpeed	function: 000002366C0854E0
upgradeConstruction	function: 000002366C085C60
setPlayer	function: 000002366C086C20
setMissionState	function: 000002366C086FA0
setMinimumLoan	function: 000002366C086AE0
getName	function: 000002366C0856E0
startEvent	function: 000002366C0866A0
getTownCapacities	function: 000002366C086960
getDestinationDataPerson	function: 000002366C086EA0
setBulldozeable	function: 000002366C085B60
getPlayerJournal	function: 000002366C085DA0
setTownDevelopmentActive	function: 000002366C0855A0
book	function: 000002366C085EA0
setBuildInPauseModeAllowed	function: 000002366C086460
getCargoType	function: 000002366C085360
getStations	function: 000002366C085420


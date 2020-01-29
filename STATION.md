# Introduction
Rail stations consist of STATION and STATION_GROUP entities:

# Default length passenger station (side), 160m
```lua
{
    cargo = false,
    town = 20199,
    stationGroup = 25314,
    position = {
        1 = -831.72839355469,
        2 = -439.52444458008,
        3 = 3.0163793563843,
    },
    carriers = {
        RAIL = true,
    },
    type = "STATION",
    id = 25313,
    name = "Ilkeston",
}

{
    position = {
        1 = -831.72839355469,
        2 = -439.52444458008,
        3 = 3.0163793563843,
    },
    stations = {
        1 = 25313,
    },
    itemsUnloaded = {
        _lastMonth = {
            _sum = 0,
        },
        _lastYear = {
            _sum = 0,
        },
        _sum = 0,
    },
    itemsLoaded = {
        _lastMonth = {
            _sum = 0,
        },
        _lastYear = {
            _sum = 0,
        },
        _sum = 0,
    },
    cargoWaiting = {
    },
    type = "STATION_GROUP",
    id = 25314,
    name = "Ilkeston",
}
```

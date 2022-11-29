In order to define a location, you have to import a location object from `aladhan.location_types`. There is 3 types of locaton objects:

<br>

## `Coordinates`

Coordinates (latitude and longitude) are like X and Y coordinates on a map, you can see your own coordinates by clicking [here](https://mycoordinates.xyz/).

Arguments:

- `latitude: float (required)`
- `longitude: float (required)`

Example:

```python
from aladhan.location_types import Coordinates

location = Coordinates(latitude=51.507351, longitude=-0.127758)
```

<br>

## `City`

City is a location object that is defined by a city name and a country alpha-2 code.

Arguments:

- `city: str (required)` - The city name
- `country: str (required)` - The ISO 3166-1 alpha-2 country code
- `state: str (optional)` - State name

Example:

```python
from aladhan.location_types import City

location = City("London", "GB")
# or
location = City("London", "GB", "England")
```

<br>

## `Address`

Address location type takes the address as a parameter, it can be a street address, a city name, a postal code or a combination of all. According to the official aladhan.com prayer times API, here is a list of valid addresses:

_1420 Austin Bluffs Parkway, Colorado Springs, CO OR 25 Hampstead High Street, London, NW3 1RL, United Kingdom OR Sultanahmet Mosque, Istanbul, Turkey_

Arguments:

- `address: str (required)` - The address

Example:

```python
from aladhan.location_types import Address

location = Address("1420 Austin Bluffs Parkway, Colorado Springs, CO")
```

<br>

[Previous: Getting Started](https://github.com/Kh4lidMD/AlAdhan/wiki/Getting-Started) | [Next: Initializing Client](https://github.com/Kh4lidMD/AlAdhan/wiki/Initializing-Client)
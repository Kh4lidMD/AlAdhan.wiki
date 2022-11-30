After [defining a location](/wiki/3-LOCATION-TYPES.md), now we have to init the client.

<br>

## Initializing the client (`aladhan.Aladhan`)

Arguments:

- `default_location: City | Address | Coordinates (optional)` - The location to get the prayer times for.

Returns:

- `Aladhan` - The client object.

Raises:

- None

Example:

```python
from aladhan import Aladhan, City

location = City("Doha", "QA") # QA: Qatar in alpha-2 code
client = Aladhan(location)
```

please note that `default_location` argument is optional because we can pass it either in every request or in the client initialization, but if we pass it during the initialization, we don't have to pass it in every request.

_If both are passed, the location passed in the request will be used._

_If none is passed, a `ValueError` will be raised._

<br>

[Previous: Location Types](/wiki/3-LOCATION-TYPES.md) | [Next: Getting prayer times](/wiki/5-GET-TIMINGS.md)
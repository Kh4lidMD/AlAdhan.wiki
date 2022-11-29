We have the `get_prayer_times` method in the `aladhan.Aladhan` class, which is used to get the prayer times for a whole month.

<br>

## `Aladhan.get_prayer_times`

Arguments:

- `location: City | Address | Coordinates (optional)` - The location to get the prayer times for.
- `month: int (optional)` - The month to get the prayer times for (current month by default).
- `year: int (optional)` - The year to get the prayer times for (current year by default).

Returns:

- `list[Adhan]` - A list of `Adhan` objects for the entire month.

Raises:

- `ValueError` - This could be because of that no location is provided during the initialization and no location is passed in the request, or the location is not valid.

Example:

```python
from aladhan import Aladhan
from aladhan.location_types import City

location = City("Doha", "QA") # QA: Qatar in alpha-2 code
client = Aladhan(location)

calendar = client.get_prayer_times()

for adhan in calendar:
    print(adhan)
```

Example of output:

```text
Fajr at 2022/11/01 04:24 (AM)
Dhuhr at 2022/11/01 11:17 (AM)
Asr at 2022/11/01 02:31 (PM)
Maghrib at 2022/11/01 04:53 (PM)
Isha at 2022/11/01 06:23 (PM)
Fajr at 2022/11/02 04:24 (AM)

...
```

Note that the output is for the entire month, for getting the prayer times for **today** only, set the `today_only` parameter to `True` in the `Aladhan` class.

```py
calendar = client.get_prayer_times(today_only=True)
```

To read more about the `Adhan` object, see the next section.

<br>

[Previous: Initialization](https://github.com/Kh4lidMD/AlAdhan/wiki/Initializing-Client) | [Next: Adhan Object](https://github.com/Kh4lidMD/AlAdhan/wiki/Adhan-Object)
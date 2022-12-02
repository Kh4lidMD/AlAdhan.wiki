We can get today's prayer times, all current month prayer times, or annual prayer times using `get_calendar_times`, `get_today_times`, or `get_annual_times` methods.

All of them return a list of `Adhan` objects with some useful methods.

Let's initialize the client first:

```py
from aladhan import Aladhan, City

location = City("Doha", "QA"): # QA: Qatar in alpha-2 country code
aladhan = Aladhan(location) # returns `Aladhan` object
```

_Note: All the methods will raise `ValueError` if no location is provided either in the initialization or in the method call._

<br>

## `Aladhan.get_today_times`

Arguments:

- `location: City | Address | Coordinates (optional)` - The location to get the prayer times for.

<br>

## `Aladhan.get_calendar_times`

Arguments:

- `location: City | Address | Coordinates (optional)` - The location to get the prayer times for.
- `year: int (optional)` - The year to get the prayer times for.
- `month: int (optional)` - The month to get the prayer times for.

<br>

## `Aladhan.get_annual_times`

Arguments:

- `location: City | Address | Coordinates (optional)` - The location to get the prayer times for.
- `year: int (optional)` - The year to get the prayer times for.

<br>

Example:

```py
for adhan in aladhan.get_today_times():
    print(adhan)
```

Example of output:

```text
Fajr at 2023/01/01 05:00 (AM)
Dhuhr at 2023/01/01 12:00 (PM)
Asr at 2023/01/01 03:00 (PM)
Maghrib at 2023/01/01 05:00 (PM)
Isha at 2023/01/01 06:00 (PM)
```

_The output is depended on the magic function `__str__` while `Adhan` object has a lot of useful methods_, to read more about the `Adhan` object, see the next section.

<br>

[Previous: Initialization](https://github.com/Kh4lidMD/AlAdhan/wiki/Initializing-Client) | [Next: Adhan Object](https://github.com/Kh4lidMD/AlAdhan/wiki/Adhan-Object)
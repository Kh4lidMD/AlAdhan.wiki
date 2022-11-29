Let's get some `Adhan` objects:

```python
from aladhan import Aladhan
from aladhan.location_types import City

location = City("Doha", "QA") # QA: Qatar in alpha-2 code
client = Aladhan(location)

calendar = client.get_prayer_times()
```

And the `calendar` variable will have a list of `Adhan` objects for the entire month, here is a full list of all the attributes of the `Adhan` object:

<br>

### `Adhan.readable_timing`

Returns the prayer time in a readable format.

Arguments:

- `show_time: bool=True` to show the time or not.
- `show_date: bool=True` to show the date in the YYYY/MM/DD format or not.
- `_24h: bool=False` display the time in 24h format.
- `arabic: bool=False` display the time in Arabic (change English numbers to Arabic and PM/AM to ص/م).

Returns:

- `str` - The prayer time in a readable format.

Raises:

- None

Note: the date comes first, then the time if both are shown.

Example:

```python
some_adhan = calendar[2]

print(some_adhan.readable_timing())
# 2021/07/03 05:00 (PM)

print(some_adhan.readable_timing(show_time=False))
# 2021/07/03

print(some_adhan.readable_timing(show_date=False))
# 05:00 (PM)

print(some_adhan.readable_timing(_24h=True))
# 2021/07/03 05:00

print(some_adhan.readable_timing(arabic=True))
# ٢٠٢٢/١١/٠١ ٠٥:٠٠ (ص)
```

<br>

### `Adhan.wait`

Wait until the salah time has passed.

_No arguments, raises, or returns._

<br>

### `Adhan.is_passed`

Check if the salah time has passed.

Arguments:

- None

Returns:

- `bool` - `True` if the salah time has passed, `False` otherwise.

Raises:

- None

<br>

### `Adhan.is_hijri`

Returns `True` if the prayer is Hijri (هجرية).

Arguments:

- None

Returns:

- `bool` - `True` if the prayer is Hijri, `False` otherwise.

Raises:

- None

<br>

### `Adhan.is_secret`

Returns `True` if the prayer is secret (سرية).

Arguments:

- None

Returns:

- `bool` - `True` if the prayer is secret, `False` otherwise.

Raises:

- None

<br>

### `Adhan.rakat`

Returns the number of rakat (ركعة) for the prayer.

Arguments:

- None

Returns:

- `int` - The number of rakat for the prayer.

Raises:

- None

<br>

### `Adhan.get_name`

Returns the name of the prayer time.

Arguments:

- `lang: str="en"` the language of the name, can be `en` for English or `ar` for Arabic.

Returns:

- `str` - The name of the prayer time.

Raises:

- None

<br>

[Previous: Get Prayer Times](https://github.com/Kh4lidMD/AlAdhan/wiki/Get-Prayer-Times)
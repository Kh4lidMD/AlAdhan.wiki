Let's get some `Adhan` objects:

```python
from aladhan import Aladhan, City

location = City("Doha", "QA") # QA: Qatar in alpha-2 code
client = Aladhan(location)

calendar = client.get_today_times()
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
# 2021/07/03 11:00 AM

print(some_adhan.readable_timing(show_time=False))
# 2021/07/03

print(some_adhan.readable_timing(show_date=False))
# 11:00 AM

print(some_adhan.readable_timing(_24h=True))
# 2021/07/03 11:00

print(some_adhan.readable_timing(arabic=True))
# ٢٠٢١/٠٧/٠٣ ١١:٠٠ (ص)
```

<br>

### `Adhan.wait`

Wait until the salah time has passed.

Arguments:

- `callback: Callable=None` a function to call when the salah time has passed.
- `threaded_wait: bool=True` to wait in a separate thread or not, this is useful if you want to do other things while waiting and having a callback function.
- `**kwargs` any arguments to pass to the callback function.

Returns:

- `None`

Raises:

- None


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

### `Adhan.sunnan_al_rawatib`

Returns a dictionary with the number of sunnah prayers `before` and `after` the salah.

Arguments:

- None

Returns

- `dict`

Raises:

- None

<br>

[Previous Adhan Object](https://github.com/Kh4lidMD/AlAdhan/wiki/Adhan-Object) | [Next: Exception Handling](https://github.com/Kh4lidMD/AlAdhan/wiki/Exception-Handling/)
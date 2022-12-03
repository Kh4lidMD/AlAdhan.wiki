_New in v4.1.0 Alpha_

<br>

You can handle exceptions by importing them directly from the `aladhan` module, this page describes what each exception is for, and when it's raised.

<br>

## `aladhan.BadRequestException`

This exception is raised when the API returns a **400 Bad Request** error, this happens when the API is unable to process the request, for example, some of the parameters are missing, or invalid.

```py
from aladhan import Aladhan, City

location = City("ABC", "EFG") # Invalid city and country
aladhan = Aladhan(location)

print(aladhan.get_today_times()) # Raises BadRequestException
```

<br>

## `aladhan.RateLimitedException`

This exception is raised when the API returns a **429 Too Many Requests** error, this happens when the API is being used too much, and the rate limit is reached.

According to the API, on this [source](https://community.islamic.network/d/2-is-there-a-rate-limit-on-the-apis):

> For the AlAdhan API in each region, each IP is allowed approximately 14 requests per second.

<br>

## `aladhan.ServerErrorException`

This exception is raised when the API returns a **500 Internal Server Error** error, this means that the API got a non-handled error, and it's unable to process the request.

<br>
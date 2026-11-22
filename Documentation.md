# Documentation

## Contents

| Method                                                                                                             | Description                                                        |
| ------------------------------------------------------------------------------------------------------------------ | ------------------------------------------------------------------ |
| [Get Departures](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#get-departures)           | Get the departures for a given station.                            |
| [Get Service](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#get-service)                 | Get the service information for a given service.                   |
| [Get Live](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#get-live)                       | Get a live departure board for a given station.                    |
| [Get Live Async](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#get-live-async)           | Get a live departure board for a given station (async version).    |
| [Watch Service](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#watch-service)             | Get a live service board for a given service.                      |
| [Watch Service Async](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#watch-service-async) | Get a live service board for a given service (async version).      |
| [Lookup](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#lookup)                           | Find codes of a given location & find location(s) of a given code. |
| [Additional Features](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#additional-features) | Other features not listed above                                    |

## Get Departures

The `get_departures` method returns the departures and arrivals for the station you specified.

The `get_departures` method takes up to 7 arguments. These are:

- `tiploc` (Timing point location code) (a string) - like "KNGX"
- `filter_from` (a string) - like "STEVNGE"
- `filter_to` (a string) - like "STEVNGE"
- `date` (a string) - like "2024-11-16"
- `date_to` (a string) - like "2024-11-16"
- `rows` (an integer) - like 15
- `time` (a string) - like "1250" or "12:50"
- `time_to` (a string) - like "1250" or "12:50"
- `raw` (a boolean) - like "True" or "False"
- `detailed` (a boolean) - like "True" or "False"

A `tiploc` is required. The `filter_from`, `filter_to`, `date`, `date_to`, `rows`<sup>1</sup>, `time`, `time_to`, `raw` and `detailed` arguments are all optional. If left blank, filters will not be applied, and the rows will default to the number of rows returned by the API. See below for additional information about dates and times.

#### Dates and Times:

The date and time arguments can be slightly confusing since the default values are different when some arguments are provided together. The four date/time arguments are as follows:

- `date` (The date you want to request services)
- `time` (The time you want to request services)
- `date_to` (The date you want to request services up until)
- `time_to` (The time you want to request services up until)

The time you pass into the function should be a string of the 24-hour time you need. For example, if you're looking for arrivals at 16:55, you can enter "1655" without the colon or "16:55" with the colon.

history and time constraints are defined by your API key. You can find these restrictions on the API Portal.

##### Date

Providing **only** a `date` argument will show **all** departures and arrivals from 00:00 to 23:59 on that day.

```py
get_departures(tiploc="KNGX", date="2026-11-20")
# Will show departures/arrivals from 00:00 until 23:59 on 2026-11-20
```

##### Time

Providing **only** a `time` argument will show departures from the time you requested to 4 hours from that time.

```py
get_departures(tiploc="KNGX", time="23:00")
# Will show departures/arrivals from 23:00 today until 03:00 the next morning
```

##### Date To

Providing **only** a `date_to` argument will show departures from now until 00:00 on the date you provided.

```py
get_departures(tiploc="FNPK", date_to="2026-11-30")
# Will show departures/arrivals from now until 00:00 on 2026-11-30
```

##### Time To

Providing **only** a `time_to` argument will show departures from now until the time you provided on the same day.

```py
get_departures(tiploc="ALEXNDP", time_to="08:15")
# Will show departures/arrivals from now until 08:15 on the same day.
```

##### Other Parameters

`raw` is also optional and will default to `False` if left blank.

`detailed` is optional and will default to `False` if left blank. This functionality may be limited to your authorisation token.

Here is one request you could provide:

```py
get_departures(tiploc="KNGX", filter_to="STEVNGE", date="2024-11-16", time="1250", rows=20)
```

This request will return **up to** 20 rows of departures for London King's Cross (KNGX) on 16-11-2024 from 12:50, provided they call at Stevenage (STEVNGE).

> [!TIP]
>
> In the `tiploc`, `filter_to` and `filter_from` fields, station CRS _(Computer Reservation System)_ codes **can** be provided instead of a TIPLOC _(Timing Point Location)_ code.
>
> You can now use the [`Lookup` method](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#lookup) to find TIPLOCs and CRS codes.

### Data Extraction - Normal Mode

To get departure data out of the objects, you'll need to iterate through them. Remember you can only do this if you're using normal mode.

Each request you make will return an object, with the following attributes:

- **.location** - _The requested location_
- **.board** - _The contents of the departure board_
  - **.scheduled_arrival** - _The arrival time of the service according to the timetable_
  - **.scheduled_departure** - _The departure time of the service according to the timetable_
  - **.terminus** - _The terminus of the service_
  - **.origin** - _The origin of the service_
  - **.platform** - _The platform the service will depart from_
  - **.expected_arrival** - _The expected arrival time of the service_
  - **.expected_departure** - _The expected departure time of the service_
  - **.scheduled_pass** - _The passing time of the service according to the timetable_<sup>3</sup>
  - **.expected_pass** - _The expected passing time of the service_<sup>3</sup>
  - **.service_uid** - _The Unique ID of the service_
  - **.coaches** - _The number of coaches the service has_

For example, to get the terminus of each service the following code can be implemented:

```py
departures = get_departures(tiploc="KNGX", filter_to="STEVNGE")

print(f"Departures for {departures.location}:\n")

for service in departures.board:
    print(service.terminus)

```

And here's the example output for the above code:

```
Departures for London Kings Cross:

Cambridge
Lincoln Central
Cambridge
Leeds
Cambridge
York
Cambridge
Harrogate
Cambridge
Lincoln Central
Cambridge
Bradford Forster Square
Cambridge
Peterborough
Cambridge
Harrogate
```

---

## Get Service

The `get_service` method returns the information for the specified service.

The `get_service` method takes up to 2 arguments. These are:

- `service_uid` (a string) - like "G54072"
- `date` (a string) - like "2024-11-16"
- `raw` (a boolean) - like "True" or "False"
- `detailed` (a boolean) - like "True" or "False"

A `service_uid` is required. The `date` argument is optional; it will default to the current date if left blank. `raw` is also optional and will default to `False` if left blank.

`detailed` is optional and will default to `False` if left blank. This functionality may be limited to your authorisation token.

Here is one request you could provide:

```py
get_service(service_uid="G54072", date="2024-11-16")
```

This request will return the service information for G54072 on 16-11-2024.

### Data Extraction - Normal Mode

To get service data out of the objects, you'll need to iterate through them. You can only do this if you're using normal mode.

Each request you make will return an object, with the following attributes:

- **.service_uid** - _The Unique ID of the service_
- **.operator** - _The operator of the service_
- **.origin** - _The origin of the service_
- **.destination** - _The destination of the service_
- **.calling_points** - _A list of calling point objects._
  - **.stop_name** - _The name of this stop_
  - **.scheduled_arrival** - _The arrival time of the service according to the timetable_
  - **.expected_arrival** - _The expected arrival time of the service_
  - **.platform** - _The platform the service will depart from_
  - **.line** - _The line the train will be taking_
  - **.scheduled_departure** - _The departure time of the service according to the timetable_
  - **.expected_departure** - _The expected departure time of the service_
  - **.scheduled_pass** - _The passing time of the service according to the timetable_<sup>3</sup>
  - **.expected_pass** - _The expected passing time of the service_<sup>3</sup>
  - **.coaches** - _The number of coaches the service has_<sup>2</sup>
- **.start_time** - _The start time of the service according to the timetable_
- **.end_time** - _The end time of the service according to the timetable_
- **.coaches** - _The number of coaches the service has_<sup>2</sup>

You should iterate through the calling points to get the data out of the objects.

For example, to get the calling points of each service the following code can be implemented:

```py
service_details = get_service(service_uid="W23502")

print(f"Service: {service_details.service_uid}\n")
for calling_point in service_details.calling_points:
    print(f"{calling_point.stop_name}: {calling_point.expected_arrival}")
```

And here's the example output for the above code:

```
Service: W23502

Cambridge:
Foxton: 07:05
Shepreth: 07:08
Meldreth: 07:11
Royston: 07:16
Ashwell & Morden: 07:21
Baldock: 07:26
Letchworth: 07:29
Hitchin: 07:33
Stevenage: 07:39
Knebworth: 07:43
Welwyn North: 07:46
Welwyn Garden City: 07:50
Hatfield: 07:55
Potters Bar: 08:00
Alexandra Palace: 08:09
Finsbury Park: 08:14
London Kings Cross: 08:22
```

---

## Get Live

The `get_live` method displays a live departure board for the specified tiploc. The board will automatically update every 90 seconds (unless you provide a refresh time), to prevent API overuse. This method does not change its output based on your selected complexity; it is meant to replicate a real life station departure board.

The `get_live` method takes up to 2 arguments. These are:

- `tiploc` (Timing point location code) (a string) - like "KNGX"
- `mode` (a string) - like "LCD"
- `refresh` (an integer) - like 90

The `tiploc` argument is mandatory.
The `mode` and `refresh` arguments are optional.

Types of mode:

- **LCD** (Liquid Crystal Display)
  - A board style that uses a variety of colours for different information on the board. This is the default mode if not provided. Use `mode="LCD"`.
- **DMI (Yellow)** (Display Machine Interface)
  - A board style that shows all text in yellow. Use `mode="DMI_yellow"`.
- **DMI (White)** (Display Machine Interface)
  - A board style that shows all text in white. Use `mode="DMI_white"`.

The departure board will **run infinitely** until there is a connection error or you close the board by pressing Ctrl + C.

Your request token expires after approximately 20 minutes. realtime-trains-py will automatically generate a new one when it expires.

Here are some requests you could provide:

```py
get_live(tiploc="ELYY")
# Live board for Ely.

get_live(tiploc="PBRO", mode="DMI_yellow")
# Live board for Peterborough - DMI Yellow mode.
```

And here's the example output for the Live Board for Ely:

```
Ely Live:
16:54 Stansted Airport 2 On time
Calling at: Cambridge, Stansted Airport
16:56 Kings Lynn 1 On time
17:00 Peterborough 1 On time
     16:52:30
```

---

## Get Live Async

The `get_live_async` method displays a live departure board for the specified tiploc. The board will automatically update every 90 seconds (unless you provide a refresh time), to prevent API overuse. This method does not change its output based on your selected complexity; it is meant to replicate a real life station departure board.

The `get_live_async` method takes up to 2 arguments. These are:

- `tiploc` (Timing point location code) (a string) - like "KNGX"
- `mode` (a string) - like "LCD"
- `refresh` (an integer) - like 90

The `tiploc` argument is mandatory.
The `mode` and `refresh` arguments are optional.

Types of mode:

- **LCD** (Liquid Crystal Display)
  - A board style that uses a variety of colours for different information on the board. This is the default mode if not provided. Use `mode="LCD"`.
- **DMI (Yellow)** (Display Machine Interface)
  - A board style that shows all text in yellow. Use `mode="DMI_yellow"`.
- **DMI (White)** (Display Machine Interface)
  - A board style that shows all text in white. Use `mode="DMI_white"`.

The departure board will **run infinitely** until there is a connection error or you close the board by pressing Ctrl + C.

Your request token expires after approximately 20 minutes. realtime-trains-py will automatically generate a new one when it expires.

Since this method uses async, you'll need to import `asyncio` when you start your file:

```py
import asyncio
```

Here are some requests you could provide:

```py
await get_live(tiploc="ELYY")
# Live board for Ely.

await get_live(tiploc="PBRO", mode="DMI_yellow")
# Live board for Peterborough - DMI Yellow mode.
```

And here's the example output for the Live Board for Ely:

```
Ely Live:
16:54 Stansted Airport 2 On time
Calling at: Cambridge, Stansted Airport
16:56 Kings Lynn 1 On time
17:00 Peterborough 1 On time
     16:52:30
```

### Why Use Async

The `get_live-async` method retrieves real-time departure information, which involves making requests that can take time to complete. Using asynchronous programming allows `realtime-trains-py` to perform these requests without blocking the rest of the program while it waits for a response.

The async method allows the departure data to be requested in a non-blocking way, while await pauses that specific operation until the response is available without stopping other asynchronous tasks from running.

This is useful for `get_live_async` because the method refreshes the departure board every 90 seconds. If requests were performed synchronously, the application could become unresponsive while waiting for the API to respond. With asynchronous execution, `realtime-trains-py` can remain responsive and continue performing other tasks while the data is being retrieved.

Separating the asynchronous functionality into its own method also improves the structure of the program. The method is responsible for retrieving the latest departure information, while other parts of the application can focus on processing and displaying that information.

---

## Watch Service

The `watch_service` method displays a live service board for the specified service. The board will automatically update every 90 seconds (unless you provide a refresh time), to prevent API overuse. This method does not change its output based on your selected complexity; it is meant to replicate a real life station departure board.

The `watch_service` method takes up to 2 arguments. These are:

- `service_uid` (Timing point location code) (a string) - like "KNGX"
- `mode` (a string) - like "LCD"
- `refresh` (an integer) - like 90

The `service_uid` argument is mandatory.
The `mode` and `refresh` arguments are optional.

Types of mode:

- **LCD** (Liquid Crystal Display)
  - A board style that uses a variety of colours for different information on the board. This is the default mode if not provided. Use `mode="LCD"`.
- **DMI (Yellow)** (Display Machine Interface)
  - A board style that shows all text in yellow. Use `mode="DMI_yellow"`.
- **DMI (White)** (Display Machine Interface)
  - A board style that shows all text in white. Use `mode="DMI_white"`.

The departure board will **run infinitely** until there is a connection error or you close the board by pressing Ctrl + C.

Your request token expires after approximately 20 minutes. realtime-trains-py will automatically generate a new one when it expires.

Here are some requests you could provide:

```py
watch_service(service_uid="W84807")
# Live service board for W84807.

watch_service(service_uid="W84807", mode="DMI_white")
# Live service board for W84807 - DMI White mode.
```

And here's the example output for watching W84807:

```
W84807: 11:54 Liverpool Lime Street to Hull
  │
  ├─ 11:54 Cancelled Liverpool Lime Street P3
  │
  ├─ 12:06 Cancelled Lea Green P1
  │
  ├─ 12:30 Cancelled Manchester Victoria P4
  │
  ├─ 12:40 Cancelled Stalybridge P4
  │
  ├─ 13:01 Cancelled Huddersfield P3
  │
  ├─ 13:27 Cancelled Leeds P15
  │
  ├─ 13:50 Cancelled Selby P1
  │
  ├─ 14:11 Cancelled Brough P1
  │
  ╰─ 14:25 Cancelled Hull P5

Operated by Transpennine Express

         14:00:00
```

---

## Watch Service Async

The `watch_service_async` method displays a live service board for the specified service. The board will automatically update every 90 seconds (unless you provide a refresh time), to prevent API overuse. This method does not change its output based on your selected complexity; it is meant to replicate a real life station departure board.

The `watch_service` method takes up to 2 arguments. These are:

- `service_uid` (Timing point location code) (a string) - like "KNGX"
- `mode` (a string) - like "LCD"
- `refresh` (an integer) - like 90

The `service_uid` argument is mandatory.
The `mode` and `refresh` arguments are optional.

Types of mode:

- **LCD** (Liquid Crystal Display)
  - A board style that uses a variety of colours for different information on the board. This is the default mode if not provided. Use `mode="LCD"`.
- **DMI (Yellow)** (Display Machine Interface)
  - A board style that shows all text in yellow. Use `mode="DMI_yellow"`.
- **DMI (White)** (Display Machine Interface)
  - A board style that shows all text in white. Use `mode="DMI_white"`.

The departure board will **run infinitely** until there is a connection error or you close the board by pressing Ctrl + C.

Your request token expires after approximately 20 minutes. realtime-trains-py will automatically generate a new one when it expires.

Since this method uses async, you'll need to import `asyncio` when you start your file:

```py
import asyncio
```

Here are some requests you could provide:

```py
await watch_service(service_uid="W84807")
# Live service board for W84807.

await watch_service(service_uid="W84807", mode="DMI_white")
# Live service board for W84807 - DMI White mode.
```

And here's the example output for watching W84807:

```
W84807: 11:54 Liverpool Lime Street to Hull
  │
  ├─ 11:54 Cancelled Liverpool Lime Street P3
  │
  ├─ 12:06 Cancelled Lea Green P1
  │
  ├─ 12:30 Cancelled Manchester Victoria P4
  │
  ├─ 12:40 Cancelled Stalybridge P4
  │
  ├─ 13:01 Cancelled Huddersfield P3
  │
  ├─ 13:27 Cancelled Leeds P15
  │
  ├─ 13:50 Cancelled Selby P1
  │
  ├─ 14:11 Cancelled Brough P1
  │
  ╰─ 14:25 Cancelled Hull P5

Operated by Transpennine Express

         14:00:00
```

### Why Use Async

The `watch_service_async` method retrieves real-time service information, which involves making requests that can take time to complete. Using asynchronous programming allows `realtime-trains-py` to perform these requests without blocking the rest of the program while it waits for a response.

The async method allows the service data to be requested in a non-blocking way, while await pauses that specific operation until the response is available without stopping other asynchronous tasks from running.

This is useful for `watch_service_async` because the method refreshes the service board every 90 seconds. If requests were performed synchronously, the application could become unresponsive while waiting for the API to respond. With asynchronous execution, `realtime-trains-py` can remain responsive and continue performing other tasks while the data is being retrieved.

Separating the asynchronous functionality into its own method also improves the structure of the program. The method is responsible for retrieving the latest service information, while other parts of the application can focus on processing and displaying that information.

---

## Lookup

## CHANGED for `VERSION 2027.2.2 [BETA]`

The `lookup` feature allows you to find the CRS codes and TIPLOCs of a given location as well as find the location(s) of a given CRS code or TIPLOC.

The `lookup` method takes up to 3 arguments. These are:

- `code` (a string) - like "KNGX" or "KGX"
- `location` (a string) - like "London Kings Cross"
- `raw` (a boolean) - like "True" or "False"

You can **only** provide one of `code` or `location`. Valid implementations are shown below:

```python
# Returns json containing all CRS codes and TIPLOCs across the UK
rtt.lookup()
# Or
rtt.lookup(raw = True)

# Returns a list of locations for "KGX"
rtt.lookup(
    code = "KGX",
    raw = True
)

# Prints a list of locations for "KGX"
rtt.lookup(
    code = "KGX"
)

# Returns a dictionary of LocationData for "London Kings Cross"
rtt.lookup(
    location = "London Kings Cross",
    raw = True
)

# Prints a list of LocationData for "London Kings Cross"
rtt.lookup(
    location = "London Kings Cross"
)
```

> [!WARNING]
>
> ### Invalid Implementation
>
> This implementation will return a `TooManyArguments` error
>
> ```python
> rtt.lookup(
>    location = "London Kings Cross"
>    code = "KGX"
> )
> ```

## Additional Features

### Version `VERSION 2027.2.2 [BETA]`

To get the current version of `realtime-trains-py`, you can use `rtt._VERSION`. The output will be `xxxx.x.x [STABLE]` for stable versions or `xxxx.x.xbx [BETA] (B[numbers])` for pre-releases on Test PyPi.

If you're unsure what version of `realtime-trains-py` you're running, run `print(rtt._VERSION)`. Copy the whole line if you're reporting a bug

## Footnotes

<sup>1</sup> `rows` will be ignored if you're using complex or complex (custom) mode.

<sup>2</sup> There are two coaches attributes for `get_service` as some services divide or join trains at some stops, so their number of coaches will change.

The number of coaches within the calling point shows the number of coaches the service has at that particular stop, whereas the number of coaches outside the calling point shows the number of coaches at the end of the service.

<sup>3</sup> This feature is only available if your API token has detailed entitlements **and** you enable detailed.

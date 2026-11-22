# Complex Modes

## Introduction

### Summary

- Grants full, unrestricted access to all available API data
- No restrictions on the data you can query
- Data is returned in raw JSON format without any formatting
- Best suited for advanced users familiar with .json files and looking for complete control over the data
- Use `complexity="complex"`

Complex mode offers complete and unrestricted access to all data available through the API, making it the ultimate choice for users who need full control over the information they retrieve. Unlike simple mode, complex mode imposes no restrictions on the type or range of data you can access, giving you the freedom to explore every aspect of the API's capabilities.

One key difference in complex mode is that the data is provided in its raw form, as a new JSON file. This means no additional formatting or processing is applied to make the data human-readable. While this offers maximum flexibility and detail, it requires you to be familiar with JSON files and how to handle and process them effectively.

This mode is highly recommended for advanced users such as developers, data analysts, or railway enthusiasts with experience working with raw data structures. It’s the perfect option for building custom tools, integrating with advanced systems, or performing in-depth analysis where formatted data might be too restrictive.

For those who appreciate the full complexity of the railway data ecosystem and are comfortable navigating JSON files, Complex Mode delivers the ultimate "nerdy train stuff" experience. Just be prepared to handle the raw data and craft your workflows to extract the insights you need!

To use complex mode, use `complexity="complex"` in your initialising code.

### Folders

By default, complex mode saves files into the `realtime_trains_py_data` folder. You are able to select your own folder for files to be saved when using `get_departures`, `get_service` and `lookup`.

The folder can be selected when you initialise or as a method argument. Providing a folder as a method argument overrides **any folder** you selected when initialising. Check the example below.

```python

rtt = RealtimeTrainsPy(
    request_token="<YOUR_REQUEST_TOKEN>",
    complexity="complex",
    folder="path/to/folder"
)

rtt.get_departures(tiploc="KNGX")
# Saves inside path/to/folder, since that was specified above


rtt.get_departures(tiploc="KNGX", folder="path/to/another/folder")
# Saves inside path/to/another/folder, since folders provided as parameters override all other folders

rtt.get_departures(tiploc="KNGX")
# Still saves inside path/to/folder, since realtime-trains-py doesn't remember the last folder

```

To prevent any confusion, documentation will not provide **any** information about folders. You can find information about this on this page.

---

## Using Complex Mode

Complex mode offers you complete unrestricted access to the Realtime Trains API. However, it is not recommended for anyone with a limited understanding of Python and `json` files. Before you start using complex mode, it is recommended that you understand the structure of `json` files and how to extract data, otherwise you may not reap all the benefits complex mode offers you. You can use this [MDN article](https://developer.mozilla.org/en-US/docs/Learn_web_development/Core/Scripting/JSON) to get you started.

### Let's Get Started!

Firstly, start by creating a new python file, with a name of your choice.

To initialise complex mode, you need to set your complexity to `"complex"`, as shown below.

```py
from realtime_trains_py import RealtimeTrainsPy

rtt = RealtimeTrainsPy(
    request_token="<YOUR_REQUEST_TOKEN>"
    complexity="complex",
    folder="path/to/folder" # Optional for complex (custom)
)
```

> [!CAUTION]
> Keep your request token private.

Once you've done this, you can run your file to make sure you don't run into any errors. If you run into any errors, check out the [errors page](https://github.com/anonymous44401/realtime-trains-py/wiki/Errors) to find a solution to them.

When you run complex mode for the first time, you'll see a new folder appear - `realtime_trains_py_data` is the default folder if you haven't picked a folder. If you're using a custom folder, you'll see your folder appear. `realtime-trains-py` saves all your API requests in a folder, giving you easy access to your data. The folder will be generated in the same directory where your code is executed. For example, if you're working in a project folder using VS Code, the folder will appear in your Explorer panel within that directory.

The next step is to start running your code. You don't need to assign any variables to your commands with complex mode as all the data you request will automatically get added to a new `.json` file. When sending a request, the file name will be returned. `realtime-trains-py` does not handle any data for you, apart from formatting `.json` files. To use the data provided to its full extent, you'll need to create your own program.

The reason `realtime-trains-py` don't handle this data is to give you to get unrestricted access to everything the Realtime Trains API has to offer. For easier access to the data, use simple or advanced mode.

The line of code below will create a new `.json` file called `G54071_on_2024-11-16_service_data.json`.

```py
rtt.get_service(service_uid="G54071", date="2024-11-16")
```

If you don't specify a date, the date today will be used. For example, if you run the following code on 22/11/2024, you'll get the service data for G54071 on 22/11/2024 and your file will be called `G54071_on_2024-11-22_service_data.json`.

```py
rtt.get_service(service_uid="G54071")
```

The same goes for using `get_departures`.

```py
rtt.get_departures(tiploc="PBRO", date="2024-11-16")
```

Before running the code, make sure there **isn't already a file with the same name in the destination directory.** Running the code above creates a new `.json` file named `PBRO_on_2024-11-16_board_data.json`. Because duplicate filenames are not allowed, the code will fail with a file write error if a file with that name already exists.

For example, if `PBRO_on_2024-11-16_board_data.json` already exists, you won't be able to run the code below until you delete the existing file or rename it.

```py
rtt.get_departures(tiploc="PBRO", date="2024-11-16")
```

This behaviour is intentional. Since `realtime-trains-py` can't determine whether you want to keep or overwrite an existing file, it prevents accidental data loss by refusing to overwrite files automatically.

Check out the documentation for all of the methods [here](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation).

Running `get_service` or `get_departures` with complex mode will create a new, formatted `.json` file in the `realtime_trains_py_data` folder, or your specified folder with the response from the API.

`get_live` and `watch_service` are meant to represent real life station boards, so your complexity choice is ignored. It doesn't format differently for each complexity. `lookup` doesn't use a complexity and instead relies on the `raw`. More information about this can be found in the next section.

---

## Raw Mode

Raw allows you get data from the API returned straight to your program. This is available for `get_departures`, `get_service` and `lookup`. You can add `raw=True`as an argument to these three methods, like below.

```python
rtt.get_departures(
    tiploc = "KNGX",
    raw = True
)
```

When using `get_departures` and `get_service`, using `raw=True` will **return** a json of the data you requested, instead of creating a new file.

### Using `lookup`

`lookup` is a funny method; it provides different data based on what parameters you provide. `lookup` ignores your complexity from when you initialised and instead uses `raw` and the parameters to decide how data is returned.

Make sure you [check out the documentation for lookup](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation#lookup).

The table below describes the expected output when using `raw=True`

| `code` provided    | `location` provided | Returned or Outputted Data                                  |
| ------------------ | ------------------- | ----------------------------------------------------------- |
| :white_check_mark: | :white_check_mark:  | Boolean denoting if the code is for that location returned  |
| :white_check_mark: | :x:                 | List of `LookupData` objects returned                       |
| :x:                | :white_check_mark:  | List of `LookupData` objects returned                       |
| :x:                | :x:                 | `.json` file of all CRS codes and TIPLOCs saved to a folder |

# Complexities:

## Contents

### [Simple Mode](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity#simple-mode)

### [Advanced Mode](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity#advanced-mode)

### [Complex Mode](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity#complex-mode)

### [Raw Mode](https://github.com/anonymous44401/realtime-trains-py/wiki/Complexity#raw-mode)

> [!WARNING]
>
> ### Complexity removals
>
> `complex_custom` will be removed as an option for complexity in version 2028.1.0 (coming around June 2027). Until that point, you can still use `complexity="complex_custom"`, however you should be aware that this will soon be removed. It is recommended that you change your complexity to `complexity="complex"` now to prevent your code crashing when version 2028.1.0 releases. No other changes need to be made.
>
> `simple_normal` will be removed as an option for complexity in version 2028.1.0 (coming around June 2027). Until that point, you can still use `complexity="simple_normal"`, however you should be aware that this will soon be removed. It is recommended that you change your complexity to `complexity="advanced"` now to prevent your code crashing when version 2028.1.0 releases. No other changes need to be made.
>
> All references of `complex_custom` and `simple_normal` have been replaced with `complex` and `advanced`, respectively.
>
> The reason for the above changes is to make realtime-trains-py easier to understand and maintain. With only 3 complexities, bugs can be found quicker and releases can come out sooner.

The realtime-trains-py package uses a simple system of Literals to specify the complexity level for processing and returning the data you request. This system allows you to choose how data is returned to you, based on your needs and expertise. Each complexity level is tailored to a specific use case and is explained in detail below.

## Simple Mode

### Summary

- Default complexity if left blank
- Ideal for users who prefer straightforward and clear information without delving into technical details
- Provides easy-to-read data
- Recommended for beginners or casual users who want essential train data presented in an accessible format
- Use `complexity="simple"`

Simple mode offers a streamlined way to access key data from the API, making it perfect for those who want straightforward, easy-to-read information without diving into complex technical details.

One of the key features of simple mode is its user-friendly formatting. Any data retrieved through this mode is automatically organised and displayed in a clear, readable table. This removes the need for additional processing or interpretation, making it accessible to users of all technical skill levels.

Simple mode is recommended for users who are looking for a clean and straightforward experience. Whether you're tracking trains for personal use, casual research, or planning purposes, this mode provides all the essential information. Simple mode is ideal for beginners, casual users, or anyone who values simplicity and ease of use over technical depth.

To use simple mode, you can use `complexity="simple"` in your initialising code. Remember you don't have to do this as complexity defaults to `simple` if left blank.

#### Formatting

Using simple mode, data is formatted in a table to make it easier for you to read it. See an example below:

```py
"""
╭──────────────────┬────────────────────┬──────────────────────┬────────────┬──────────────────┬───────────────╮
│ Booked Arrival   │ Destination        │ Origin               │ Platform   │ Actual Arrival   │ Service UID   │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 18:00            │ London Kings Cross │ Leeds                │ 0          │ Exp 18:13        │ C71246        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 18:02            │ London Kings Cross │ Ely                  │ 10         │ Exp 18:13        │ W23374        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 18:05            │ London Kings Cross │ Bradford Interchange │ 1R         │ Exp 18:15        │ G26250        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
"""
# -- snip --
"""
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 21:47            │ London Kings Cross │ Hull                 │ 4          │ Exp 21:46        │ C45779        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 21:50            │ London Kings Cross │ Cambridge            │ 10         │ Exp 21:49        │ W23599        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 22:00            │ London Kings Cross │ Leeds                │ 6          │ Exp 21:57        │ C71270        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 22:02            │ London Kings Cross │ Kings Lynn           │ 9          │ Exp 22:01        │ W23418        │
├──────────────────┼────────────────────┼──────────────────────┼────────────┼──────────────────┼───────────────┤
│ 22:08            │ London Kings Cross │ Aberdeen             │ 0          │ Exp 22:05        │ C71463        │
╰──────────────────┴────────────────────┴──────────────────────┴────────────┴──────────────────┴───────────────╯
"""
```

## Advanced Mode

## `VERSION 2027.2.2 [BETA]`

### Summary

- Ideal for users who want simple, but detailed information without overly complicated technical details
- Provides easy-to-process data
- Recommended for intermediate users who want essential train data presented as objects
- Use `complexity="advanced"`

Advanced mode offers a streamlined way to access key data from the API, making it perfect for those who want simple, but detailed information without overly complicated technical details.

Advanced mode organises all data into objects. Any data retrieved is automatically organised removing the need for additional processing or interpretation, making it simple to get data, with some complexity when processing that data.

Advanced mode is recommended for intermediate users who want essential train data presented as objects. Details for data extraction can be found in the [documentation](https://github.com/anonymous44401/realtime-trains-py/wiki/Documentation) for each method.

To use advanced mode, use `complexity="advanced"` in your initialising code.

## Complex Mode

### Summary

- Best suited for advanced users familiar with `json` files and looking for complete control over the data
- Data is **saved** in `json` files without any additional formatting
- Grants full, unrestricted access to all available API data
- Use `complexity="complex"`

[Read the full documentation for complex mode](https://github.com/anonymous44401/realtime-trains-py/wiki/Complex-Mode).

Complex mode offers complete and unrestricted access to all data available through the API, making it the ultimate choice for users who need full control over the information they retrieve.

Like the other modes, complex mode imposes no restrictions on the type or range of data you can access, giving you the freedom to explore every aspect of the API's capabilities.

One key difference in complex mode is that the data is provided in its raw form as a new `.json` file. This means no additional formatting or processing is applied to make the data human-readable. While this offers maximum flexibility and detail, it requires users to be familiar with `json` files and how to handle or process them effectively.

This mode is recommended for advanced users such as developers, data analysts, or railway enthusiasts with experience working with raw data structures. It’s the perfect option for building custom tools, integrating with advanced systems, or performing in-depth analysis where formatted data might be too restrictive.

Complex mode also ignores some data provided in the queries. For example, the `rows` field will be ignored.

For those who appreciate the full complexity of the railway data ecosystem and are comfortable navigating `json` files, complex mode delivers the ultimate "nerdy train stuff" experience. Just be prepared to handle the raw data and craft your own workflows to extract the insights you need!

To use complex mode, use `complexity="complex"` in your initialising code.

---

### Raw Mode

#### Summary

- Best suited for advanced users familiar with `json` files and looking for complete control over the data
- Completes HTTP requests on your behalf and **returns** the data
- Data is **returned** in `json` format without any formatting
- Grants full, unrestricted access to all available API data
- Use `raw=True` in _method arguments_

Raw mode offers complete and unrestricted access to all data available through the API, making it a great choice for users who need full control over the information they retrieve.

Like the other modes, raw mode imposes no restrictions on the type or range of data you can access, giving you the freedom to explore every aspect of the API's capabilities.

Like complex mode, the data provided in raw mode is **returned** in its raw form in `json` format. This means no additional formatting or processing is applied to make the data human-readable. While this offers maximum flexibility and detail, it requires users to be familiar with `json` and how to handle or process it effectively. Raw mode simply does an HTTP request on your behalf and gives you the data.

This mode is recommended for advanced users such as developers, data analysts, or railway enthusiasts with experience working with raw data structures. It’s the perfect option for building custom tools, integrating with advanced systems, or performing in-depth analysis where formatted data might be too restrictive.

Raw mode also ignores some data provided in the queries. For example, the `rows` field will be ignored.

For those who appreciate the full complexity of the railway data ecosystem and are comfortable navigating `json`, raw mode delivers the ultimate "nerdy train stuff" experience. Just be prepared to handle the raw data and craft your own workflows to extract the insights you need!

To use complex mode, use `raw=True` in _method arguments_.

> [!IMPORTANT]
>
> Using raw mode will override **all** other complexity methods, whichever one you have selected.
>
> The table below shows the precedence of each complexity method.
>
> | Complexity              | Precedence  |
> | ----------------------- | ----------- |
> | `raw=True`              | 1 (Highest) |
> | `complexity="complex"`  | 2           |
> | `complexity="advanced"` | 3           |
> | `complexity="simple"`   | 4 (Lowest)  |

Raw mode is available for:

- `get_departures`
- `get_service`
- `lookup`

See the code below for examples of methods using raw mode.

```python
data = rtt.get_departures(
    tiploc = "KNGX",
    raw = True
)

data = rtt.get_service(
    service_uid = "G54072",
    raw = True
)

data = rtt.lookup(
    raw = True
)
```

---

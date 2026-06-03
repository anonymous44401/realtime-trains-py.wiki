# Complexities:

## Contents 
### [Simple Mode](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Complexity#simple-mode)

### [Complex Mode](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Complexity#complex-mode)

### [Formatting](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Documentation#formatting)

The realtime-trains-py package uses a simple system to specify the complexity level for processing and returning the data you request. This system allows you to choose how detailed or raw you want the data to be, based on your needs and expertise. Each complexity level is tailored to a specific use case and is explained in detail below.

## Simple Mode  

### Summary
- Provides easy-to-read data.
- Ideal for users who prefer straightforward and clear information without delving into technical details.
- Recommended for beginners or casual users who want essential train data presented in an accessible format.
- Default complexity if left blank. 
- Use `complexity="simple"`.


Simple mode offers a streamlined way to access key data from the API, making it perfect for those who want straightforward, easy-to-read information without diving into complex technical details.  

One of the key features of simple mode is its user-friendly formatting. Any data retrieved through this mode is automatically organised and displayed in a clear, readable table. This removes the need for additional processing or interpretation, making it accessible to users of all technical skill levels.  

We recommend simple mode for users who are looking for a clean and straightforward experience. Whether you're tracking trains for personal use, casual research, or planning purposes, this mode provides all the essential information. Simple mode is ideal for beginners, casual users, or anyone who values simplicity and ease of use over technical depth. 

To use simple mode, you can use `complexity="simple"` in your initialising code. You don't have to do this as complexity defaults to simple if left blank. 

> [!TIP]
> Simple mode also comes with the addition of "prettier" and "normal" formatting options. You can use `complexity="simple_normal"` for normal. The default mode when using `complexity="simple"` is prettier. 
>
> This feature only changes your formatting settings and makes things easier for you to read. [Learn more](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Complexity#formatting).


## Complex Mode  

### Summary
- Grants full, unrestricted access to all available API data.
- Data is returned in raw `json` format without any additional formatting.
- Best suited for advanced users familiar with `json` files and looking for complete control over the data.
- Use `complexity="complex"`.

[Read the full documentation](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Complex-Mode).


Complex mode offers complete and unrestricted access to all data available through the API, making it the ultimate choice for users who need full control over the information they retrieve. 

Like the other modes, complex mode imposes no restrictions on the type or range of data you can access, giving you the freedom to explore every aspect of the API's capabilities.

One key difference in complex mode is that the data is provided in its raw form as a new `.json` file. This means no additional formatting or processing is applied to make the data human-readable. While this offers maximum flexibility and detail, it requires users to be familiar with `json` files and how to handle or process them effectively.  

This mode is highly recommended for advanced users such as developers, data analysts, or railway enthusiasts with experience working with raw data structures. It’s the perfect option for building custom tools, integrating with advanced systems, or performing in-depth analysis where formatted data might be too restrictive.  

Complex mode is not fully validated by the package and returns very vague and sometimes confusing errors. Ensure you [read the separate documentation for complex mode](https://github.com/realtime-trains-lang/realtime-trains-py/wiki/Complex-Mode) before you start using it.

Complex mode also ignores some data provided in the queries. For example, the `rows` field will be ignored.

For those who appreciate the full complexity of the railway data ecosystem and are comfortable navigating `json` files, complex mode delivers the ultimate "nerdy train stuff" experience. Just be prepared to handle the raw data and craft your own workflows to extract the insights you need!  

To use complex mode, use `complexity="complex"` in your initialising code.


## Formatting

When using simple mode, you can change the formatting type to better suit your needs.

By using `simple_normal`, you're selecting the normal complexity. This mode formats the data as objects to make it easier to extract and handle data. 

By using `simple`, you're selecting the prettier complexity. This mode formats the data in a table to make it easier for you to read it. See an example below:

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
# section removed for clarity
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
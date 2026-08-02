# anonymous44401 Project Roadmap

You can suggest features by [creating an issue](https://github.com/anonymous44401/realtime-trains-py/issues) and adding the enhancement tag.

## Coming in the next few months:
### Complexity per Method

We've already started to roll out a trial for complexity per method in the form of the `raw` argument in `get_departures`.

It'll work like the below snippet:
```py
rtt.get_departures(
  tiploc = "KNGX",
  filter_to = "PBRO",
  raw = True
)
```

Instead of having to completely reset your complexity for each request, you can now specify if you'd like raw data - a new .json file - per method. 

You can still use `complexity = "{YOUR_CHOICE}"`, but if you use `complexity = "complex"` this will set the complexity *globally*. If you send a request with `raw = False`, the complex mode will take precedence and overrule it. 

However, if you use `complexity = "simple"` or `complexity = "simple_normal"` and then send a request with `raw = False`, the raw will take precedence and overrule it. 

This is still an experimental feature, so any feedback would be greatly appreciated.

|  Complexity            |  Precedence  |
|------------------------|--------------|
| `complexity="complex"` | 1 (Highest)  |
| `raw=True`             | 2            |
| `raw=False`            | 3            |
| `complexity="simple"`  | 4 (Lowest)   | 

---

## Coming further down the line

### `realtime-trains-rs`
A new package, based on `realtime-trains-py`, for [Rust](https://rust-lang.org) is currently in development. Built from the ground up, once released, `realtime-trains-rs` will be baseline for all of my Realtime Trains API Wrapper projects, so will normally get new features before they're introduced to `realtime-trains-py`.

Both projects will remain separate, but will share functionality and styles.

Expected to be released _at some point in 2027..._


---

Other bits on the roadmap:
- Async for `get_live` and `watch_service`
- Automated tests 
- Better file management for complex mode
- CLI support
- More API features (such as Network Rail specific endpoints)
- Reimplementation of `get_arrivals` and `get_station`
- **NEW** Support for detailed and allocation data filtering

A few of the above features will come once `realtime-trains-rs` releases.
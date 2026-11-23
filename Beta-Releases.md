[Back to all releases](https://github.com/anonymous44401/realtime-trains-py/wiki/Release-Notes)

---

If you're interested in keeping up with the latest features, beta and release candidate releases are published to the realtime-trains-py Test PyPi. Check it out [here](https://test.pypi.org/project/realtime-trains-py/).

Release notes for beta and release candidate releases can be found in the [release notes](https://github.com/anonymous44401/realtime-trains-py/releases) section in the repository. You can also find draft release notes for the next update on this page. The release notes on this page will be updated regularly, as changes are committed.

Code changes can be found at the bottom of this page.

Check out the [roadmap](https://github.com/anonymous44401/realtime-trains-py/wiki/Roadmap) to see what's coming to `realtime-trains-py` in the future.

---

# Version 2027.2.2

## DRAFT Release Notes

**Version 2027.2.2** (Launched xx/11/2026).

This release added the ability to get data returned when using `lookup`.

Check out the [source code](https://github.com/anonymous44401/realtime-trains-py/tree/v2027.2.2) for this release.

> [!WARNING]
>
> ### Complexity removals
>
> `complex_custom` will be removed as an option for complexity in version 2028.1.0 (coming around June 2027). Until that date, you can still use `complexity="complex_custom"`, however you should be aware that this will soon be removed. It is recommended that you **change your complexity to `complexity="complex"`** now to prevent your code crashing when version 2028.1.0 releases. No other changes need to be made.
>
> `simple_normal` will be removed as an option for complexity in version 2028.1.0 (coming around June 2027). Until that date, you can still use `complexity="simple_normal"`, however you should be aware that this will soon be removed. It is recommended that you **change your complexity to `complexity="advanced"`** now to prevent your code crashing when version 2028.1.0 releases. No other changes need to be made.
>
> The reason for the above changes is to make realtime-trains-py easier to understand and maintain. With only 3 complexities, bugs can be identified much faster and releases can come out sooner.

### Code Changes:

- **New features**
  - Added automated tests
  - Added returned data when using lookup
  - Complex mode now returns file names instead of printing them
  - Updated complexities
  - Updated `lookup`

- Code Enhancements
  - Added `requests.py` to handle all API requests in one place
  - Rewritten file handling
  - Rewritten `lookup()`
  - Updated example code

- Error Handling
  - Removed `TooManyArguments` error

- Performance Improvements
  - None

- Refactoring
  - Added `LookupData` data class for holding Lookup Data
  - Condensed some code into functions
  - Improved consistency across the same complexity
  - Minor internal changes to `lookup()`
  - Removed unused imports
  - Reordered functions and other things to be in alphabetical order
  - Updated complexities
  - Updated protection for methods and variables within classes

### Wiki Changes:

- Minor changes to wording across the wiki
- Moved release notes into 2 pages (separate 2025 and 2026 releases)
- Updated documentation to reflect changes in this update
  - Complexity changes
  - Error changes
  - Example code
  - `lookup` documentation

### Other Changes:

- None

## Bugs

- Please report any bugs by creating an issue

### Fixes:

- None

### Awaiting Allocation:

- None

## What's Changed

**Full Changelog**: https://github.com/anonymous44401/realtime-trains-py/compare/v2027.2.1...v2027.2.2

## New Contributors

- @Bobtheaviator made their first contribution in https://github.com/anonymous44401/realtime-trains-py/pull/29
- @Bobtheaviator made a contribution in https://github.com/anonymous44401/realtime-trains-py/pull/30

## Other associated releases

<!-- - [Version 2027.2.2](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.2) -->
<!-- - [Version 2027.2.2 [RELEASE CANDIDATE 1]](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.2-rc.1) -->

- [Version 2027.2.2 [BETA 2]](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.2-beta.2)
- [Version 2027.2.2 [BETA 1]](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.2-beta.1)

## Changes to Code

Here we'll show where code implementation have changed and how to work around changes. Full documentation will be updated when the full, stable release is out.

## Beta Versions

From version 2027.2.1, the `_VERSION` has been added to allow you to get the current version of `realtime-trains-py`, which you can use when reporting issues or asking for help.

```python
from realtime-trains-py import RealtimeTrainsPy

rtt = RealtimeTrainsPy(
    request_token = "<YOUR_TOKEN>"
)

print(rtt._VERSION)
```

Example version and breakdown of build number

```
#                 Beta version (2)
#                       v
2027.2.2b2 [BETA] (B272221)
#                   ^^^^ ^
#    version (2027.2.2)  |
#                        |
#                   beta build (1) -- build 9 is the release on Test PyPi
#                                     other builds are changes after commits
#

```

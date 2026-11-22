# Contents

[2026 Releases](https://github.com/anonymous44401/realtime-trains-py/wiki/2026-Releases)

[2025 Releases](https://github.com/anonymous44401/realtime-trains-py/wiki/2025-Releases)

[BETA Releases](https://github.com/anonymous44401/realtime-trains-py/wiki/Beta-Releases)

---

# Latest Release - Version 2027.2.1

## Release Notes

**Version 2027.2.1** (Launched 17/11/2026 for all modes).

This release fixed a bug causing `get_departures` to fail when certain date or time parameters were provided.

Check out the [source code](https://github.com/anonymous44401/realtime-trains-py/tree/v2027.2.1) for this release.

### Code Changes:

- **New features**
  - Added `_VERSION`
  - Display colour changes to `watch_service` (and async):
    - Early stops are shown in cyan
    - On time stops are shown in green
    - Stops 1-9 min late are shown in yellow
    - Stops 10-19 min late are shown in purple
    - Stops 20+ min late or cancelled are shown in red

- Code Enhancements
  - Moved UID validation for `watch_service` (and async) to before messages are displayed on the board
  - Updated examples

- Error Handling
  - None

- Performance Improvements
  - None

- Refactoring
  - Added a `lookup()` tip to the `InvalidTIPLOCProvided` error
  - Minor code removals
  - Minor formatting changes in `utilities.py`
  - Rewritten date/time validation for `get_departures`
  - Services with an unknown number of coaches no longer show as `0` on departure boards; they now show nothing
  - Services with a known number of coaches now say `{operator} service formed of {coaches} coaches` (preceding word `A` was dropped)
  - Updated and added some comments

### Wiki Changes:

- Updated documentation for `get_departures` to reflect changes to dates/times

### Other Changes:

- None

## Bugs

- Please report any bugs by creating an issue

### Fixes:

- (#27) Fixed a bug causing `get_departures` to fail if certain date/time parameters weren't provided
- Fixed a bug causing `watch_service` (and async) to show a platform descriptor (`P `) when no platform was actually given

### Awaiting Allocation:

- None

## What's Changed

**Full Changelog**: https://github.com/anonymous44401/realtime-trains-py/compare/v2027.2.0...v2027.2.1

## Other associated releases

- [Version 2027.2.1](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.1)
- [Version 2027.2.1 [RELEASE CANDIDATE 1]](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.1-rc.1)
- [Version 2027.2.1 [BETA 1]](https://github.com/anonymous44401/realtime-trains-py/releases/tag/v2027.2.1-beta.1)

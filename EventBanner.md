[[images/steamevent.png]]

This skin displays a marquee of the most recent update log of a catalog of *Steam* games.

## Components & Behaviors
- luascripts:
  - eventbanner.lua
- (1000 ms) Update Value: Requires 1-second cycle to tick the marquee
- Downloads and caches data from the internet

## Context Menu Options
- [[Edit Database|JSONSettings]]
- Force Update
  - Clears local cache files to force the Skin to redownload resources.
- Enable/Disable Animations
- Enable/Disable Quicklaunch
  - Changes the Double Left-Click behavior of the skin.

| Name        | Type      | Example   | Notes                                    |
| ----------- | --------- | --------- | ---------------------------------------- |
| `id`        | `number`  | `440`     | A valid ID is always a positive integer. |

## Mouse Actions
- **Double Left-Clicking the Banner**: Opens the News page in the *Steam* client. With Quicklaunch enabled, it will instead launch the game.
- **Double Left-Clicking the Update Title**: Opens the News page in the *Steam* client. Only present when Quicklaunch is enabled.
- **Right-Clicking the Banner**: Iterates to the next entry in the database.
- **Hovering over the Banner**: Disables animations temporarily. Is ineffective if the user has 1 or less entries, or if animations are disabled.

## Details
### EVENT!
The **Event!** header will only display itself if the *Steam* update is less than 10 days old.
### Region Locks Still Apply
If a game is inaccessible due to georestrictions, this skin will fail to fetch data. VPNs can help circumvent this issue, but if the VPN is inactive at the time of data fetching, the skin will freeze up.
### 15's the Limit
This skin enforces an active database limit of 15 active entries at a time. This limit is arbitrary, and is only 15 because the other entry-limited Skins are 15 as well; you can manually go into `eventbanner.ini` and change the `Limit` variable to whatever limit you like. A large number of entries, however, will make it extremely painful to navigate between games.
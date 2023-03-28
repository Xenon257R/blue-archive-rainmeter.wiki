[[images/currency.png]]

This skin displays the avaliable storage space of your system.

## Components & Behaviors
- luascripts:
  - drivereader.lua

## Mouse Actions
- **Left-Clicking the Tray**: Iterates to the next drive, looping back at the end. Cycles through drives `A:\` to `Z:\` with `C:\` as the starting drive.

## Details
### - Identifying the Drive
The currency icon displays the currently measured drive. By default, it should show `[C:]`; if clicking the skin seems to not change this value, it is probably the only drive you have plugged in.
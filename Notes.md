[[images/notes.png]]

This skin is a mini-hub for various small options.

## Components & Behaviors
- @includes:
  - musicplayer.inc
- (500 ms) Update Value: Uses a half-second cycle to display media information
- (1) AlwaysOnTop Value: Will persist over all other skins and windows applications
- (50%, 50%) Anchor Point
- (0) KeepOnScreen Value: Is not constrained by the desktop screen
  - The top of the desktop still restricts out-of-bounds placement as *Rainmeter* skins are techincally windows, and as such the OS will not "risk" hiding the top frame that houses the exit button.
- Does not respond to ToggleSwitch
- **Save Position** is disabled (it will always be loaded in the same position)

## Context Menu Options
- Change Global Scalar
- Use Resource Monitor Option
  - Changes the first option to be a shortcut to Resource Monitor. This is the default setting.
- Use Win 10 Personalize Option
  - Changes the first option to be a shortcut to **Windows 10** Personalization.
- Use Wallpaper Engine Option
  - Changes the first option to be a shortcut to **Wallpaper Engine** on *Steam*.
    - Will open the store page if you do not own the app.
    - Will prompt an installation if you have it in your library but do not have it installed.

## Mouse Actions
- **Left-Clicking the Icons**: Takes the appropriate icon action. Going left to right:
  - **[Varying]**: Opens the appropriate action according to the active Context Menu setting.
  - **Rainmeter**: Opens the *Rainmeter* client.
  - **Style Settings**: Opens the Style Settings UI.
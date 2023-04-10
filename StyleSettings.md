[[images/stylesettings.png]]

This UI skin helps modifying the color and styles of the entire suite.

### Applying Changes
This UI saves and applies all changes only after manually telling the skin to do so. Caution is advised in determining whether you wish to save your changes before closing the skin.

An alert will be written in the dialog box when you attempt to apply style changes before saving them due to *Rainmeter* refreshing everything, including the editor itself. 

# Fields
### Apply Changes
This button tells the skin apply the currently selected style. If there are unsaved changes, the skin will alert you up to 5 times before following through with the action, discarding said unsaved changes.

### Section Select
This area refers to the mini-suite located at the top right section of the skin. It allows you to select the respective section whose color loadout you would like to edit. There are 6 selectable elements as follows:

1. Header
2. Visualizer
3. Tray App
4. Secondaries
5. Tray
6. Pop Up

### Color Select
The selection panel on the left allows you to select the specific attribute's color you wish to adjust within the selected category above, as listed here:

| Category      | Attributes                                                                            |
| ------------- | ------------------------------------------------------------------------------------- |
| `Header`      | `Banner`, `Header Text`, `Inset`, `Highlight`, `Full Highlight`                       |
| `Visualizer`  | `Primary Color`, `Fade Color`, `Shadow`                                               |
| `Tray App`    | `Top`, `Middle`, `Bottom`, `Extraneous`, `Inner Border`, `Outer Border`, `Shadow`     |
| `Secondaries` | `Charm Color`, `Charm Border`, `Stop Color`, `Stop Border`, `Off Color`, `Off Border` |
| `Tray`        | `Tray`, `Shadow`, `Text`                                                              |
| `Pop Up`      | `Background`, `Text`, `Highlighted Text`                                              |

### Edit Presets
This section allows you to select and load saved presets. If there are many presets, you may navigate the menu by scrolling with the mousewhell or using the arrow keys to the right. You may also rename a preset using the header box at the top after a preset has been selected. It also comes with a few tools located at the bottom. Going from left to right, it is the `Eyedropper Tool`, `Save All Changes`, `Add New Preset` and `Remove Selected Preset`, all doing exactly what their name desribes.

### Change Color
The bottommost area of the Color Settings panel is where you can adjust the color. You may change it using the HSV 2D representation panel on the left, or manipulate the number values directly using the panel on the right. The RGB values are at maximum `255,255,255`, HSV `255,100,100` and Alpha `255` and hex `FFFFFF` (case insensitive). All values are at minimum 0.

### Style Settings
This section refers to additional settings that does not pertain to the suite's colors. The attributes are as follows:

| Name             | Constraint                             | Description                                                                                         | 
| ---------------- | -------------------------------------- | --------------------------------------------------------------------------------------------------- |
| `Primary Font`   | None                                   | The main font the suite will use. 3rd party fonts will require installation.                        |
| `Secondary Font` | None                                   | The secondary font the suite will use. 3rd party fonts will require installation.                   |
| `Pop Up Edge`    | `Round`, `Triangle` or `Square`        | The type of edge used by certain skins such as most pop-ups and [[YouTubeBubble]].                  |
| `Skew`           | `-20-20`                               | The skew amount (in degrees) applied to most skins - primarily trays.                               |
| `Roundness`      | `0-20`                                 | The edge roundness used by most skins - primarily trays.                                            |
| `Shadow Angle`   | `0-360`                                | The angle in which shadows will be cast. A value of `0` will put the shadow right undeneath.        |

Bad values will autmoatically be clamped to be within the constraints.

### Fonts Folder
The folder icon serves as a shortcut to the `@Resources\Fonts` directory in which you can place 3rd party fonts for use.

### Export/Import
The buttons to the right of the Style Settings header are, from left to right, `Export` and `Import` buttons. Clicking `Export` will convert the currently selected style settings to a string and place it in your clipboard. Pressing `Import` will open up a dialog box in which you can paste in said strings for use.

### SFX Mute
This button allows you to mute all sound effects made by the Suite. The entire suite must be refreshed to apply the changes properly.
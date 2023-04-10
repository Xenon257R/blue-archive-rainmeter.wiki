[[images/list/raidlist.png]]

The Rin Raid List is best used as a game catalog/launcher hub.

## Context Menu Options
- [[Edit Database|JSONSettings]]

| Name          | Type      | Example                   | Notes                                                                                                    |
| ------------- | --------- | ------------------------- | -------------------------------------------------------------------------------------------------------- |
| `subtext`     | `string`  | `1 more game.`            | This parameter is purely decorative, and can be left empty safely.                                       |
| `image`       | `string`  | `sakuna.png`              | The root directory of the images is located in `@Resources\assets\gamebanners`.                          |
| `launch_text` | `string`  | `Raid`                    | This parameter is purely decorative. If left empty, defaults to `Open`.                                  |
| `execution`   | `string`  | `"steam://run/570"`       | The syntax is the same as one *Rainmeter* bang without the enclosing brackets.                           |

## Mouse Actions
- **Left-clicking the Launch Button**: Execute the programmed function/game shortcut. If the element is disabled, the button will do nothing.
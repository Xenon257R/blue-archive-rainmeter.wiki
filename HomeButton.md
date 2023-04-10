[[images/homebutton.png]]

This skin is a small button that returns the user to the Main Hub layout.

## Context Menu Options
- [[Edit Database|JSONSettings]]
- Enable/Disable Loadscreen
  - Chooses whether or not to use `#LSCR#` before transitioning to the Main Hub layout.

| Name        | Type      | Example                     | Notes                                                           |
| ----------- | --------- | --------------------------- | --------------------------------------------------------------- |
| `skin`      | `string`  | `BlueArchive\PrimaryBanner` | Forward slashes (`/`) will not work.                            |
| `variant`   | `string`  | `weatherbanner`             | Do not append `.ini` or `.inc`.                                 |
| `main_only` | `boolean` | `true`                      | Defines whether or not the skin is only active in the Main Hub. |

## Mouse Actions
- **Left-clicking the Button**: Returns the user to the Main Hub.
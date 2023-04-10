[[images/list/shoplist.png]]

The Sora Shop List is a 5x[n] grid of "shop items", all of which can be browser bookmarks, directory shortcuts or other similar things. If left blank, it will default to peroro.png.

## Context Menu Options
- [[Edit Database|JSONSettings]]

| Name          | Type      | Example                    | Notes                                                                                                    |
| ------------- | --------- | -------------------------- | -------------------------------------------------------------------------------------------------------- |
| `image`       | `string`  | `item.png`                 | The root directory of the images is located in `@Resources\assets\shopitems`.                            |
| `launch_cost` | `string`  | `1,000`                    | This parameter is purely decorative. If left empty, defaults to `100`.                                   |
| `path`        | `string`  | `"https://www.google.com"` | The syntax is the same as one *Rainmeter* bang without the enclosing brackets.                           |

## Mouse Actions
- **Left-clicking an "Open" Button**: Opens the assigned filepath.
- **Left-clicking the Item or its Little Top-Left Square**: Adds the item to a Mass Launch queue. If already in the queue, it will instead be removed from it.
- **Left-clicking "Deselect All"**: Empties all items from the queue.
- **Left-clicking "Open Selected"**: Launch all items in queue, if any.
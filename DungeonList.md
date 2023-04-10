[[images/list/dungeonlist.png]]

The Momoka Dungeon List is a search engine catalog. Any website that supports searching from a URL string can be put here.

## Context Menu Options
- [[Edit Database|JSONSettings]]

| Name          | Type      | Example                                              | Notes                                                                            |
| ------------- | --------- | ---------------------------------------------------- | -------------------------------------------------------------------------------- |
| `description` | `string`  | `Find standard results.`                             |                                                                                  |
| `image`       | `string`  | `wikipedia.png`                                      | The root directory of the images is located in `@Resources\assets\searchicons`.  |
| `base_url`    | `string`  | `https:\/\/www.youtube.com\/results?search_query=%x` | The substring `%x` is replaced by the user's search query.                       |

## Mouse Actions
- **Left-clicking the Search Ribbon**: Opens up a dialog box in which you can enter your search query. Pressing enter will start the search in your default browser.
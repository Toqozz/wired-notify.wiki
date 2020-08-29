# Shortcuts
The `shortcuts` property lets you set some shortcuts for predefined actions on notifications.  These are just mouse shortcuts for now, since I'm not sure how/if I want to do keyboard shortcuts for now.

Since they're just mouse buttons, all these shortcuts are `int`s, described by the following:
| Mouse Button | Corresponding Int |
| :---         | :---              |
| Left Mouse   | `1`               |
| Right Mouse  | `2`               |
| Middle Mouse | `3`               |
| Other        | Not sure, but my side buttons are `7` and `8`. |

## Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `notification_close` | `int` | Closes the selected notification. | `notification_close: 1` |
| `notification_closeall` | `int` | Closes all current notifications. | `notification_closeall: 3` |
| `notification_pause` | `int` | Pauses the selected notification. | `notification_pause: 2` |
| `notification_url` | `int` | Searches for a URL in the notification body, and opens it in the default browser if one is found. | `notification_url: 8` |

TODO: example
# Shortcuts
The `shortcuts` property lets you set some shortcuts for predefined actions on notifications.  These are just mouse shortcuts for now, since I'm not sure how/if I want to do keyboard shortcuts for now.

Since they're just mouse buttons, all these shortcuts are `int`s, described by the following:
| Mouse Button | Corresponding Int |
| :---         | :---              |
| Left Mouse   | `1`               |
| Right Mouse  | `2`               |
| Middle Mouse | `3`               |
| Other        | Not sure, but my side buttons are `7` and `8`. |

## Properties (all optional)
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `notification_close` | `int` | Closes the selected notification. | `notification_close: 1` |
| `notification_closeall` | `int` | Closes all current notifications. | `notification_closeall: 3` |
| `notification_pause` | `int` | Pauses the selected notification. | `notification_pause: 2` |
| `notification_url` | `int` | Searches for a URL in the notification body, and opens it in the default browser if one is found. | `notification_url: 8` |
| `notification_action1` | `int` | Triggers the default action for the notification. | `notification_action1: 1` |
| `notification_action2` | `int` | Triggers the second action (if any) for the notification. | `notification_action2: 2` |
| `notification_action3` | `int` | Triggers the third action (if any) for the notification. | `notification_action3: 3` |
| `notification_action4` | `int` | Triggers the fourth action (if any) for the notification. | `notification_action4: 8` |

### Note on Action Ordering
The order of actions is set by the notification sender and so is totally arbitrary.  The only guarantee is that the default (`notification_action1`) will always be the *primary* action.

The vast majority of notifications do not have any actions besides the default, so this is mainly here to support edge cases.
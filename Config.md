# Configuration

## File
Wired doesn't create a config for you.  If a config isn't found, Wired will use the default config, which can be found [in the root of the repository](https://github.com/Toqozz/wired-notify/blob/master/wired.ron).

Wired looks for a config file in the following locations:

1. `$XDG_CONFIG_HOME/wired/wired.ron`
2. `$XDG_CONFIG_HOME/wired.ron`
3. `$HOME/.config/wired/wired.ron`
4. `$HOME/wired.ron`

## Required Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `max_notifications` | `int` | Maximum number of notifications shown at any one time.  A value of `0` means there is no limit. | `max_notifications: 0` |
| `timeout` | `int` | The default timeout, in milliseconds, for notifications that don't have an initial timeout set.  1000ms = 1s. | `timeout: 10000` |
| `poll_interval` | `int` | The update rate, in milliseconds.  This decides how often notifications update, including how often they redraw (if required).  16ms ~= 60hz | `poll_interval: 16` |
| `shortcuts` | `ShortcutsConfig` | Configuration for preset shortcuts.  See [the shortcuts config page](https://github.com/Toqozz/wired-notify/wiki/Shortcuts) for more information. | See [shortcuts page](https://github.com/Toqozz/wired-notify/wiki/Shortcuts). |

## Optional Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `history_length` | 'int` | How many notifications are kept in history.<br>Each notification is roughly 256 bytes (excluding buffers), so do the math there.<br> <sup>*Default: `10`*</sup> | `history_length: 10` |
| `replacing_enabled` | `bool` | Enable/disable replacement functionality.<br>If this is disabled, replacement requests will just send a new notification.<br>E.g., with `replacing_enabled: true`, Pidgin will only show the latest message from each contact, instead of sending a new one for each message.<br> <sup>*Default: `true`*</sup> | `replacing_enabled: true` |
| `replacing_resets_timeout` | `bool` | Whether a notification should reset its timeout when it is replaced.<br>No effect if `replacing_enabled` is `false`.<br> <sup>*Default: `false`*</sup> | `replacing_resets_timeout: false` |
| `closing_enabled` | `bool` | Enable/disable closing functionality.<br>You can still close notifications yourself, apps just can't do it for you.<br> <sup>*Default: `true`*</sup> | `closing_enabled: true` |
| `idle_threshold` | `int` | Wired will pause notifications if you are idle (no mouse or keyboard input) for longer than `idle_threshold` seconds.<br>Notifications are not automatically unpaused on wake, and will need to be manually cleared.<br> <sup>*Default: `None` (disabled)*</sup> | `idle_threshold: 3600` |
| `notifications_spawn_paused` | `bool` | Notifications will spawn paused, and have to be manually unpaused or cleared by the user, unless `unpause_on_input` is also set. | `notifications_spawn_paused: false` |
| `unpause_on_input` | `bool` | Unpause  notifications when we receive any input after being idle for longer than 1 second.  Note that no distinction is made between manually paused notifications and idle paused/spawned notifications. | `unpause_on_input: false` |
| `focus_follows` | `FollowMode` | When a `NotificationBlock` has monitor: -1 (i.e. should follow active monitor, then what input should we use to determine the active monitor? | `focus_follows: Mouse`<br> `focus_follows: Window` |
| `print_to_file` | `string` | Enable printing notification data to a file, which can be useful for scripting purposes.  The data is written as JSON.<br> <sup>*Default: `None` (disabled)*</sup> | `print_to_file: "/tmp/wired.log"` |
| `min_window_width` | `int` | Minimum window width.  This and `min_window_height` are used to create the base rect that the notification grows within.<br>The notification window will never be smaller than this.<br>A value of 1 means that the window will generally always resize with the notification, unless you have a 1x1 pixel notification.<BR> <sup>*Default: `1`*</sup> | `min_window_width: 1` |
| `min_window_height` | `int` | Minimum window height (see above).<BR> <sup>*Default: `1`*</sup> | `min_window_height: 1` |
| `debug` | `bool` | Enable/disable debug rendering.<BR> <sup>*Default: `false`*</sup> | `debug: false` |
| `debug_color` | `Color` | Primary color for debug rectangles.<br> <sup>*Default: `Color(r: 0.0, g: 1.0, b: 0.0, a: 1.0)`*</sup> | `debug_color: Color(r: 0.0, g: 1.0, b: 0.0, a: 1.0)` |
| `debug_color_alt` | `Color` | Secondary color for debug rectangles.<br> <sup>*Default: `Color(r: 1.0, g: 0.0, b: 0.0, a: 1.0)`*</sup> | `debug_color_alt: Color(r: 1.0, g: 0.0, b: 0.0, a: 1.0)` |
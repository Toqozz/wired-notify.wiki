# ButtonBlock
This block is used provide a clickable button that performs some action (more actions coming soon -- submit an issue if you have an idea).

## Required Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `padding` | `Padding` | Padding around the block, which is applied **before** hooking. | `padding: Padding(left: 7.0, right: 7.0, top: 7.0, bottom: 7.0` |
| `action` | `Action` | The type of action that this button should trigger.  `DefaultAction` will trigger the primary notification action (same as the [`notification_action1`](https://github.com/Toqozz/wired-notify/wiki/Shortcuts) mouse shortcut).<br>  <sup>*Note: `OtherAction(int)` counts from 0, and excludes the default action.  So `OtherAction(0)` would be the first action not including the default one (if it exists).*</sup> | `action: DefaultAction`<br>`action: OtherAction(0)` |
| `text` | `string` | Text to display in this text block.  `%a` will be substituted with the action text, `%s` with the summary text, `%b` with the body text, `%n` with the name of the application, and `%t(<format>)` with the time the Wired saw the notification.<br>  <sup>*Supports [Pango Markup](https://developer.gnome.org/pango/stable/pango-Markup.html)*<br>*See [chrono documentation](https://docs.rs/chrono/0.4.19/chrono/format/strftime/index.html) for time format string details.*</sup> | `text: "%a"`|
| `font` | `string` | Font description string for the desired font, in the format of `"[FAMILY-LIST] [STYLE-OPTIONS] [SIZE] [VARIATIONS]"`.<br>  <sup>*For more information on font descriptions, see [pango documentation](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-from-string).*<br> *> To find a font family's name, try `fc-list` in a terminal.*</sup> | `font: "Arial Bold 10"` |
| `border_width` | `float` | The width in pixels of the border around the button. | `border_width: 3.0` |
| `border_rounding` | `float` | Rounding of the border, where `0.0` is no rounding and higher values are progressively more rounded. | `border_rounding: 3.0` |
| `text_color` | `Color` | Text color. | `color: Color(hex: "#ebdbb2")` |
| `border_color` | `Color` | Border color. | `color: Color(hex: "#ebdbb2")` |
| `background_color` | `Color` | Background color. | `background_color: Color(hex: "#282828")` |
| `dimensions` | `Dimensions` | Desired text dimensions.  This means minimum and maximum width and height of the block (in pixels).<br>  <sup> *See [`TextBlock`](https://github.com/Toqozz/wired-notify/wiki/TextBlock#dimensions-behavior) for notes on this behavior.*</sup> | `dimensions: (width: (min: 0, max: 150), height: (min: 0, max: 0))` |

## Optional Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `text_color_hovered` | `Color` | The text color that should be used while the mouse is hovered over this block.<br>  <sup>*Default: use `text_color`*</sup> | `text_color_hovered: Color(hex: "#fbf1c7")` |
| `border_color_hovered` | `Color` | The border color that should be used while the mouse is hovered over this block.<br>  <sup>*Default: use `border_color`*</sup> | `border_color_hovered: Color(hex: "#fbf1c7")` |
| `background_color_hovered` | `Color` | The background color that should be used while the mouse is hovered over this block.<br>  <sup>*Default: use `background_color`*</sup> | `background_color_hovered: Color(hex: "#fbf1c7")` |
| `ellipsize` | `EllipsizeMode` | Determines which part of the string should be trimmed when it exceeds its maximum width.<br>  Either `Start`, `Middle`, `End`, or `None`.<br>  <sup>*Default: `Middle`*</sup> | `ellipsize: Middle` |
| `render_when_empty` | `bool` | If this is set to false and no text is present, rendering the block will be skipped entirely.  Set this to `true` if you want to maintain padding, even when the block is empty.<br> <sup>*Default: `false`*</sup> | `render_when_empty: false` |
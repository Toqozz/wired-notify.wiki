# TextBlock
This block is used to display text.

## Required Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `padding` | `Padding` | Padding around the block, which is applied **before** hooking. | `padding: Padding(left: 7.0, right: 7.0, top: 7.0, bottom: 7.0` |
| `text` | `string` | Text to display in this text block.  `%s` will be substituted with the summary text, `%b` with the body text, `%n` with the name of the application, and `%t(<format>)` with the time the Wired saw the notification.<br>  <sup>*Supports [Pango Markup](https://developer.gnome.org/pango/stable/pango-Markup.html)*<br>*See [chrono documentation](https://docs.rs/chrono/0.4.19/chrono/format/strftime/index.html) for time format string details.*</sup> | `text: "%s"`<br>`text: "%t(%H:%M %P)"` |
| `font` | `string` | Font description string for the desired font, in the format of `"[FAMILY-LIST] [STYLE-OPTIONS] [SIZE] [VARIATIONS]"`.<br>  <sup>*For more information on font descriptions, see [pango documentation](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-from-string).*<br> *> To find a font family's name, try `fc-list` in a terminal.*</sup> | `font: "Arial Bold 10"` |
| `color` | `Color` | Text color. | `color: Color(hex: "#ebdbb2")` |
| `dimensions` | `Dimensions` | Desired text dimensions.  This means minimum and maximum width and height of the block (in pixels).<br> <sup> *See notes below for more information on this behavior.*</sup> | `dimensions: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |

## Optional Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `color_hovered` | `Color` | The text color that should be used while the mouse is hovered over this block.<br>  <sup>*Default: use `color`*</sup> | `color_hovered: Color(hex: "#fbf1c7")` |
| `dimensions_image_hint` | `Dimensions` | Desired text dimensions when an image type of hint present.<br>  <sup>*Default: use `dimensions`*</sup> | `dimensions_image_hint: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `dimensions_image_app` | `Dimensions` | Desired text dimensions when an image type of app is present.<br>  <sup>*Default: use `dimensions`*</sup> | `dimensions_image_app: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `dimensions_image_both` | `Dimensions` | Desired text dimensions when both app image and hint image is present.<br>  <sup>*Default: use `dimensions`*</sup> | `dimensions_image_both: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `ellipsize` | `EllipsizeMode` | Determines which part of the string should be trimmed when it exceeds its maximum width.<br>  Either `Start`, `Middle`, `End`, or `None`.<br>  <sup>*Default: `Middle`*</sup> | `ellipsize: Middle` |
| `render_when_empty` | `bool` | If this is set to false and no text is present, rendering the block will be skipped entirely.  Set this to `true` if you want to maintain padding, even when the block is empty.<br> <sup>*Default: `false`*</sup> | `render_when_empty: false` |

## Additional Information
### Dimensions Behavior
The way the minimum and maximum width and height of text blocks work is a bit unintuitive; sorry about that.

The `max` fields are actually passed directly to Pango's [`layout_set_width()`](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#pango-layout-set-width) and [`layout_set_height()`](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#pango-layout-set-height) functions.  Their documentation explains the behavior in much more detail than I can here, but the cheat sheet is this:
- A positive max width means that the text will be truncated to that pixel length.  Note that this truncation isn't always pixel exact; if you want a precisely sized text block, set `min` and `max` to the same value.
- A max width of `-1` means that the text will not be truncated or wrapped at all.  This can produce some pretty long notifications.
- A positive max height ultimately decides how many lines should be shown.  At least one line is always shown.
- A negative max height does paragraph related stuff -- you probably don't want this for notifications.

The `min` fields primarily exist to allow for precisely sized text block, and to give some more visual control.  For instance, you may want to set a min width so that particularly short notifications don't look ugly.

---

![TextBlock negative max width](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/text_block_max_width_neg.png)<br>
`ellipsize: Middle, dimensions: (width: min: 50, max: -1), height: (min: 0, max: 0))`

![TextBlock ellipsize none](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/text_block_ellipsize_none.png)<br>
`ellipsize: None, dimensions: (width: (min: 50, max: 150), height: (min: 0, max: 0))`

Notice that the `height` property is overridden here because we're using `ellipsize: None`.

![TextBlock ellipsize start](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/text_block_ellipsize_start.png)<br>
`ellipsize: Start, dimensions: <as above>`

![TextBlock ellipsize middle](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/text_block_ellipsize_middle.png)<br>
`ellipsize: Middle, dimensions: <as above>`

![TextBlock ellipsize end](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/text_block_ellipsize_end.png)<br>
`ellipsize: End, dimensions: <as above>`
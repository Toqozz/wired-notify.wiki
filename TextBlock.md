# TextBlock
This block is used to display text.

## Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `padding` | `Padding` | Padding around the block, which is applied **before** hooking. | `padding: Padding(left: 7.0, right: 7.0, top: 7.0, bottom: 7.0` |
| `text` | `string` | Text to display in this text block.  `%s` will be substituted with the summary text, and `%b` with the body text. | `text: "%s"` |
| `font` | `string` | Font description string for the desired font, in the format of `"[FAMILY-LIST] [STYLE-OPTIONS] [SIZE] [VARIATIONS]"`.<br>  For more information on font descriptions, see [pango documentation](https://developer.gnome.org/pango/stable/pango-Fonts.html#pango-font-description-from-string).<br>  > *To find a font family's name, try `fc-list` in a terminal.* | `font: Arial Bold 10` |
| `color` | `Color` | Text color. | `color: Color(r: 1.0, g: 1.0, b: 1.0, a: 1.0)` |
| `dimensions` | `Dimensions` | Desired text dimensions.  This means minimum and maximum width and height of the block (in pixels).<br> > *See notes below for more information on this behavior.* | `dimensions: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `dimensions_image_hint` | `Dimensions` | Optional: desired text dimensions when an image type of hint present. | `dimensions_image_hint: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `dimensions_image_app` | `Dimensions` | Optional: desired text dimensions when an image type of app is present. | `dimensions_image_app: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |
| `dimensions_image_both` | `Dimensions` | Optional: desired text dimensions when both app image and an image type of app is present. | `dimensions_image_both: (width: (min: 50, max: 150), height: (min: 0, max: 0))` |

## Additional Information
### Dimensions Behavior
The way the minimum and maximum width and height of text blocks work is a bit unintuitive; sorry about that.

The `max` fields are actually passed directly to Pango's [`layout_set_width()`](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#pango-layout-set-width) and [`layout_set_height()`](https://developer.gnome.org/pango/stable/pango-Layout-Objects.html#pango-layout-set-height) functions.  Their documentation explains the behavior in much more detail than I can here, but the cheat sheet is this:
- A positive max width means that the text will be truncated to that pixel length.  Note that this truncation isn't always pixel exact; if you want a precisely sized text block, set `min` and `max` to the same value.
- A max width of `-1` means that the text will not be truncated or wrapped at all.  This can produce some pretty long notifications.
- A positive max height ultimately decides how many lines should be shown.  At least one line is always shown.
- A negative max height does paragraph related stuff -- you probably don't want this for notifications.

The `min` fields primarily exist to allow for precisely sized text block, and to give some more visual control.  For instance, you may want to set a min width so that particularly short notifications don't look stupid.

**TODO: image of this**

**TODO: images of options**


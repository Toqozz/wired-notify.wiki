# ImageBlock
This block shows images in notification data, like album artwork and stuff like that.

| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `image_type` | `ImageType` | The type of image that this block should display, either `App` or `Hint`.  `Hint` images usually show things such as album artwork and display pictures, while `App` images are usually for app icons or user defined images. | `image_type: Hint` |
| `padding` | `Padding` | Padding around the block, which is applied **before** hooking. | `padding: Padding(left: 7.0, right: 7.0, top: 7.0, bottom: 7.0)` |
| `rounding` | `float` | Rounding of the corners of the image. | `rounding: 3.0` |
| `scale_width` | `int` | The image width will be scaled to this size (in pixels). | `scale_width: 64` |
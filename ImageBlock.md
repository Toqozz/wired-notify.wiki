# ImageBlock
This block shows images in notification data, like album artwork and stuff like that.

## Required Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `image_type` | `ImageType` | The type of image that this block should display, either `App` or `Hint`.  `Hint` images usually show things such as album artwork and display pictures, while `App` images are usually for app icons or user defined images. | `image_type: Hint` |
| `padding` | `Padding` | Padding around the block, which is applied **before** hooking. | `padding: Padding(left: 7.0, right: 7.0, top: 7.0, bottom: 7.0)` |
| `rounding` | `float` | Rounding of the corners of the image. | `rounding: 3.0` |
| `scale_width` | `int` | If an image exists, its width will be scaled to this size (in pixels). | `scale_width: 64` |
| `scale_height` | `int` | If an image exists, its height will be scaled to this size (in pixels). | `scale_height: 64` |
| `filter_mode` | `FilterMode` | The scaling algorithm used when resizing images.  Either `Nearest`, `Triangle`, `CatmullRom`, `Gaussian` or `Lanczos3`.<br> <sup>*See [here](https://docs.rs/image/0.23.3/image/imageops/enum.FilterType.html) for a comparison of the different filter modes.*</sup> | `filter_mode: Triangle` |

## Optional Properties
| Name | Type | Description | Example |
| :--- | :--- | :---        | :---    |
| `min_width` | `int` | If no image exists, this width will be used.<br>  <sup>*Default: `0`*</sup> | `min_width: 0` |
| `min_height` | `int` | If no image exists, this height will be used.<br> <sup>*Default: `0`*</sup> | `min_height: 0` |

TODO: image of imageblock.
# Blocks
Most wired configuration works in terms of blocks.  Each notification is comprised of a tree structure of blocks, where each block represents a visual part of the notification.

Each block has 6 properties, 5 of which are mandatory:

### Mandatory
| Property | Description |
| -------- | ----------- |
| `name`   | A user defined name. |
| `parent` | The name of the block that should be this block's parent. |
| `hook`   | Represents where this block should be joined to the parent block.<br>`parent_anchor`: Where to attach on the parent (`TL, MT, TR, MR, BR, MB, BL, ML`).<br>`self_anchor`: Where to attach on this block (`TL, MT, TR, MR, BR, MB, BL, ML`). |
| `offset` | An x, y offset applied to the block position post-hook. |
| `params` | Decides which type of block this should be.  See the sidebar for block types. |

### Optional
| Property | Description |
| -------- | ----------- |
| `render_criteria` | A criteria for when this block should be drawn.<br>A block will draw if ***at least one*** of the criteria matches, or if `render_criteria` is empty.<br>See [below](https://github.com/Toqozz/wired-notify/wiki/Blocks#render-criteria-and-render-anti-criteria) for more information. |
| `render_anti_criteria` | A criteria for when this block should **not** be drawn.<br>A block will **not** draw if ***at least one*** of the criteria matches.<br>See [below](https://github.com/Toqozz/wired-notify/wiki/Blocks#render-criteria-and-render-anti-criteria) for more information. |

A basic layout configuration could consist of as little as 3 blocks:
- A `NotificationBlock`, the base block for all notifications, which configures properties such as the notification background and its position.
- Two `TextBlock`s: one for the summary text and one for the body text.
```rust
layout_blocks: [
    // Base block -- all layouts must have this.
    (
        name: "root",
        parent: "",
        hook: Hook(parent_anchor: TL, self_anchor: TL),
        offset: Vec2(x: 7.0, y: 7.0),
        params: NotificationBlock(( ... )),
    ),

    // Summary block.
    (
        name: "summary",
        parent: "root",
        hook: Hook(parent_anchor: TL, self_anchor: TL),
        offset: Vec2(x: 0.0, y: 0.0),
        params: TextBlock((
            text: "%s",
            ...
        )),
    ),

    // Body block.
    (
        name: "body",
        parent: "summary",
        hook: Hook(parent_anchor: MR, self_anchor: ML),
        offset: Vec2(x: 0.0, y: 0.0),
        params: TextBlock((
            text: "%b",
            ...
        ))
    ),
]
```

![basic layout](https://raw.githubusercontent.com/Toqozz/wired-notify/master/readme_stuff/layout_basic.png)

So we have the root `NotificationBlock` which has a child `TextBlock` which has a child `TextBlock`:
- `NotificationBlock` (hooked to monitor top left)
    - `TextBlock (summary)` (hooked to `NotificationBlock` top left)
        - `TextBlock (body)` (hooked to `TextBlock` middle right)

We can position blocks pretty intuitively by just hooking things together.  This also allows us to have variable sized blocks, and most of the time, we don't even need to mess with offsets -- for spacing, most blocks have a padding setting, which does what it says.

Also note that we can use the `self_anchor` property to change which part of the block gets anchored to the `parent_anchor`.  For example, we can use `(parent_anchor: MR, self_anchor: ML)` to vertically center this block to the right of the parent.

---

### Real example, and the `debug` option

Let's take a look at a real notification with a more complete config [<sup>unabridged version here</sup>](https://gist.github.com/Toqozz/c63418250f7732d5cbf89446e3bedcfe), with the `debug` option enabled:

```rust
layout_blocks: [
    (
        name: "root",
        parent: "",
        hook: Hook(parent_anchor: TL, self_anchor: TL),
        offset: Vec2(x: 7.0, y: 7.0),
        params: NotificationBlock((
            border_width: 3.0,
            gap: Vec2(x: 0.0, y: 8.0),
            ...
        )),
    ),

    (
        name: "image",
        parent: "root",
        hook: Hook(parent_anchor: TL, self_anchor: TL),
        offset: Vec2(x: 0.0, y: 0.0),
        params: ImageBlock((
            image_type: App,
            padding: Padding(left: 20.0, right: 20.0, top: 20.0, bottom: 20.0),
            ...
        )),
    ),

    (
        name: "summary",
        parent: "image",
        hook: Hook(parent_anchor: TR, self_anchor: TL),
        offset: Vec2(x: 0.0, y: 0.0),
        params: TextBlock((
            text: "%s",
            font: "Arial 30",
            color: Color(r: 0.92157, g: 0.858824, b: 0.698039, a: 1.0),
            padding: Padding(left: 20.0, right: 20.0, top: 20.0, bottom: 20.0),
            ...
        )),
    ),

    (
        name: "body",
        parent: "summary",
        hook: Hook(parent_anchor: BL, self_anchor: TL),
        offset: Vec2(x: 10.0, y: 0.0),
        // This block is only rendered when both a Summary and a Body field exist in the notification.
        render_criteria: [Summary, Body],
        params: ScrollingTextBlock((
            text: "%b",
            font: "Arial 30",
            color: Color(r: 0.92157, g: 0.858824, b: 0.698039, a: 1.0),
            padding: Padding(left: 20, right: 20.0, top: 20.0, bottom: 20.0),
            ...
        )),
    ),
],
```
![real notify debug](https://github.com/Toqozz/wired-notify/blob/master/readme_stuff/real_notify_debug.png)

Green borders represent **padded** layout blocks, and red borders represent **unpadded** layout blocks.

The structure is as follows:
- `NotificationBlock` (hooked to monitor top left)
    - `ImageBlock` (hooked to `NotificationBlock` top left)
        - `TextBlock (summary)` (hooked to `ImageBlock` top right)
            - `TextBlock (body)` (hooked to `TextBlock (summary)` bottom left)

Having not explained `offset`, I've added one to `TextBlock (body)` just to show what that might look like.

---

### Render Criteria (and Render Anti Criteria)
Assigning a render criteria allows you to selectively choose when a block should be rendered or not.  For example, you usually don't want to render an image block if there is no image, or body text block if there is no body text.  In these cases, use `render_criteria`.

| Criteria             | When This Criteria Is Present | Example |
| -------------------- | ----------------------------- | ------- |
| `Summary`            | When the notification has some summary text (should always be true). |
| `Body`               | When the notification has some body text (not all notifications have body text). |
| `HintImage`          | When the notification has a hint image (Spotify album artwork, Discord profile picture). |
| `AppImage`           | When the notification has an app image (program icon). |
| `AppName(name)`      | When the notification app name is the same as `name`. |
| `Progress`           | When the notification has a progress hint. |
| `ActionDefault`      | When the notification has a default action. |
| `ActionOther(idx)`   | When the notification has another action of index `idx`. See [ButtonBlock](https://github.com/Toqozz/wired-notify/wiki/ButtonBlock#required-properties) for more information. |
| `And([Criteria])`    | When all of the `[Criteria]` are present. | `And([Body, AppName("Pidgin")])` |
| `Or([Criteria])`     | When at least one of the `[Criteria]` are present. | `Or([AppName("Pidgin"), AppName("Telegram")])` |

A block will render as long as ***at least one*** of the `render_criteria` criteria matches, or if there are no render criteria.

As an example, in the above demo, if we only wanted to render the image block when an app image actually existed, we would do something like the following, for that block:
```rust
...
(
    name: "image",
    parent: "root",
    hook: Hook(parent_anchor: TL, self_anchor: TL),
    offset: Vec2(x: 0.0, y: 0.0),
    render_criteria: [AppImage],    // Only render this block when an AppImage is present.
    params: ImageBlock((
        image_type: App,
        padding: Padding(left: 20.0, right: 20.0, top: 20.0, bottom: 20.0),
        ...
    )),
),
```

There is also `render_anti_criteria`, which does the opposite of `render_criteria`: it tells a block **not** to render if any of the criteria are present.  A prime use case for this is creating different layouts which draw under different conditions.  For example, a layout for when an image hint is present, and a layout for when one is not.  See [the default `wired.ron`](https://github.com/Toqozz/wired-notify/blob/master/wired.ron) for a concrete example.
# Configuration

### File
Wired doesn't create a config for you.  If a config isn't found, Wired will use the default config, which can be found [in the root of the repository](https://github.com/Toqozz/wired-notify/blob/master/wired.ron).

Wired looks for a config file in the following locations:

1. `$XDG_CONFIG_HOME/wired/wired.ron`
2. `$XDG_CONFIG_HOME/wired.ron`
3. `$HOME/.config/wired/wired.ron`
4. `$HOME/wired.ron`

### Information on Blocks
Most wired configuration works in terms of blocks.  Each notification is comprised of a tree structure of blocks, where each block represents a visual part of the notification.

A basic layout configuration could consist of as little as 3 blocks:
- A `NotificationBlock`, the base block for all notifications, which configures properties such as the notification background and its position.
- Two `TextBlock`s: one for the summary text and one for the body text.
```rust
layout_dict: [
    // Base block -- all layouts must have this.
    (
        name: "root",
        parent: "",
        hook: Hook(parent_hook: TL, self_hook: TL),
        offset: Vec2(x: 7.0, y: 7.0),
        params: NotificationBlock(( ... )),
    ),

    // Summary block.
    (
        name: "summary",
        parent: "root",
        hook: Hook(parent_hook: TL, self_hook: TL),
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
        hook: Hook(parent_hook: MR, self_hook: ML),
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
- `NotificationBlock`
    - `TextBlock`
        - `TextBlock`


#### Why do we even need `parent`->`child` relationships, and what do those `hook` and `offset` parameters do?
Let's take a look at a notification with a more complete config, shown below.
 
Making your own blocks is designed to be straightforward but flexible.  I'm hoping to merge most community blocks, so if you do something cool, make a pull request!

## Setup
Before developing, we should fork the repository so we can make commits and then eventually do a pull request later if we want to.

Just hit the fork button at the top right, and then clone the forked repo.

```sh
$ git clone https://github.com/<user>/wired-notify.git
$ cd ./wired_notify
```

And let's try a build to make sure everything's ok.  If this fails, either your rust install is outdated or configured, you're missing [dependencies](https://github.com/Toqozz/wired-notify#dependencies), or I've screwed something up.
```sh
$ cargo build
```

## Development
First of all, let's create the file for our block.  For the purposes of this tutorial, I'm going to make a simplified `TextBlock`.

```sh
$ ls
src Cargo.toml
TODO: real ls
# Blocks go in /src/rendering/blocks/
$ touch ./src/rendering/blocks/text_block_demo.rs
```

Each block should have a `Properties` struct which defines both config parameters and internal state.  This struct must implement `Debug`, `Deserialize`, and `Clone`.

```rust
// /src/rendering/blocks/notification_block.rs

use serde::Deserialize;
use crate::config::{Padding, Color};
use crate::maths_utility::Vec2;

#[derive(Debug, Deserialize, Clone)]
pub struct TextBlockDemoParameters {
    pub padding: Padding,
    pub text: String,
    pub font: String,
    pub dimensions: Vec2,
    pub color: Color,

    // Cached property example.
    #[serde(skip)]
    real_text: String,
}
```

To add Wired behavior to the block, we need to implement the `DrawableLayoutElement` trait, which has 3 methods:

```rust
use crate::maths_utility::{Vec2, Rect};
use crate::rendering::layout::{DrawableLayoutElement, Hook};

impl DrawableLayoutElement for TextBlockDemoParameters {
    fn predict_rect_and_init(&mut self, hook: &Hook, offset: &Vec2, parent_rect: &Rect, window: &NotifyWindow) -> Rect {
    }
    fn draw(&self, hook: &Hook, offset: &Vec2, parent_rect: &Rect, window: &NotifyWindow) -> Rect {
    }
    fn update(&mut self, delta_time: Duration, window: &NotifyWindow) -> bool {
    }
}
```

The first 2 methods, `predict_rect_and_init()` and `draw()` are very similar, and are mainly split to enable some optimizations and sequencing.  Both of these must be implemented.  `predict_rect_and_init()` is called **once** at window creation.  It is responsible for predicting the size and position of the block so that the window size can be determined, but can also be used to cache some operations; [`ImageBlock`](https://github.com/Toqozz/wired-notify/blob/master/src/rendering/blocks/image_block.rs) uses this to resize the image once and then use that for successive draws, for instance.

```rust
use crate::maths_utility::{Vec2, Rect};
use crate::rendering::layout::{DrawableLayoutElement, LayoutBlock, Hook};
use crate::rendering::text::EllipsizeMode;
use crate::config::Config;

impl DrawableLayoutElement for TextBlockDemoParameters {
    fn predict_rect_and_init(&mut self, hook: &Hook, offset: &Vec2, parent_rect: &Rect, window: &NotifyWindow) -> Rect {
        // Replace our text in the config with notification text.
        // TODO: this has a bug.  fix the bug in the main version and mention it here.
        let text = self.text.clone().replace("%s", &window.notification.summary).replace("%b", &window.notification.body);

        // Every window has a text render component attached, to help with some text operations: https://github.com/Toqozz/wired-notify/blob/master/src/rendering/text.rs
        // TODO: double check this typechecks correctly, specifically dimensions.
        window.text.set_text(&text, &self.font, &self.dimensions.x(), &self.dimensions.y(), &EllipsizeMode::default());
        // Get the rect surrounding this text, plus padding.
        let mut rect = window.text.get_sized_padded_rect(&self.padding, &self.dimensions.x(), &self.dimensions.y());
        
        // Cache the text, so we don't have to do string replacement every iteration.
        self.real_text = text;

        // Lastly we need to position our rect correctly.  To do this, just feed `find_anchor_pos()` the provided parameters and
        // your new rect, and it will find the appropriate x, y coordinates.
        let pos = LayoutBlock::find_anchor_pos(hook, offset, parent_rect, &rect);
        rect.set_xy(pos.x, pos.y);
        rect
    }

    fn draw(&self, _hook: &Hook, _offset: &Vec2, parent_rect: &Rect, window: &NotifyWindow) -> Rect {
        // For drawing, wired uses rust bindings for the Cairo 2D graphics library.
        // Check out the documentation (https://www.cairographics.org/documentation/) and the rust bindings (https://docs.rs/cairo-rs/0.9.1/cairo/struct.Context.html) to learn more.
        // All drawing from this point should draw over the background.
        window.context.set_operator(cairo::Operator::Over);

        window.text.set_text(&self.real_text, &self.font, &self.dimensions.x(), &self.dimensions.y(), &EllipsizeMode::default());

        // Since our rect doesn't update or move, it would be more efficient to cache this rect and just use that, but we're lazy.
        let mut rect = window.text.get_sized_padded_rect(&self.padding, &self.dimensions.x(), &self.dimensions.y());
        let mut pos = LayoutBlock::find_anchor_pos(hook, offset, parent_rect, &rect);

        // Text is rendered starting from the top left hand corner of the provided position.  Since our rect has padding applied, we need
        // to add that padding to actually draw with padding.
        // In the future maybe there should be a `paint_padded()` or something which does this for you.
        // TODO: add paint_padded.
        pos.x += self.padding.left;
        pos.y += self.padding.top;
        window.text.paint(&window.context, &pos, &self.color);
        pos.x -= self.padding.left;
        pas.y -= self.padding.top;

        rect.set_xy(pos.x, pos.y);
        rect
    }
}
```

TODO: talk about how the layout engine works
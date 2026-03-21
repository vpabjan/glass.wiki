This page documents the available commands and syntax used in `glass.conf`.

[View the example glass.conf](https://github.com/vpabjan/glass/blob/main/extra/glass.conf)

---

Before you proceed to read this article consider simply using the **glassconfig** tool.

---

# General command syntax

| Command           | First argument | Second argument        | Example usage                      |
| ----------------- | -------------- | ---------------------- | ---------------------------------- |
| suprbind          | action         | command                | `suprbind >> Return dmenu_run`     |
| display           | add            | name                   | `display add HDMI`                 |
| —                 | x              | x position (pixels)    | `display x 0`                      |
| —                 | y              | y position (pixels)    | `display y 0`                      |
| —                 | w              | width (pixels)         | `display w 1920`                   |
| —                 | h              | height (pixels)        | `display h 1080`                   |
| —                 | top            | gap on top (pixels)    | `display top 96`                   |
| —                 | bottom         | gap on bottom (pixels) | `display bottom 48`                |
| —                 | left           | gap on left (pixels)   | `display left 48`                  |
| —                 | right          | gap on right (pixels)  | `display right 48`                 |
| —                 | nogaps         | —                      | `display nogaps`                   |
| —                 | primary        | —                      | `display primary`                  |
| warp_pointer      | yes / no       | —                      | `warp_pointer no`                  |
| do_rc             | yes / no       | —                      | `do_rc yes`                        |
| log_windows       | yes / no       | —                      | `log_windows no`                   |
| per_display_cycle | yes / no       | —                      | `log_windows no`                   |
| padding           | 0, 1, 2, ...   | —                      | `padding 16`                       |

---

# Commands

- **suprbind** `<action> <key> (command)`\
  Binds an action to a key, combined with the mod key.

- **display** `<argument> <value>`\
  Creates a new display or modifies the properties of the most recently created display, depending on the first argument.

- **do_rc** `yes/no`\
  Do we run rc.sh?

- **log_windows** `yes/no`\
  Do we log info on clients into ~/.glass/log ?

- **warp_pointer** `yes/no`\
  Controls cursor warping behavior.\

  When enabled, the cursor is warped to the center of a window when:
  - a new window is opened in the current viewport
  - a viewport switch occurs



---

## suprbind `<action> <key> (command)`

We use suprbind to bind keys to actions. When a key is bound the keybind is used by pressing that key alongside the super key. We use suprbind for wm actions. 

### actions

| Action              | Symbol |
| ------------------------- | ------ |
| Spawn                     | `>>`   |
| Close window              | `<<`   |
| Exit glass                | `<<<`  |
| Reload config             | `reload` |
| Cycle windows             | `cycle` |
| Mono focused              | `mono` |
| Fullscreen focused        | `fullscreen` |
| Free focused              | `free` |
| Switch viewport           | `1`, `2`, `3`, … |
| Toggle panel              | `panel` |



> Viewport numbers correspond to their numeric index.

> To send a window to a viewport use the `shift` key alongside the viewport number key.

## display `<argument> <value>`

When configuring a display, one must first be added with `display add <name>`. After that your newly created display is selected, and each new display configuration change is done to it, up until you add another display.\
The `x`, `y`, `w` and `h` arguments correspond to display position on the X axis, display position on the Y axis, display width and display height respectively. \
The `top`, `bottom`, `left` and `right` arguments are used to set gaps from the edge of the display.



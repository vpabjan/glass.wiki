This page documents the available commands and syntax used in `glass.conf`.

[View the example glass.conf](https://github.com/vpabjan/glass/blob/main/extra/glass.conf)

---

## Commands

- **suprbind**  
  Binds an action to a key, combined with the mod key.

- **display**  
  Creates a new display or modifies the properties of the most recently created display, depending on the first argument.

- **do_rc**  
  Do we run rc.sh?

- **log_windows**  
  Do we log new clients into ~/.glass/log ?

- **warp_pointer**  
  Controls cursor warping behavior.

  When enabled, the cursor is warped to the center of a window when:
  - a new window is opened in the current workspace
  - a workspace switch occurs



---

## suprbind actions

| Action           | Symbol |
| ---------------- | ------ |
| Spawn            | `>>`   |
| Close window     | `<<`   |
| Exit glass       | `<<<`  |
| Cycle windows    | `cycle` |
| Switch workspace | `1`, `2`, `3`, … |
| Toggle panel     | `panel` |

> Workspace numbers correspond to their numeric index.

---

## General command syntax

| Command        | First argument | Second argument        | Example usage                      |
| -------------- | -------------- | ---------------------- | ---------------------------------- |
| suprbind       | action         | command                | `suprbind >> Return dmenu_run`     |
| display        | add            | name                   | `display add HDMI`                 |
| —              | x              | x position (pixels)    | `display x 0`                      |
| —              | y              | y position (pixels)    | `display y 0`                      |
| —              | w              | width (pixels)         | `display w 1920`                   |
| —              | h              | height (pixels)        | `display h 1080`                   |
| —              | top            | gap on top (pixels)    | `display top 96`                   |
| —              | bottom         | gap on bottom (pixels) | `display bottom 48`                |
| —              | left           | gap on left (pixels)   | `display left 48`                  |
| —              | right          | gap on right (pixels)  | `display right 48`                 |
| —              | nogaps         | —                      | `display nogaps`                   |
| —              | primary        | —                      | `display primary`                  |
| warp_pointer   | yes / no       | —                      | `warp_pointer no`                  |
| do_rc          | yes / no       | —                      | `do_rc yes`                        |
| log_windows    | yes / no       | —                      | `log_windows no`                   |

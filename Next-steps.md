If you have just followed the install guide, this is for you.

Check out these pages to configure Glass properly before using it:
- [Configuring Glass](https://github.com/vpabjan/glass/wiki/Configuring-Glass)
- [Configuring glass.conf(5)](https://github.com/vpabjan/glass/wiki/Configuring-with-glass.conf(5))
- [Configuring rc.sh(5)](https://github.com/vpabjan/glass/wiki/Configuring-rc.sh(5))
- [Maintaining glass(1)](https://github.com/vpabjan/glass/wiki/Maintaining-glass(1))

---

## External customization

### Compositing

Many people like to decorate their desktop environments with compositors. While Glass doesn't composite windows on its own it supports external standalone compositors, like **picom**, which is heavily recommended as it is basically the only option out there.

---

### Bars

The recommended bar to use is **polybar**, however **xfce4-panel** should work, as well as some others.

---

### Wallpapers

You may use `glassbg` which is installed with glass or **feh** which we recommend. Otherwise anything that just sets the root window's background will suffice. You may also use **xlivebg**. 

---

### Notification daemons

You probably want one if you use glass on a personal computer. It is recommended to use **dunst** or perhaps **mako** (untested).
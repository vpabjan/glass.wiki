Check the [Dependencies](https://github.com/vpabjan/glass/wiki/Dependencies) wiki page and ensure your desktop has the necessary libraries. You also need git to download the repo or find yourself a different way to do that.

---

## Simple installation

```sh
# Download glass
git clone https://github.com/vpabjan/glass.git
cd glass

# Apply necessary permissions (should not be necessary)

chmod +x build
chmod +x install

# Build glass and glassbg
./build

# Install glass (system-wide install)
sudo ./install 
# or (system-wide install for non sudo users)
doas ./install 
```

That is all. After that your display manager should recognize glass as an XSession, thus it should be available as an option in your display manager. This may require a reboot.

---

## Next steps

Now configure glass before using it (or it will be useless), check out: [Next steps](https://github.com/vpabjan/glass/wiki/Next-steps)

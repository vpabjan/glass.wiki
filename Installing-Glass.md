Check the [Dependencies](https://github.com/vpabjan/glass/wiki/Dependencies) wiki page and ensure your desktop has the necessary libraries. You also need git to download the repo or find yourself a different way to do that.

---

## Simple installation

```sh
# Download glass
git clone https://github.com/vpabjan/glass.git
cd glass

# Apply necessary permissions

chmod +x build.sh
chmod +x install.sh

# Build glass and glassbg
./build.sh

# Install glass
./install.sh
# or (for a system-wide install)
sudo ./install.sh 
# or (for a system-wide install for non sudo users)
doas ./install.sh 
```

That is all. After that your display manager should recognize glass as an XSession, thus it should be available as an option in your display manager. This may require a reboot.

---

## Next steps

Now configure glass before using it (or it will be useless), check out:
- [Configuring glass.conf(5)](https://github.com/vpabjan/glass/wiki/Configuring-with-glass.conf(5)) 
- [Configuring rc.sh(5)](https://github.com/vpabjan/glass/wiki/Configuring-rc.sh(5)) (if you intend on using rc.sh) 

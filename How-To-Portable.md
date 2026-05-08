# How To Portable

RSSOwlnix can be run in portable mode, keeping all settings and data alongside the application rather than in your user home directory.

## Setup

1. Place the RSSOwlnix installation in your desired portable location (e.g. a USB drive or a specific folder)
2. Open `configuration/config.ini` inside the installation folder
3. Set the following two values to a path **relative to the installation folder** or an absolute path on the portable drive:

```ini
osgi.instance.area.default=./profile
osgi.configuration.area=./configuration
```

Using `./profile` will create a `profile` folder alongside the RSSOwlnix installation directory.

4. Add `-Dportable` to `RSSOwlnix.ini` under the `-vmargs` line to disable the embedded browser cache:

```
-vmargs
-Dportable
```

5. Start RSSOwlnix  it will create the profile folder at the specified location on first launch

## Notes

- The profile folder contains your database (`rssowl.db`), backups, search index and settings
- On macOS, remember to remove extended attributes after copying: `xattr -c RSSOwlnix.app`
- Drive letter changes on Windows (e.g. USB drive assigned a different letter) will break absolute paths  use relative paths (`./profile`) where possible
- If running from a USB drive on multiple machines, be aware that SWT/Eclipse caches some platform-specific data; running the same portable install on both Windows and Linux from the same drive is not supported


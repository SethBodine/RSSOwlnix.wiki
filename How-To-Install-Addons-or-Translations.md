# How To Install Add-ons or Translations

Add-ons and language packs are installed through Eclipse's built-in software installer.

## Via the Update Site (recommended)

The update site is configured automatically in 2.10.2-beta and later. Available channels:

| Channel | URL |
|---------|-----|
| Program updates | `https://SethBodine.github.io/RSSOwlnix/update/program` |
| Language packs  | `https://SethBodine.github.io/RSSOwlnix/update/nls`     |
| Add-ons         | `https://SethBodine.github.io/RSSOwlnix/update/addons`  |

Steps:

1. **Help  Install New Software...**
2. In the **Work with** dropdown, select **All Available Sites**
3. Uncheck **Group items by category**
4. Check **Hide items that are already installed**
5. Check the items you want to install
6. Click **Next**  **Next**  accept the licence  **Finish**
7. Click **Install Anyway** if prompted about unsigned content
8. Click **Restart Now**

## Via a Local File System Path

If you have built add-ons or translations locally and have a P2 repository on disk:

1. **Help  Install New Software...**
2. Click **Add...**
3. Click **Local...** and browse to the folder containing `content.jar`
4. Give it a name and click **Add**
5. Follow the same steps as above from step 3

You can also use a `file:///` URL in the **Work with** field directly, e.g. `file:///C:/my-addons-repo/`

## Troubleshooting

**Nothing appears in the installer list**
- Make sure **Group items by category** is unchecked
- Make sure **Hide items that are already installed** is checked
- Try selecting a specific update site URL in the **Work with** dropdown rather than **All Available Sites**

**The update site cannot be reached**
- RSSOwlnix requires HTTPS for all P2 connections  ensure your network does not block or intercept HTTPS to `SethBodine.github.io`
- Check **Help  Export Logfile** for detailed error messages


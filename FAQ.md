# FAQ

## Solving Issues Running RSSOwlnix

- [General advice before reading on](#general-advice-before-reading-on)
- [RSSOwlnix stopped working  what shall I do?](#rssowlnix-stopped-working--what-shall-i-do)
- [RSSOwlnix consumes too much memory  what can I do?](#rssowlnix-consumes-too-much-memory--what-can-i-do)
- [RSSOwlnix fails to create a browser for reading news (Linux)](#rssowlnix-fails-to-create-a-browser-for-reading-news-linux)
- [How can I get the best performance out of RSSOwlnix?](#how-can-i-get-the-best-performance-out-of-rssowlnix)
- [Why is the profile folder consuming so much disk space?](#why-is-the-profile-folder-consuming-so-much-disk-space)
- [Is there any log to find out about issues while running RSSOwlnix?](#is-there-any-log-to-find-out-about-issues-while-running-rssowlnix)
- [The embedded browser is not showing any content for a news, why?](#the-embedded-browser-is-not-showing-any-content-for-a-news-why)
- [I found a bug or would like to suggest an enhancement  where can I report it?](#i-found-a-bug-or-would-like-to-suggest-an-enhancement--where-can-i-report-it)
- [What other ways exist to get RSS data?](#what-other-ways-exist-to-get-rss-data)

## Install and Update Questions

- [What are the requirements to run RSSOwlnix?](#what-are-the-requirements-to-run-rssowlnix)
- [How do I check for updates?](#how-do-i-check-for-updates)
- [How do I update from a previous version?](#how-do-i-update-from-a-previous-version)
- [Why is the automatic update not working?](#why-is-the-automatic-update-not-working)
- [I upgraded to 2.10.2-beta and my feed passwords are gone  why?](#i-upgraded-to-2102-beta-and-my-feed-passwords-are-gone--why)
- [How do I specify the location of the profile folder?](#how-do-i-specify-the-location-of-the-profile-folder)
- [Is it possible to install RSSOwlnix with a preset list of feeds?](#is-it-possible-to-install-rssowlnix-with-a-preset-list-of-feeds)

## General Questions

- [How can I start RSSOwlnix with specific parameters?](#how-can-i-start-rssowlnix-with-specific-parameters)
- [What startup arguments does RSSOwlnix support?](#what-startup-arguments-does-rssowlnix-support)
- [How do I disable the splash screen on startup?](#how-do-i-disable-the-splash-screen-on-startup)
- [How do I start RSSOwlnix minimised to the system tray?](#how-do-i-start-rssowlnix-minimised-to-the-system-tray)
- [Some images are not being displayed in articles, why?](#some-images-are-not-being-displayed-in-articles-why)
- [Which newsfeed formats are supported?](#which-newsfeed-formats-are-supported)
- [Is it possible to read newsfeeds from a source that needs authentication?](#is-it-possible-to-read-newsfeeds-from-a-source-that-needs-authentication)
- [Is it possible to use a proxy server with RSSOwlnix?](#is-it-possible-to-use-a-proxy-server-with-rssowlnix)
- [Why do I see duplicate news or old news marked as updated?](#why-do-i-see-duplicate-news-or-old-news-marked-as-updated)
- [Can I use RSSOwlnix in my language?](#can-i-use-rssowlnix-in-my-language)
- [How to change the User-Agent reported when downloading RSS?](#how-to-change-the-user-agent-reported-when-downloading-rss)
- [How to use a separate Java version only for RSSOwlnix?](#how-to-use-a-separate-java-version-only-for-rssowlnix)
- [Is it possible to contact the developers?](#is-it-possible-to-contact-the-developers)
- [I have a question not answered here  what can I do?](#i-have-a-question-not-answered-here--what-can-i-do)

---

## What are the requirements to run RSSOwlnix?

**Java 17 or 21** is required (JRE or JDK). Java 8 is no longer supported as of 2.10.0-beta.

Download Java from: https://adoptium.net

See the [releases page](https://github.com/SethBodine/RSSOwlnix/releases) for the specific Java requirement of each version.

---

## How do I check for updates?

Click **Help  Check for Updates**. Updates are served from the P2 update site at `https://SethBodine.github.io/RSSOwlnix/update/program` over HTTPS only.

By default RSSOwlnix does not automatically check for updates on startup. You can enable this under **Tools  Preferences  Install/Updates  Automatic Updates**.

---

## How do I update from a previous version?

All settings and subscriptions are stored in your user home directory in a folder called `.rssowlnix-beta`, which is independent from the installation folder. To update:

- Use **Help  Check for Updates** (recommended), or
- Simply unzip the new release into the same folder as the old one, overwriting it

---

## Why is the automatic update not working?

1. Exit RSSOwlnix
2. Start RSSOwlnix with the `-clean` argument (e.g. `rssowlnix.exe -clean` from the command line)
3. The update dialog should now appear

If this doesn't resolve it, [report it as a bug](https://github.com/SethBodine/RSSOwlnix/issues).

---

## I upgraded to 2.10.2-beta and my feed passwords are gone  why?

The password digest algorithm used to derive the internal encryption key was upgraded from MD5 (cryptographically broken) to SHA-512 in 2.10.2-beta. This means the key used to encrypt your stored credentials has changed, making existing saved passwords unreadable.

**What to do:**
- Re-enter your feed passwords when prompted  RSSOwlnix will save them again under the new algorithm
- To prepare before upgrading: go to **Preferences  Credentials  Reset** to clear stored credentials cleanly

**Who is affected:** Only users who protect feed credentials with a **master password**. Users relying on Windows DPAPI or macOS Keychain credential storage are unaffected.

---

## How do I specify the location of the profile folder?

RSSOwlnix stores its profile in `.rssowlnix-beta` in your home directory:

| Platform | Default location |
|----------|-----------------|
| Windows | `C:\Users\<your.name>\.rssowlnix-beta` |
| Linux | `~/.rssowlnix-beta` |
| macOS | `~/.rssowlnix-beta` |

To change the location:

1. Close RSSOwlnix
2. Open `configuration/config.ini` inside the RSSOwlnix installation folder
3. Set `osgi.instance.area.default` to the desired path
4. Set `osgi.configuration.area` to the desired path
5. Copy existing profile data from `.rssowlnix-beta` to the new location
6. Start RSSOwlnix

This also works with a USB drive or external storage for a portable setup  see [How To Portable](How-To-Portable).

---

## Is it possible to install RSSOwlnix with a preset list of feeds?

Yes. Start RSSOwlnix with `-vmargs -Dimport=<path to OPML file>` on first launch. The OPML file will be imported automatically. You can generate an OPML file from an existing installation using **File  Export**.

---

## General advice before reading on

Many issues can be resolved by running **Tools  Clean Up**. It will list recommended operations and prompt for a restart to optimise your profile. Try this first before reading further.

---

## RSSOwlnix stopped working  what shall I do?

If RSSOwlnix refuses to start or shows errors, the database may have become corrupted (typically after a hard crash or power loss). RSSOwlnix keeps frequent backups.

1. Shut down any running instance of RSSOwlnix
2. Open the profile directory (see [profile folder location](#how-do-i-specify-the-location-of-the-profile-folder))
3. Navigate to `.metadata/.plugins/org.rssowl.core/`
4. Back up `rssowl.db` to your desktop
5. Sort the backup files by modification date  files ending in `.onlinebak` are the most recent
6. Rename the most recent backup to `rssowl.db`
7. Start RSSOwlnix with: `-vmargs -Drssowl.reindex=true -Xmx1024m`

If no backup works, you can still recover your feed list by importing `backup.opml` or `backup_weekly.opml` from the profile directory via the Welcome Wizard  **Import Feeds from a File or Website**.

---

## RSSOwlnix consumes too much memory  what can I do?

To increase the memory limit:

1. Close RSSOwlnix
2. Open `RSSOwlnix.ini` in the installation directory
3. Find the line `-Xmx192m` and increase it, e.g. `-Xmx512m`
4. Start RSSOwlnix

To reduce memory usage:

- Run **Tools  Clean Up** frequently
- Configure **Tools  Preferences  Feeds  Clean Up** to delete old news automatically
- Limit the number of open tabs (**Tools  Preferences  View**)
- Use saved searches scoped to specific feeds with unread-only filters

---

## RSSOwlnix fails to create a browser for reading news (Linux)

RSSOwlnix looks for a browser in this order:

1. The OS-configured default browser
2. The browser specified via `-Dorg.eclipse.swt.browser.XULRunnerPath=<path>`
3. The bundled browser

If all three fail, the embedded browser will show an error. On modern Linux systems the OS browser should work automatically. If not, check that `webkit2gtk` or an equivalent package is installed for your distribution.

---

## How can I get the best performance out of RSSOwlnix?

- Always use the latest supported Java version
- Run **Tools  Clean Up** regularly
- Configure automatic news deletion under **Tools  Preferences  Feeds  Clean Up**
- Limit open tabs under **Tools  Preferences  View**
- Use saved searches scoped to specific feeds, filtered to new/unread news only

---

## Why is the profile folder consuming so much disk space?

The database stores all news and subscriptions and grows over time. RSSOwlnix also keeps multiple rolling backups.

To reduce disk usage:
- Enable automatic news deletion: **Tools  Preferences  Feeds  Clean Up**
- Run **Tools  Clean Up** regularly  this is the only way to compact the database after deletions
- Reduce the number of backups: **Tools  Preferences  Backups**

---

## Is there any log to find out about issues while running RSSOwlnix?

Export the log from **Help  Export Logfile**. If RSSOwlnix won't start, the log file is at:

| Platform | Path |
|----------|------|
| Windows | `C:\Users\<your.name>\.rssowlnix-beta\.metadata\.log` |
| Linux | `~/.rssowlnix-beta/.metadata/.log` |
| macOS | `~/.rssowlnix-beta/.metadata/.log` |

---

## The embedded browser is not showing any content for a news, why?

Your firewall may be blocking the local loopback connection that RSSOwlnix uses to serve article content. Configure your firewall to allow connections to `127.0.0.1` on port `8795`. This is a localhost-only connection and poses no security risk.

---

## I found a bug or would like to suggest an enhancement  where can I report it?

[GitHub Issues](https://github.com/SethBodine/RSSOwlnix/issues)

For security vulnerabilities, please use [GitHub Security Advisories](https://github.com/SethBodine/RSSOwlnix/security/advisories/new) rather than a public issue.

---

## What other ways exist to get RSS data?

- Use a web proxy/passthrough server that retrieves the content and serves it as RSS/Atom (e.g. [NodeRed](https://nodered.org))
- Use `curl`, `wget` or PowerShell to download the feed to a file periodically, then point RSSOwlnix at `file:///c:/rss_downloads/feed.rss`
- **(2.8.0+)** Use `shell://` to have RSSOwlnix read RSS from the stdout of a script: `shell://python http2rss.py https://website/`
- Use [Selenium](https://www.selenium.dev) to drive a browser and extract feed content from JavaScript-rendered pages

---

## How can I start RSSOwlnix with specific parameters?

**Windows:** Press `Windows+R`, enter the full path to `RSSOwlnix.exe` followed by the parameters. Use quotation marks if the path contains spaces. Example: `"C:\Program Files\RSSOwlnix\RSSOwlnix.exe" -noSplash`

**Linux:** Open a terminal, navigate to the installation directory, and run the launcher with parameters appended.

**macOS:** Open Terminal, navigate to the installation directory, and run: `open -n ./RSSOwlnix.app --args -noSplash`

---

## What startup arguments does RSSOwlnix support?

| Argument | Description |
|----------|-------------|
| `-noSplash` | Hide the splash screen |
| `-clean` | Clear cached OSGi state  useful if updates fail |
| `-data <path>` | Use a specific directory for the profile |
| `-vm <javaVM>` | Specify the Java VM to use |
| `--launcher.appendVmargs` | Append vmargs from the ini file alongside command-line vmargs |
| `-vmargs -DdisableUpdate=true` | Disable the integrated update feature |
| `-vmargs -DmultiInstance` | Allow more than one instance to run simultaneously |
| `-vmargs -Dportable` | Portable mode  disables embedded browser caches |
| `-vmargs -Dimport=<OPML>` | Import the given OPML file on first startup |
| `-vmargs -DconTimeout=<ms>` | Connection timeout in milliseconds |
| `-vmargs -DmaxReloadJobs=<n>` | Number of concurrent feed connections |
| `-vmargs -DnoFolderLimit` | Always show all news in a folder (no 500-item cap) |
| `-vmargs -DdisableStopWords` | Do not ignore stop words in full-text searches |
| `-vmargs -Dlocalhost=<IP>` | IP address to use for serving article content |
| `-vmargs -Dport=<Port>` | Port to use for serving article content |
| `-vmargs -DenableNtlmProxy` | Enable NTLM proxy support |
| `-vmargs -Duser.timezone=<zone>` | Timezone for news dates |
| `-vmargs -DRSSOWLNIX_USER_AGENT="<agent>"` | Override the User-Agent sent when fetching feeds |

---

## How do I disable the splash screen on startup?

Pass `-noSplash` to the launcher. Example: `RSSOwlnix.exe -noSplash`

---

## How do I start RSSOwlnix minimised to the system tray?

Enable **Preferences  General  Minimize to System Tray on Startup**. On Windows, you can also set the shortcut's **Run** property to **Minimized** via the shortcut properties dialog.

> **Note:** This feature was fixed in 2.10.2-beta for JRE 17/21. On earlier builds the preference had no effect.

---

## Some images are not being displayed in articles, why?

This is a known hotlink protection issue. Some websites block image requests that don't come with a matching `Referer` header. There is no general fix within RSSOwlnix; the workaround is to open the article in an external browser.

---

## Which newsfeed formats are supported?

RSS 0.91, 0.92, 2.0  RDF 1.0  Atom 0.3, 1.0  JSON Feed 1.1  OPML

---

## Is it possible to read newsfeeds from a source that needs authentication?

Yes. When RSSOwlnix encounters a protected feed it will prompt for credentials. You can manage saved passwords under **Tools  Preferences  Passwords** and optionally protect them with a master password.

>  If you use a master password, see the [2.10.2-beta upgrade note](#i-upgraded-to-2102-beta-and-my-feed-passwords-are-gone--why) regarding the SHA-512 migration.

---

## Is it possible to use a proxy server with RSSOwlnix?

Yes  configure it under **Tools  Preferences  Overview  Network Connections**.

For NTLM proxies, start RSSOwlnix with `-vmargs -DenableNtlmProxy` and use `DOMAIN\Username` as the username format.

---

## Why do I see duplicate news or old news marked as updated?

RSSOwlnix identifies news items by comparing (in order): `<guid>`, then `<link>`, then `<title>`. If the feed publisher changes any of these values between reloads, RSSOwlnix may treat the item as new. This behaviour can be adjusted under **Tools  Preferences  Feeds  Reading  Mark Duplicate News as Read**.

---

## Can I use RSSOwlnix in my language?

Language packs can be installed from **Help  Install New Software  All Available Sites**. See [How To Install Addons or Translations](How-To-Install-Addons-or-Translations) for step-by-step instructions.

To force a specific language regardless of your OS locale, add to `rssowlnix.ini` after the `-vmargs` line:

```
-Duser.language=de
```

(Replace `de` with your two-letter language code.)

---

## How to change the User-Agent reported when downloading RSS?

Add the following line to `rssowlnix.ini` after the `-vmargs` line:

```
-DRSSOWLNIX_USER_AGENT="Mozilla/5.0 (Windows NT 10.0; Win64; x64; rv:120.0) Gecko/20100101 Firefox/120.0"
```

Replace the string with whichever User-Agent your target site expects.

---

## How to use a separate Java version only for RSSOwlnix?

Place a `jre` folder inside the RSSOwlnix installation directory so that `jre/bin/java.exe` (Windows) or `jre/bin/java` (Linux/macOS) exists. RSSOwlnix will use this JRE in preference to the system one.

---

## Is it possible to contact the developers?

Use the [GitHub Issues tracker](https://github.com/SethBodine/RSSOwlnix/issues).

---

## I have a question not answered here  what can I do?

- Open the in-app tutorial: **Help  Tutorial** or press **F1**
- [Open an issue](https://github.com/SethBodine/RSSOwlnix/issues)


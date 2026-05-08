# RSSOwlnix

A powerful RSS/Atom/RDF feed reader based on Eclipse RCP. Forked from [Xyrio/RSSOwlnix](https://github.com/Xyrio/RSSOwlnix), which itself is based on RSSOwl 2.2.1.

**Current release: [2.10.2-beta](https://github.com/SethBodine/RSSOwlnix/releases/latest)**

>  **2.10.2-beta upgrade note for master password users:** The password digest algorithm has been upgraded from MD5 to SHA-512. If you use a master password to protect feed credentials, go to **Preferences  Credentials  Reset** before upgrading  you will be prompted to re-enter feed passwords once after the update. Users relying on Windows DPAPI or macOS Keychain are unaffected.

---

## Links

| | |
|---|---|
| Releases | https://github.com/SethBodine/RSSOwlnix/releases |
| Changelog | https://github.com/SethBodine/RSSOwlnix/blob/main/CHANGELOG.md |
| Bug reports | https://github.com/SethBodine/RSSOwlnix/issues |
| Security advisories | https://github.com/SethBodine/RSSOwlnix/security/advisories/new |

---

## Requirements

- **Java 17 or 21** (JRE or JDK)
- Windows, Linux or macOS (x86_64)

Java 8 is no longer supported as of 2.10.0-beta.

---

## In-app Updates

Updates are served automatically via the P2 update site hosted on GitHub Pages.

To check for updates inside the application: **Help  Check for Updates**

| Channel | URL |
|---------|-----|
| Program updates | `https://SethBodine.github.io/RSSOwlnix/update/program` |
| Language packs  | `https://SethBodine.github.io/RSSOwlnix/update/nls`     |
| Add-ons         | `https://SethBodine.github.io/RSSOwlnix/update/addons`  |

The update site is rebuilt automatically by CI on every push to `main` and on every version tag. All P2 transport connections require HTTPS  HTTP is not permitted.

---

## Wiki Pages

- [FAQ](FAQ)  common questions, troubleshooting, startup parameters
- [How To Build](How-To-Build)  building from source with Maven/Tycho or Eclipse
- [How To Install Addons or Translations](How-To-Install-Addons-or-Translations)  installing language packs and add-ons
- [How To Portable](How-To-Portable)  running from a USB drive or portable location


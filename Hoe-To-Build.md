# How To Build

## Table of Contents

- [Overview](#overview)
- [Requirements](#requirements)
- [Get the Source](#get-the-source)
- [Note for macOS](#note-for-macos)
- [Console Build (recommended)](#console-build-recommended)
- [Eclipse](#eclipse)
  - [Eclipse Preparations](#eclipse-preparations)
  - [Eclipse Configuration](#eclipse-configuration)
  - [Adding Source Code to Eclipse](#adding-source-code-to-eclipse)
  - [Maven in Eclipse](#maven-in-eclipse)
  - [Eclipse PDE Build System](#eclipse-pde-build-system)
    - [Eclipse Target Platform](#eclipse-target-platform)
    - [Eclipse Exporting Product](#eclipse-exporting-product)
  - [Run from Eclipse](#run-from-eclipse)
    - [Common Errors](#common-errors)
  - [Run Tests from Eclipse](#run-tests-from-eclipse)
- [Project Structure](#project-structure)
- [CI / GitHub Actions](#ci--github-actions)
- [Build Add-ons](#build-add-ons)
- [Build Translations](#build-translations)

---

## Overview

The recommended way to build is from the console using Maven/Tycho on Linux. The CI workflow does exactly this and produces ZIP/tar.gz archives for Windows, Linux and macOS from a single Linux runner.

If you want to run or debug the application interactively, use Eclipse with the Maven or PDE build path described below.

---

## Requirements

- **Java 17 or 21 JDK**  Java 8 is no longer supported
- **Maven 3.9+**  https://maven.apache.org/download.cgi
- **Git**  the repository must be cloned (not downloaded as a ZIP) because Tycho uses the git history to generate qualifier timestamps
- Linux recommended for the console build; Eclipse IDE works on all platforms

---

## Get the Source

```bash
git clone https://github.com/SethBodine/RSSOwlnix.git
cd RSSOwlnix
```

If you intend to use Eclipse as a workspace, make sure the checkout is inside a separate parent folder so Eclipse can use the parent as its workspace root:

```
C:\rssowlnixprj\RSSOwlnix\README.md
```

---

## Note for macOS

After unzipping a release, you may need to remove extended attributes before the app will launch:

```bash
xattr -c RSSOwlnix.app
```

You may also need to set the executable bit:

```bash
chmod +x RSSOwlnix.app/Contents/MacOS/RSSOwlnix
```

See [issue #4](https://github.com/Xyrio/RSSOwlnix/issues/4) for more detail.

---

## Console Build (recommended)

Set `JAVA_HOME` to your JDK 17 or 21 installation, then from the repository root:

```bash
mvn -B clean verify -DskipTests --no-transfer-progress
```

Tycho cross-compiles all three platforms from a single run. Output ZIPs and tar.gz archives are placed in:

```
releng/product/target/products/
```

The P2 update site repository is generated at:

```
releng/update/target/repository/
```

To build only for a specific platform, edit the `<environments>` block in `releng/configuration/pom.xml` before running Maven.

---

## Eclipse

### Eclipse Preparations

1. Download **Eclipse IDE for Eclipse Committers** (the EE edition also works): https://www.eclipse.org/downloads/eclipse-packages/
2. Use Java 17 or 21 as the workspace JVM.
3. Start Eclipse and use `C:\rssowlnixprj\` (or equivalent) as your workspace folder  **not** the repository root itself.

### Eclipse Configuration

`Window  Preferences  Java  Installed JREs`:

1. Remove any existing JRE entry.
2. Click **Add  Standard VM**.
3. Set JRE home to your JDK 17 or 21 installation directory.
4. Check the new entry and click **Apply and Close**.

### Adding Source Code to Eclipse

1. `File  Import  General  Existing Projects into Workspace`
2. Directory: your repository root (e.g. `C:\rssowlnixprj\RSSOwlnix\`)
3. Check **Search for nested projects**
4. Finish with all projects checked

### Maven in Eclipse

1. Right-click `pom.xml` in the file tree  **Run As  Maven build...**
2. Goals: `clean verify -DskipTests`
3. Click **Apply** then **Run**
4. To rebuild: click the dropdown arrow next to the green Run button and select the saved launch configuration.

Output is the same as the console build: `releng/product/target/products/`

### Eclipse PDE Build System

#### Eclipse Target Platform

1. Open `releng/target_platform/target_platform.target`
2. At the top right, click **Set as Active Target Platform** (only visible if not already active)
3. Click **Reload Target Platform** to ensure the cached dependencies are refreshed
4. Close the target platform window

#### Eclipse Exporting Product

1. Open `releng/product_manual_export/rssowlnix.product`
2. Click the **Export an Eclipse Product** icon at the top right:
   - Root directory: `RSSOwlnix`
   - Synchronize before exporting: off
   - Generate p2 repository: on
   - Export for multiple platforms: optional
   - Allow for binary cycles in target platform: on
3. Click **Finish**

> Note: A product exported this way is not updatable via Help  Check for Updates. Use the Maven build for a distributable version.

### Run from Eclipse

> Note: P2 in-app updating does not work when launched directly from Eclipse.

1. `Window  Show View  Other  General  Problems`  check for errors before launching
   - Ignorable: errors in `org.rssowl.lib.httpclient.p2` (Resource column)
   - Ignorable: `The value for attribute 'name' is not externalized` in `org.rssowl.ui/plugin.xml`
2. Right-click `org.rssowl.ui/Launch RSSOwl.launch`  **Run As  Launch RSSOwl**
3. If prompted with **Errors Exist in Required Project** and the only errors are the ignorable ones above, click **Proceed**
4. If asked **Do you really want to clear log file?**  click **Clear** unless you want to keep previous error messages

#### Common Errors

**Cannot locate JRE definition: `jdk1.8.0_151`. Launch aborted.**
- Double-click `Launch RSSOwl.launch` to open as text, find the wrong JRE version string and replace it with your installed JDK version
- Or: `Run  Run Configurations  Eclipse Application  Launch RSSOwl  Main tab  Runtime JRE`

### Run Tests from Eclipse

1. Close any running RSSOwlnix instance first  some tests will fail if one is running.
2. Right-click `org.rssowl.core.tests/Launch RSSOwl Tests.launch`  **Run As  Launch RSSOwl Tests**
   - Under the **Main** tab: Run an application: `[No Application] - Headless Mode`

To run a single test:
1. Find the test in `org.rssowl.core.tests/src`
2. Right-click  **Run As  JUnit Plug-in Test**

---

## Project Structure

| Folder | Description |
|--------|-------------|
| `org.rssowl.core` | Core logic with Eclipse dependencies |
| `org.rssowl.core.tests` | JUnit tests |
| `org.rssowl.docs` | Old docs, plans and overviews |
| `org.rssowl.feature` | Main Eclipse feature  collects all plugins |
| `org.rssowl.feature.dependencies` | External dependency feature |
| `org.rssowl.feature.dependencies.updater` | External dependencies for the updater |
| `org.rssowl.feature.eclipse` | Eclipse plugin install variant |
| `org.rssowl.feature.tests` | Test feature |
| `org.rssowl.lib.db4o` | db4o object database library |
| `org.rssowl.lib.httpclient` | Apache HttpClient 5 library |
| `org.rssowl.lib.httpclient.p2` | Helper to download HttpClient JARs from Maven and make them OSGi-compatible |
| `org.rssowl.lib.jdom` | JDOM XML library |
| `org.rssowl.lib.lucene` | Lucene search library |
| `org.rssowl.ui` | GUI code |
| `releng/` | Release engineering (Maven/Tycho) |
| `releng/configuration/` | Build configuration  target OS list |
| `releng/product/` | Maven product build |
| `releng/product_manual_export/` | Product file for manual PDE export |
| `releng/target_platform/` | Eclipse target platform definition |
| `releng/update/` | Program update P2 repository |
| `releng/update-nls/` | Language pack P2 repository (empty, ready for future use) |
| `releng/update-addons/` | Add-ons P2 repository (empty, ready for future use) |

---

## CI / GitHub Actions

The `.github/workflows/build-all-platforms.yml` workflow runs on every push to `main` and on version tags. It:

1. Checks out the full git history (`fetch-depth: 0`) so Tycho can generate correct qualifier timestamps
2. Builds all three platform ZIPs from a single Ubuntu runner using Tycho cross-compilation
3. Uploads Windows, Linux and macOS ZIPs as workflow artifacts
4. Publishes the P2 update site to GitHub Pages at `https://SethBodine.github.io/RSSOwlnix/update/`
5. Creates a GitHub Release with all ZIPs attached when a version tag (e.g. `v2.10.2`) is pushed

A separate `codeql.yml` workflow runs CodeQL security analysis on every push to `main`, every pull request, and weekly on a schedule.

---

## Build Add-ons

### With Eclipse

1. Clone https://github.com/Xyrio/RSSOwlnix-plugins-addons into `C:\rssowlnixprj\RSSOwlnix-plugins-addons\`
2. Import into Eclipse (see [Adding Source Code to Eclipse](#adding-source-code-to-eclipse))
3. Open a feature project and double-click `feature.xml`
4. Click **Export a deployable feature** (icon at top right)
5. Check one or more features
   - Directory: output path for the P2 repository
   - Options tab: Package as individual JAR archives: on | Generate p2 repository: on | Allow for binary cycles: on | rest off
6. Install from the output directory using `file:/C:/path/to/output`  see [How To Install Addons or Translations](How-To-Install-Addons-or-Translations)

### With Maven/Tycho

No build configuration exists for add-ons yet. Contributions welcome.

---

## Build Translations

### With Eclipse

1. Clone https://github.com/Xyrio/RSSOwlnix-plugins-translation into `C:\rssowlnixprj\RSSOwlnix-plugins-translation\`
2. Import into Eclipse (see [Adding Source Code to Eclipse](#adding-source-code-to-eclipse))
3. Follow the same steps as for add-ons above

### With Maven/Tycho

No build configuration exists for translations yet. Contributions welcome.


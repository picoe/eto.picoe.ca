---
title: "Publishing Your App"
weight: 6
aliases:
  - /docs/guides/publishing-your-app/
---

Eto.Forms can build installers for your app as part of a normal build. List the formats you want in your project, build, and the installers appear next to your build output. There are no installer projects to maintain, and most details come from the project properties you already have.

| Platform | Formats | Property | Build on |
| --- | --- | --- | --- |
| [Windows](./Windows) (Wpf, WinForms, Direct2D) | `msi`, `setup`, `msix` | `WindowsPackageFormats` | Windows |
| [Mac](./Mac) (Mac64) | `dmg`, `pkg` | `MacPackageFormats` | macOS |
| [Linux](./Linux) (Gtk) | `deb`, `rpm`, `tar.gz`, `appimage` | `LinuxPackageFormats` | Any OS for `deb` and `tar.gz`, Linux for `rpm` and `appimage` |

Each property only applies to its own platform, so with the template's single project you can set them all in one place and build each platform with `-p:BuildPlatform=<platform>` (see [Quick Start](../QuickStart#building-for-each-platform)):

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <WindowsPackageFormats>msi;setup</WindowsPackageFormats>
  <MacPackageFormats>dmg</MacPackageFormats>
  <LinuxPackageFormats>deb;rpm;appimage</LinuxPackageFormats>
</PropertyGroup>
```

```sh
dotnet build -c Release
```

## What goes into the installers

These usual project properties fill in the installers, so set them before you ship:

| Property | Used for |
| --- | --- |
| `Product` | The app's name in menus, shortcuts and Installed apps |
| `Version` | The installer's version, so a newer one replaces an older one |
| `Description` | The summary shown by the OS and software centres |
| `Company`, `Authors` | The publisher or maintainer |
| `ApplicationIcon` | The app's icon on Windows and Linux. On Mac, use `Icon.icns` in the bundle |
| `SelfContained` | Include .NET in the installer, so users don't need to install it |

Each platform's page lists the options for overriding these.

## Code signing

- **Windows**: sign with a code signing certificate so Windows shows who the app is from, instead of an "unknown publisher" warning. See [Windows code signing](./Windows#code-signing).
- **Mac**: macOS won't open an app from the internet unless it's signed and notarized by Apple. See [Mac code signing and notarization](./Mac#code-signing-and-notarization).
- **Linux**: packages aren't signed. Distro repositories and stores such as Flathub sign them when they publish.

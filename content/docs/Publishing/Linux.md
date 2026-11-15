---
title: "Linux"
weight: 3
---

Apps using the Gtk platform can build Linux packages by setting `LinuxPackageFormats`. They're created on Release builds, next to the build output:

```xml
<PropertyGroup>
  <LinuxPackageFormats>deb;rpm;tar.gz;appimage</LinuxPackageFormats>
</PropertyGroup>
```

Set `LinuxPackageOnBuild` to `False` to create them only when you want, with `dotnet build -c Release -t:LinuxPackage`.

## Formats

| Format | What users get | Build on |
| --- | --- | --- |
| `deb` | A package for Debian, Ubuntu and their derivatives. | Any OS |
| `rpm` | A package for Fedora, Red Hat and openSUSE. | Needs `rpmbuild` |
| `tar.gz` | A plain archive with a launcher script. | Any OS |
| `appimage` | A single file that runs on most distros without installing. | Linux, needs `appimagetool` |

If `rpmbuild` or `appimagetool` isn't installed, that format is skipped with a warning.

The `deb` and `rpm` install a launcher in `/usr/bin` and a `.desktop` file and icon, so the app shows up in the app menu with its icon.

## .NET and dependencies

By default the `deb`, `rpm` and `tar.gz` depend on the distro's .NET runtime package (`dotnet-runtime-X.Y`) and GTK 3, and work on any architecture. Set `LinuxPackageSelfContained` (or `SelfContained`) to include .NET in them instead. They're then built for each architecture in `LinuxPackageRuntimeIdentifiers`, e.g. `linux-x64;linux-arm64`, which defaults to the architecture of the machine you build on.

AppImages always include .NET, and are built for each of `LinuxPackageRuntimeIdentifiers`.

Add your own dependencies with `LinuxPackageDependency` items. Use `Format` when the package name differs between distros. For example, if you use `WebView`:

```xml
<ItemGroup>
  <LinuxPackageDependency Include="libwebkit2gtk-4.1-0" Format="deb" />
  <LinuxPackageDependency Include="webkit2gtk4.1" Format="rpm" />
</ItemGroup>
```

## Desktop integration

Set `LinuxAppId` to a reverse domain name such as `com.example.MyApp`. Desktops use it to match your app's windows to its `.desktop` file, so the right name and icon show in the dock and task switcher. It defaults to the assembly name.

The icon comes from `ApplicationIcon`, or `LinuxIcon` to use a different one. It can be a `.svg`, a `.png` (256x256 or larger is best), or an `.ico` with PNG images.

## Distributing outside packages

If you ship the build output folder yourself instead:

- Users need GTK 3, plus WebKitGTK if you use `WebView`, and the .NET runtime unless you publish with `--self-contained`.
- GNOME-based distros (such as Ubuntu and Fedora) only show your app's icon if you include a [.desktop file](https://specifications.freedesktop.org/desktop-entry-spec/latest/).
- If you build on Windows, the executable bit is lost, and users need to run `chmod +x MyApp` before it will start.

For a sandboxed app installed from a store such as Flathub, see [Flatpak's guide](https://docs.flatpak.org/en/latest/first-build.html).

## Options

All of these are optional.

| Property | What it does |
| --- | --- |
| `LinuxPackageName` | Name of the package, launcher (`/usr/bin/name`) and folder (`/usr/lib/name`). Defaults to the assembly name in lower case. |
| `LinuxPackageTitle` | Name shown in the app menu. Defaults to `Product`. |
| `LinuxPackageVersion` | Defaults to `Version`. |
| `LinuxPackageDescription` | Defaults to `Description`. The first line is the summary. |
| `LinuxPackageMaintainer` | `Name <email>` of who maintains the package. Defaults to `Authors`, then `Company`. |
| `LinuxPackageHomepage` | Defaults to `PackageProjectUrl`. |
| `LinuxPackageLicense` | Defaults to `PackageLicenseExpression`, or `Proprietary`. |
| `LinuxPackageOutputPath` | Where the packages are created. Defaults to the build output folder. |
| `LinuxPackageIncludeSymbols` | `True` to include `.pdb` files. |
| `LinuxDesktopFile` | Your own `.desktop` file to install instead of the generated one. Its `Exec` should be the package name. |
| `LinuxDesktopCategories` | [Menu categories](https://specifications.freedesktop.org/menu-spec/latest/category-registry.html) for the generated `.desktop` file. Defaults to `Utility`. |
| `LinuxMetainfoFile` | An AppStream metainfo file, which software centres use to describe the app. |
| `LinuxPackageDefaultDependencies` | `False` to leave out the .NET and GTK dependencies. |
| `LinuxRpmBuildPath`, `LinuxAppImageToolPath` | Paths to `rpmbuild` and `appimagetool`, if they aren't on your `PATH`. |

Items you can add:

| Item | What it does |
| --- | --- |
| `LinuxPackageDependency` | Extra package dependencies. Set `Format="deb"` or `Format="rpm"` when the name differs between distros. |
| `LinuxPackageContent` | Extra files to install. `TargetPath` is relative to the app folder; start it with `/` to place the file anywhere, e.g. `/usr/share/doc/myapp/README`. |

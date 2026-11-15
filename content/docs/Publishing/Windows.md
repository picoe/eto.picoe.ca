---
title: "Windows"
weight: 1
---

Apps using the Wpf, WinForms or Direct2D platforms can build Windows installers by setting `WindowsPackageFormats`:

```xml
<PropertyGroup Condition="'$(Configuration)' == 'Release'">
  <WindowsPackageFormats>msi;setup;msix</WindowsPackageFormats>
</PropertyGroup>
```

The installers are created on every build where `WindowsPackageFormats` is set, so set it only for the configurations that should have them, as above. Or set `WindowsPackageOnBuild` to `False` and create them when you want with `dotnet build -t:WindowsPackage`.

Everything is built with tools that come with Windows, so there's nothing else to install, but installers can only be created on Windows. To build the app itself on macOS or Linux, add `<EnableWindowsTargeting>true</EnableWindowsTargeting>` to your project.

## Formats

| Format | What users get |
| --- | --- |
| `msi` | A Windows Installer package with an install wizard in the user's language. It can show a license to accept and launch the app when done, adds a Start menu shortcut and an entry in Installed apps, and replaces older versions. If the .NET runtime the app needs is missing, it stops and links to the download. |
| `setup` | A small `Setup.exe` that downloads and installs the .NET runtime from Microsoft when it's missing, then installs the msi it contains. Arguments are passed on to the msi, e.g. `/quiet` or `INSTALLFOLDER=...`. |
| `msix` | A modern package for Windows 10 1809 and later. It installs for the current user with Windows' own dialog, uninstalls cleanly, only downloads what changed when updating, and can be submitted to the Microsoft Store. |

The msi installs for the current user into `%LocalAppData%\Programs` by default, without asking for admin rights. Set `WindowsPackageScope` to `perMachine` to install into Program Files for everyone. `/quiet` and `/passive` skip the wizard.

**msix notes:**

- It can't install .NET, so include it with `WindowsPackageSelfContained` (or `SelfContained`). You'll get a warning otherwise.
- Windows only installs it when it's signed with a certificate it trusts. An unsigned one can be installed for testing from an admin PowerShell with `Add-AppxPackage -AllowUnsigned`.
- With more than one architecture, the packages are combined into one `.msixbundle` that installs the right one.
- The app's folder is read-only, and its AppData and registry changes are removed with it.

## .NET and architectures

.NET apps get one installer per architecture in `WindowsPackageRuntimeIdentifiers`, e.g. `win-x64;win-arm64`. It defaults to the architecture of the machine you build on. .NET Framework apps get a single installer.

By default the installers use the .NET runtime installed on the user's machine, and `setup` installs it if it's missing. Set `WindowsPackageSelfContained` (or `SelfContained`) to include .NET in the installers instead, so `setup` isn't needed.

## Code signing

Signing shows users who the app is from instead of an "unknown publisher" warning. When a certificate is set, the app's executable and assembly are signed before packaging, then the msi, `Setup.exe` and msix.

Use one of:

- `WindowsSignCertificateFile` and `WindowsSignCertificatePassword` for a `.pfx` file. Keep the password out of your project file, e.g. in an environment variable.
- `WindowsSignCertificateThumbprint` for a certificate in your certificate store, such as one on a hardware token.
- `WindowsSignCommand` for your own command, e.g. for a cloud signing service such as Azure Trusted Signing. The files to sign are added to its end.

Also set `WindowsSignTimestampUrl` to your certificate provider's timestamp server, e.g. `http://timestamp.digicert.com`, so signatures stay valid after the certificate expires. Add other files to sign, such as your own libraries, with `WindowsPackageSignFile` items.

Signing needs `signtool.exe` from the Windows SDK.

## Options

All of these are optional.

| Property | What it does |
| --- | --- |
| `WindowsPackageName` | Start of the installers' file names. Defaults to the title without spaces. |
| `WindowsPackageTitle` | Name shown in Installed apps and on the shortcuts. Defaults to `Product`. |
| `WindowsPackageVersion` | Defaults to `Version`. Only the first three numbers are used, up to 255.255.65535. |
| `WindowsPackageManufacturer` | Publisher shown in Installed apps. Defaults to `Company`, then `Authors`. |
| `WindowsPackageDescription` | Defaults to `Description`. |
| `WindowsPackageUpgradeCode` | GUID that identifies the app across versions. Defaults to one made from the assembly name, so **set it before you ever rename the assembly**. |
| `WindowsPackageScope` | `perUser` (default) or `perMachine`. |
| `WindowsPackageInstallFolder` | Folder under Programs or Program Files, e.g. `My Company\My App`. Defaults to the title. |
| `WindowsPackageDesktopShortcut` | `True` to add a desktop shortcut as well as the Start menu one. |
| `WindowsPackageLicense` | License to accept in the msi's wizard: a `.rtf`, `.md` or `.txt` file, or a link to one. |
| `WindowsPackageImage` | Square `.ico` or `.png` logo shown in the wizard, and in the Start menu for the msix. Defaults to the app's icon. |
| `WindowsPackageLanguages` | Languages for the installers, e.g. `en-US;de-DE;ja-JP`. Defaults to all available. |
| `WindowsIcon` | `.ico` shown in Installed apps and for `Setup.exe`. Defaults to `ApplicationIcon`. |
| `WindowsPackageOutputPath` | Where the installers are created. Defaults to the build output folder. |
| `WindowsPackageIncludeSymbols` | `True` to include `.pdb` files. |
| `WindowsPackageCheckRuntime` | `False` to let the msi install even when the .NET runtime is missing. |
| `WindowsPackageIdentityName` | Name that identifies the msix. The Microsoft Store gives you one to use. |
| `WindowsPackagePublisher` | Publisher of the msix, matching the signing certificate's subject, e.g. `CN=My Company`. Read from the certificate when there is one, so only needed with `WindowsSignCommand` or for the Store. |

Items you can add:

| Item | What it does |
| --- | --- |
| `WindowsPackageContent` | Extra files to install. `TargetPath` is relative to the install folder. |
| `WindowsPackageSignFile` | Other installed files to sign, relative to the install folder. |
| `WindowsPackageStrings` | Change the installers' text or add languages, in the format of `WindowsPackage.strings.xml` from the Eto.Platform.Wpf, WinForms or Direct2D package. |

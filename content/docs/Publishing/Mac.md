---
title: "Mac"
weight: 2
aliases:
  - /docs/guides/mac-code-signing-and-notarization/
---

A Mac64 build creates an `.app` bundle in your output folder. Release builds include the .NET runtime so users don't need to install anything; set `<MacBundleDotNet>False</MacBundleDotNet>` to turn this off.

Mac64 apps can be built on any OS, but creating installers, signing and notarizing all need Xcode's command line tools, so they can only be done on a Mac.

> The installer, signing and notarization options on this page are for the Mac64 platform. The macOS platform (`net10.0-macos`) uses the .NET macOS SDK's own [signing and packaging options](https://github.com/dotnet/macios/blob/main/docs/building-apps/build-properties.md), such as `EnableCodeSigning`, `CodesignKey` and `CreatePackage`, instead.

## Installers

Set `MacPackageFormats` to create a `.dmg`, a `.pkg`, or both, next to the `.app`:

```xml
<PropertyGroup Condition="$([MSBuild]::IsOSPlatform(OSX)) AND '$(Configuration)' == 'Release'">
  <MacPackageFormats>dmg;pkg</MacPackageFormats>
</PropertyGroup>
```

| Format | What users get |
| --- | --- |
| `dmg` | A disk image that opens a Finder window with your app and a shortcut to Applications to drag it onto. The usual way to ship a Mac app. |
| `pkg` | An installer package that Installer.app runs to put the app in `/Applications`. Useful when you need an installer, e.g. for managed deployment. |

`EnableDmgBuild` still works, but is deprecated. It's the same as adding `dmg` to `MacPackageFormats`.

## Code signing and notarization

To give a Mac app to other people it needs to be code signed and [notarized](https://developer.apple.com/documentation/security/notarizing-macos-software-before-distribution) by Apple, otherwise macOS will refuse to open it. Eto.Forms can do both as part of your build:

1. Get an [Apple Developer account](https://developer.apple.com/programs/enroll/).
2. Install your **Developer ID Application** certificate in your keychain. To sign a `.pkg`, also install a **Developer ID Installer** certificate. On GitHub Actions, [`apple-actions/import-codesign-certs`](https://github.com/apple-actions/import-codesign-certs) works well.
3. Create an [app-specific password](https://account.apple.com/account/manage) for your Apple account.
4. Store your notarization credentials in the keychain under the name `AC_PASSWORD`:

    ```sh
    xcrun notarytool store-credentials "AC_PASSWORD" --apple-id "<your Apple ID>" --team-id "<your Team ID>" --password "<app-specific password>"
    ```

5. Turn it on in your `.csproj`:

    ```xml
    <PropertyGroup Condition="$([MSBuild]::IsOSPlatform(OSX)) AND '$(Configuration)' == 'Release'">
      <MacPackageFormats>dmg</MacPackageFormats>
      <EnableCodeSigning>True</EnableCodeSigning>
      <EnableNotarization>True</EnableNotarization>
    </PropertyGroup>
    ```

6. Build:

    ```sh
    dotnet build -c Release
    ```

The `.app` is signed first, so the `.dmg` and `.pkg` both contain a signed app. Then each installer is signed, sent to Apple to be notarized, and the result is stapled to it so it opens even when the user is offline.

### Running unsigned builds while testing

You don't need to sign or notarize to run your app during development. The example above only signs Release builds, so Debug builds are left alone.

**On the Mac that built it**, the `.app`, `.dmg` and `.pkg` all open normally. macOS only checks files that were downloaded, e.g. from a browser, AirDrop, chat apps, or your CI's build artifacts.

**On another Mac**, or after downloading a build, macOS says the app "can't be opened" or "is damaged". To run it anyway, do one of these:

- Clear the downloaded flag from the `.app`, `.dmg` or `.pkg` before opening it:

    ```sh
    xattr -dr com.apple.quarantine MyApp.app
    ```

- Try to open it once, then click **Open Anyway** in **System Settings › Privacy & Security**.
- Install a `.pkg` from the terminal, which skips the check:

    ```sh
    sudo installer -pkg MyApp.pkg -target /
    ```

### Testing signing

Notarizing can take several minutes, so to check signing on its own, turn notarization off for a build:

```sh
dotnet build -c Release -p:EnableNotarization=False
```

Then check the results:

| Command | What it tells you |
| --- | --- |
| `codesign --verify --deep --strict --verbose=2 MyApp.app` | The app's signature is valid and nothing in it changed after signing. |
| `spctl --assess --verbose MyApp.app` | Whether macOS will open the app when it's downloaded. Says `Unnotarized Developer ID` until it's notarized. |
| `spctl --assess --type install --verbose MyApp.pkg` | The same for a `.pkg`. |
| `xcrun stapler validate MyApp.dmg` | The notarization is stapled to the `.dmg` or `.pkg`, so it opens offline. |

To see what a user sees, upload the `.dmg` or `.pkg` somewhere and download it with a browser, or AirDrop it to another Mac.

## Options

All of these are optional.

### Signing and notarization

| Property | What it does |
| --- | --- |
| `CodeSigningKey` | Which certificate to sign the app and `.dmg` with, if you have more than one. Any part of its name, or its SHA-1. |
| `PkgCodeSigningKey` | Which certificate to sign the `.pkg` with. Any part of its name. Defaults to `Developer ID Installer`. |
| `CodeSignEntitlements` | Your own entitlements file for the app. |
| `NotarizationKeychainProfile` | The keychain profile from step 4, if you used a name other than `AC_PASSWORD`. |
| `NotarizationUserName`, `NotarizationPassword`, `NotarizationTeamID` | Notarization credentials to use instead of a keychain profile. |
| `EnableNotarizationStapler` | Set to `False` to skip waiting for notarization to finish. The app still opens for users who are online, but the build is much faster. |

### dmg

| Property | What it does |
| --- | --- |
| `DmgName` | File name of the `.dmg`. Defaults to the app's name. |
| `DmgVolumeName` | Name of the disk when it's opened. Defaults to `DmgName`. |
| `DmgOutputPath` | Where the `.dmg` is created. Defaults to the folder with the `.app`. |
| `DmgBeautify` | Set to `False` for a plain disk image without the background, icon layout and Applications shortcut. |
| `DmgBackgroundImage` | Your own background image, or `none`. |
| `DmgIconSize` | Size of the icons. Defaults to `72`. |
| `DmgBounds` | Finder window bounds as left, top, right, bottom. Defaults to `400, 100, 900, 430`. |
| `DmgAppLocation`, `DmgApplicationsShortcutLocation` | Where the app and Applications shortcut icons go, as x, y. |

### pkg

| Property | What it does |
| --- | --- |
| `PkgName` | File name of the `.pkg`. Defaults to the app's name. |
| `PkgOutputPath` | Where the `.pkg` is created. Defaults to the same folder as the `.dmg`. |
| `PkgInstallLocation` | Where the app is installed. Defaults to `/Applications`. |
| `PkgIdentifier` | Package identifier. Defaults to the app's `CFBundleIdentifier`. |
| `PkgVersion` | Defaults to the app's `CFBundleShortVersionString`, then `Version`. |
| `PkgBundleIsRelocatable` | `True` to update the app wherever the user moved it. Off by default, since the installer then also finds copies in build output folders and updates those instead. |

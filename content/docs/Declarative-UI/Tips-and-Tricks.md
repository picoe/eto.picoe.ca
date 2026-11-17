---
title: "Tips and Tricks"
weight: 5
aliases:
  - /docs/guides/xaml-tips-and-tricks/
---

## Images and other resources

To use an image in a view, embed it in your project and refer to it by its resource name:

1. Add the image to your project.
2. Set it as an **embedded resource**:

    ```xml
    <ItemGroup>
      <EmbeddedResource Include="Images\*.png" />
    </ItemGroup>
    ```

3. Use the `{Resource}` markup extension in a `.xeto` file, or a `resource:` value in either format:

    ```xml {title="MyForm.xeto"}
    <ImageView Image="{Resource MyApp.Images.Logo.png}" />
    <ImageView Image="{Resource MyApp.Images.Logo.png, MyOtherAssembly}" />
    ```

    ```json {title="MyForm.jeto"}
    { "$type": "ImageView", "Image": "resource:MyApp.Images.Logo.png, MyApp" }
    ```

The name is the one `Assembly.GetManifestResourceNames()` returns: usually the root namespace, then the folders, then the file name. With `{Resource}` you can leave out the assembly when the image is in the same assembly as the code behind. A `resource:` value always needs it.

To load from a file next to your app instead, use `{File logo.png}` or `file:logo.png`. Relative paths are from the app's resources folder, which is inside the `.app` bundle on Mac.

## Different values per platform

`{On}` picks a value for the platform or OS the app is running on, falling back to the first (default) value:

```xml
<StackLayout Padding="{On 10, Mac=20}" Spacing="{On 5, Wpf=4, Gtk=6}" />
<ButtonMenuItem Text="Preferences" Shortcut="{On Control+O, Mac=Application+Comma}" />
```

| Choose by | Values |
| --- | --- |
| Platform | `Wpf`, `WinForms`, `Gtk`, `Mac`, `Ios`, `Android` |
| Operating system | `Windows`, `Linux`, `Osx` |
| Kind of device | `Desktop`, `Mobile` |

The most specific match wins: platform, then OS, then kind of device, then the default. In `.jeto` files with `JetoReader`, write it as a string, e.g. `"Padding": "{On 10, Mac=20}"`.

For more than a value or two, use [styles](../../Guides/Styling) instead.

## Fonts

`{Font}` creates a font from a family, size, typeface, style or system font. Anything left out comes from the default system font:

```xml
<Label Font="{Font Helvetica, 14}" />
<Label Font="{Font Size=10, Style=Bold}" />
<Label Font="{Font SystemFont=Bold}" />
```

## Hot reload

Your views can update while the app is running when you save their `.xeto` or `.jeto` file. Turn it on when the app starts, e.g. only in debug builds:

```csharp {title="Program.cs"}
#if DEBUG
HotReloadService.Initialize();
#endif
new Application(Eto.Platform.Detect).Run(new MainForm());
```

When a file changes, its view is loaded again into the same object. To run your own code instead, e.g. to rebuild the view and set its `DataContext` again, add `[HotReload]` to the class with the name of the method to call:

```csharp
[HotReload(nameof(InitializeView))]
public partial class MainForm : Form
{
    public MainForm() => InitializeView();

    void InitializeView()
    {
        XamlReader.Load(this);
        DataContext = new MainViewModel();
    }
}
```

Views that are [compiled](../Compiling) switch to reading their file once it has been changed, so hot reload works for them too.

## Design-time data

Give a view a `d:DataContext` to fill its `{Binding}`s with sample data in the [live preview](../../DevExtensions/Live-Preview), and to get IntelliSense for binding paths. It's ignored when your app runs, and when compiled. See [Sample data in the preview](../../DevExtensions/Live-Preview#sample-data-in-the-preview) for examples.

## Sharing a view between classes

Each class loads the file named after it, but any class can load another view by its resource name:

```csharp
XamlReader.Load(this, "MyApp.Views.SharedLayout.xeto");
JetoReader.Load(this, "MyApp.Views.SharedLayout.jeto");
```

These are always read when loaded, as only a class's own file is [compiled](../Compiling) into it.

## F# and VB.NET

Views work the same way, but are always read when loaded, as [compiling](../Compiling) is C# only. The resource name of an embedded file is just its file name in these projects, so `MainForm.xeto` is found for any `MainForm` class.

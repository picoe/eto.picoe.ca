---
title: "Jeto with Eto.Serialization.Xaml"
weight: 4
---

`Eto.Serialization.Xaml` can load `.jeto` files with `JetoReader`, using the same engine as `.xeto` files. It reads the same files as `JsonReader` from `Eto.Serialization.Json`, and adds:

- [compiling](../Compiling) `.jeto` files into your code behind, with build errors for mistakes,
- generated fields for named controls,
- every [markup extension](../Xeto#markup-extensions) Xeto has, e.g. `{On}`, `{Font}`, `{Resource}` and `{x:Static}`,
- the `local:` prefix for your own types,
- no dependency on Newtonsoft.Json.

This needs Eto.Forms 2.14 or newer.

## Setting it up

1. Reference `Eto.Serialization.Xaml`, and remove `Eto.Serialization.Json` if nothing else uses it:

    ```sh
    dotnet add package Eto.Serialization.Xaml
    dotnet remove package Eto.Serialization.Json
    ```

2. Turn on `.jeto` files, and optionally compile them:

    ```xml
    <PropertyGroup>
      <EtoXamlJeto>True</EtoXamlJeto>
      <EtoXamlCodeGen>True</EtoXamlCodeGen>
    </PropertyGroup>
    ```

    `EtoXamlJeto` embeds your `.jeto` files, which `Eto.Serialization.Json` used to do.

3. In each code behind, load with `JetoReader` and make the class `partial`:

    ```csharp {title="MainForm.jeto.cs"}
    using Eto.Forms;
    using Eto.Serialization.Xaml; // was Eto.Serialization.Json

    public partial class MainForm : Form
    {
        public MainForm()
        {
            JetoReader.Load(this); // was JsonReader.Load(this)
        }
    }
    ```

That's it. The `.jeto` files themselves don't need to change.

## Differences from JsonReader

| | `JsonReader` | `JetoReader` |
| --- | --- | --- |
| Package | `Eto.Serialization.Json` | `Eto.Serialization.Xaml` |
| Compiling | No | Yes, with `EtoXamlCodeGen` |
| Generated fields | No | Yes, for `partial` classes |
| `$name` | Sets the field | Sets the field and the control's `ID` |
| Markup extensions | `{Binding}`, `{StaticResource}` in a binding's converter, `{x:Reference}` | All of them |
| Your own types | `"MyApp.MyControl, MyApp"` | `"local:MyControl"`, or the full name |
| Extra namespaces | `NamespaceManager` | `XamlReaderSettings` |
| Files looked for | `.jeto`, then `.json` | `.jeto` |

If you name a resource `.json`, rename it to `.jeto` or load it by name with `JetoReader.Load(this, "MyApp.MainForm.json")`.

## Using both formats

One project can mix `.xeto` and `.jeto` files: load each with `XamlReader` or `JetoReader` as it suits. Both are compiled the same way, and share the same [project settings](../Compiling#project-settings).

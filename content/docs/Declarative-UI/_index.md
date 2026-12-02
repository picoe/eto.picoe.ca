---
title: "Declarative UI"
weight: 5
---

Instead of building your UI step by step in code, you can declare what it looks like in a file and keep only the logic in C#. Eto.Forms supports two formats, Xeto and Jeto:

| Format | Extension | Looks like |
| --- | --- | --- |
| **Xeto** | `.xeto` | XAML, similar to WPF or Avalonia |
| **Jeto** | `.jeto` | JSON, with shortcuts for layouts and lists |

Each file sits next to a code behind class of the same name, e.g. `MainForm.xeto` and `MainForm.xeto.cs`. The file describes the controls, and the class handles events and anything that needs code:

{{< code-tabs >}}

```xaml {title="MainForm.xeto"}
<Form xmlns="http://schema.picoe.ca/eto.forms"
      xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
      Title="Hello" Padding="10">
  <StackLayout Spacing="5">
    <TextBox x:Name="nameBox" PlaceholderText="Your name" />
    <Button Text="Say Hello" Click="HandleSayHello" />
  </StackLayout>
</Form>
```

```csharp {tab="xaml" title="MainForm.xeto.cs"}
using Eto.Forms;
using Eto.Serialization.Xaml;

public partial class MainForm : Form
{
    public MainForm()
    {
        XamlReader.Load(this);
    }

    void HandleSayHello(object sender, EventArgs e)
    {
        MessageBox.Show(this, $"Hello, {nameBox.Text}!");
    }
}
```

```json {title="MainForm.jeto"}
{
  "$type": "Form",
  "Title": "Hello",
  "Padding": "10",
  "Content": {
    "$type": "StackLayout",
    "Spacing": "5",
    "Items": [
      { "$type": "TextBox", "$name": "nameBox", "PlaceholderText": "Your name" },
      { "$type": "Button", "Text": "Say Hello", "Click": "HandleSayHello" }
    ]
  }
}
```

```csharp {tab="json" title="MainForm.jeto.cs"}
using Eto.Forms;
using Eto.Serialization.Xaml;

public partial class MainForm : Form
{
    public MainForm()
    {
        JetoReader.Load(this);
    }

    void HandleSayHello(object sender, EventArgs e)
    {
        MessageBox.Show(this, $"Hello, {nameBox.Text}!");
    }
}
```

{{< /code-tabs >}}

The [project templates](../QuickStart) can create either kind for you with `dotnet new etoapp -m xaml` or `-m json`, and the [developer extensions](../DevExtensions) give you a live preview and IntelliSense while you edit them.

## Packages

| Package | Loads | Notes |
| --- | --- | --- |
| `Eto.Serialization.Xaml` | `.xeto` with `XamlReader`, and `.jeto` with `JetoReader` | Can [compile](./Compiling) both formats into your code behind |
| `Eto.Serialization.Json` | `.jeto` with `JsonReader` | The original JSON loader, built on Newtonsoft.Json |

`Eto.Serialization.Xaml` can now load and compile `.jeto` files too, with more features than `Eto.Serialization.Json`. See [Jeto with Eto.Serialization.Xaml](./Jeto-with-Xaml) to switch.

## How a view is found

Calling `XamlReader.Load(this)` (or `JetoReader.Load(this)` / `JsonReader.Load(this)`) loads the embedded resource named after the class, e.g. `MyApp.Views.MainForm.xeto` for the class `MyApp.Views.MainForm`. The packages embed every `.xeto` (and `.jeto`) file in your project for you, so this works as long as:

- the file's folder matches the class's namespace, the same way Visual Studio names resources, and
- the file and class have the same name.

F# and VB.NET projects don't put the folder in resource names, so the loaders also look for just the class name, e.g. `MainForm.xeto`.

To load a different resource or a stream instead, pass it in:

```csharp
XamlReader.Load(this, "MyApp.Views.SharedLayout.xeto");
XamlReader.Load(myStream, this);
```

## Named controls and events

- Give a control an `x:Name` (or `ID`) in Xeto, or a `$name` in Jeto, to use it from the code behind. It's set to a field or property of the same name, and also becomes the control's `ID`.
- Set an event to the name of a method in the code behind, e.g. `Click="HandleClick"`. The method can be private.

When the class is `partial`, Eto.Serialization.Xaml declares the fields for named controls for you, so you don't need to write them. Declare one yourself when you want it to be a property, or to have a different access.

## In this section

- [Xeto (XAML)](./Xeto) – Syntax, namespaces and markup extensions for `.xeto` files.
- [Jeto (JSON)](./Jeto) – Syntax and shortcuts for `.jeto` files.
- [Compiling](./Compiling) – Turn your views into code at build time, and the project settings that control it.
- [Jeto with Eto.Serialization.Xaml](./Jeto-with-Xaml) – Load and compile `.jeto` files with `JetoReader`, and switching from `Eto.Serialization.Json`.
- [Tips and Tricks](./Tips-and-Tricks) – Images, platform-specific values, fonts, hot reload and design-time data.

---
title: "Compiling"
weight: 3
---

By default, `.xeto` and `.jeto` files are embedded in your app and read each time a view is created. `Eto.Serialization.Xaml` can instead compile them into C# when you build, so:

- views load faster, as there's nothing to read or look up by reflection when they're created,
- mistakes such as a misspelled property, a missing event handler or a bad value are **build errors**, with the file and line, instead of exceptions when the view opens, and
- `{Binding}` uses the control's own typed bindings (e.g. `TextBox.TextBinding`) where it can.

Your code doesn't change: `XamlReader.Load(this)` and `JetoReader.Load(this)` run the compiled code when there is some, and read the file when there isn't.

Compiling needs Eto.Forms 2.14 or newer, and works in C# projects only. In F# and VB.NET projects the files are always read when loaded.

## Turning it on

1. Reference the `Eto.Serialization.Xaml` package.
2. Set `EtoXamlCodeGen` in your project:

    ```xml
    <PropertyGroup>
      <EtoXamlCodeGen>True</EtoXamlCodeGen>
      <!-- also embed and compile .jeto files, see "Jeto with Eto.Serialization.Xaml" -->
      <EtoXamlJeto>True</EtoXamlJeto>
    </PropertyGroup>
    ```

3. Make each code behind class `partial`:

    ```csharp
    public partial class MainForm : Form
    {
        public MainForm()
        {
            XamlReader.Load(this);
        }
    }
    ```

    A class that isn't `partial` gets a build warning, and its file is read when loaded as before.

The files are still embedded, so the [live preview](../../DevExtensions/Live-Preview) and [hot reload](../Tips-and-Tricks#hot-reload) keep working.

## Project settings

| Setting | Default | What it does |
| --- | --- | --- |
| `EtoXamlCodeGen` | `False` | Compile `.xeto` (and `.jeto`, with `EtoXamlJeto`) files |
| `EtoXamlJeto` | `False` | Embed `.jeto` files for `JetoReader`, and compile them when `EtoXamlCodeGen` is on |
| `EtoXamlFieldModifier` | `private` | Access of the fields generated for named controls, e.g. `protected` or `internal` |

### Choosing files

Set `XamlCodeGen` on a file to compile it, or not, whatever `EtoXamlCodeGen` says. Include the file yourself to set it, and the package won't include it again:

```xml
<ItemGroup>
  <!-- read at runtime, even though EtoXamlCodeGen is on -->
  <EmbeddedResource Include="Views\DynamicView.xeto" XamlCodeGen="False" />
  <!-- compiled, even though EtoXamlCodeGen is off -->
  <EmbeddedResource Include="Views\MainForm.xeto" XamlCodeGen="True" />
</ItemGroup>
```

### Which class a file belongs to

A file compiles into the class declared in its code behind file, e.g. `MainForm.xeto.cs`. Without one, the class is the file's resource name, e.g. `Views/MainForm.xeto` in a project with the root namespace `MyApp` compiles into `MyApp.Views.MainForm`.

## Fields for named controls

When the class is `partial`, a field is generated for every control with an `x:Name`, `ID` or `$name` that the class doesn't already have, so you can use it straight away:

```xml {title="MainForm.xeto"}
<TextBox x:Name="nameBox" />
```

```csharp {title="MainForm.xeto.cs"}
void HandleSayHello(object sender, EventArgs e)
{
    MessageBox.Show(this, nameBox.Text); // no need to declare nameBox
}
```

This happens whether or not the file is compiled. For `.jeto` files it needs `EtoXamlJeto` set to `True`. To change the field's access, set `EtoXamlFieldModifier` for the whole project, or `x:FieldModifier` on one control (`public`, `protected`, `internal` or `private`). To make it a property, or anything else, declare it yourself and no field is generated.

If the IDE doesn't see a new field until you build, the [VS Code extension](../../DevExtensions/VS-Code) reruns the generators each time you save, with `eto.rerunSourceGeneratorsOnSave`.

## When the file is read instead

Even when a view is compiled, its file is read when it's loaded:

- in the [live preview](../../DevExtensions/Live-Preview),
- with [hot reload](../Tips-and-Tricks#hot-reload), once the file has been changed,
- when you pass `XamlReaderSettings`, or load from a stream or a named resource.

So keep loading through `XamlReader.Load(this)` or `JetoReader.Load(this)`, rather than calling the generated code yourself.

## Build errors

Errors are reported as `ETOXAML001`, and warnings as `ETOXAML002`, pointing at the line in your file. Common ones:

| Message | Fix |
| --- | --- |
| `'MyApp.MainForm' must be partial for its XAML to be compiled` | Add `partial` to the class |
| `'Button' does not have a member named 'Txt'` | Fix the property name |
| `Event handler 'HandleClick' was not found on 'MyApp.MainForm'` | Add the method to the code behind, or fix its name |
| `'MyApp.MainForm' must derive from 'Eto.Forms.Dialog'` | The file's root type and the class's base type must match |
| `StaticResource 'key' was not found and will be null` | Add the object to `Properties` of the control or a parent |
| `x:... is not supported and was ignored` | That directive only works when read at runtime |

## Your own markup extensions

Markup extensions you write still work when compiled, by calling `ProvideValue` when the view is created. To have the compiler call a static method instead, add `[XamlCodeGen]` from `Portable.Xaml.Markup`. The method's parameters are matched to the extension's properties by name:

```csharp
[XamlCodeGen(nameof(Provide))]
public class TranslateExtension : MarkupExtension
{
    public string Key { get; set; }

    public override object ProvideValue(IServiceProvider serviceProvider) => Strings.Get(Key);

    public static string Provide(string key) => Strings.Get(key);
}
```

On other types, `[XamlCodeGen]` names a static method that takes the attribute's text and returns the value, like a type converter.

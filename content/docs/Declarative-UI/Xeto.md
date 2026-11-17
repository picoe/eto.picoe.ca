---
title: "Xeto (XAML)"
weight: 1
---

`.xeto` files are XAML, loaded with `XamlReader` from the `Eto.Serialization.Xaml` package. If you know XAML from WPF, Avalonia or MAUI, most of it will look familiar, but the elements are Eto.Forms controls and layouts.

```xml {title="MyPanel.xeto"}
<?xml version="1.0" encoding="UTF-8"?>
<Panel
  xmlns="http://schema.picoe.ca/eto.forms"
  xmlns:x="http://schemas.microsoft.com/winfx/2006/xaml"
  xmlns:local="clr-namespace:MyApp;assembly=MyApp"
  Padding="10">
  <TableLayout Spacing="5,5">
    <TableRow>
      <Label>Name</Label>
      <TextBox x:Name="nameBox" Text="{Binding Name}" />
    </TableRow>
    <TableRow>
      <TableCell ScaleWidth="True">
        <Button Text="Save" Click="HandleSave" />
      </TableCell>
      <local:MyCustomControl />
    </TableRow>
    <TableRow ScaleHeight="True" />
  </TableLayout>
</Panel>
```

## Namespaces

The first three prefixes are always available, so their `xmlns` declarations are optional. Keep them if you want other XAML editors to understand the file.

| Prefix | Namespace | For |
| --- | --- | --- |
| *(default)* | `http://schema.picoe.ca/eto.forms` | Eto.Forms controls, layouts and markup extensions |
| `x` | `http://schemas.microsoft.com/winfx/2006/xaml` | `x:Name`, `x:Key`, `x:Static`, `x:Type` and so on |
| `local` | `clr-namespace:<your class's namespace>` | Your own controls and classes |
| `d` | `http://schema.picoe.ca/eto.forms/design` | Values only used by the preview, see [design-time data](../Tips-and-Tricks#design-time-data). Must be declared. |

`Eto.Drawing` types such as `SystemColors` aren't in the default namespace, so declare `xmlns:drawing="clr-namespace:Eto.Drawing;assembly=Eto"` to use them. Declare any other namespace the usual XAML way, e.g. `xmlns:c="clr-namespace:MyApp.Controls;assembly=MyApp.Controls"`. To make extra prefixes available in every file, pass them in `XamlReaderSettings`:

```csharp
var settings = new XamlReaderSettings();
settings.Namespaces["c"] = "clr-namespace:MyApp.Controls;assembly=MyApp.Controls";
XamlReader.Load(this, settings);
```

Passing settings always reads the file at runtime, even when it's [compiled](../Compiling).

## Content and layouts

Child elements go into the control's main content, e.g. a `Panel`'s `Content`, a `TableRow`'s cells, or a `StackLayout`'s items. A `Label` can take its text as content, `<Label>Name</Label>`.

Other properties use property elements:

```xml
<Form>
  <Form.Menu>
    <MenuBar>
      <SubMenuItem Text="&amp;File">
        <ButtonMenuItem Text="Quit" Shortcut="CommonModifier+Q" Click="HandleQuit" />
      </SubMenuItem>
    </MenuBar>
  </Form.Menu>
  <!-- Content -->
</Form>
```

- **TableLayout**: wrap a control in a `TableCell` to set `ScaleWidth`, and give a `TableRow` `ScaleHeight="True"` to let it grow. An empty `<TableRow />` fills the remaining space.
- **StackLayout**: wrap a control in a `StackLayoutItem` to set `Expand` or `HorizontalAlignment`/`VerticalAlignment`.
- **PixelLayout**: place controls with the attached property `PixelLayout.Location="10, 20"`.

## Values

Most values are written as you'd expect, e.g. `Checked="True"`, `Orientation="Horizontal"` or `TextColor="Red"`. Some Eto types take a short form:

| Type | Form | Example |
| --- | --- | --- |
| `Size`, `SizeF` | `size` or `width, height` | `Size="100"`, `Spacing="5, 5"` |
| `Padding` | `all`, `horizontal, vertical` or `left, top, right, bottom` | `Padding="10"`, `Padding="10, 5"` |
| `Point`, `PointF` | `x, y` | `PixelLayout.Location="3, 4"` |
| `Rectangle`, `RectangleF` | `x, y, width, height` | `"0, 0, 100, 50"` |
| `Color` | name, `#RRGGBB`, `#AARRGGBB` or `red, green, blue` | `BackgroundColor="#80FF0000"` |
| `Keys` | keys joined with `+` | `Shortcut="CommonModifier+Q"` |
| `Image`, `Icon` | `resource:` or `file:` | see [images](../Tips-and-Tricks#images-and-other-resources) |

## Markup extensions

| Extension | Use | Example |
| --- | --- | --- |
| `{Binding}` | Bind to the `DataContext`. Takes `Path`, `Mode`, `Converter`, `ConverterParameter` and `ConverterCulture`. See [Data Binding](../../Guides/Data-Binding). | `Text="{Binding Name, Mode=OneWay}"` |
| `{On}` | A different value per platform or OS | `Padding="{On 5, Mac=10}"` |
| `{Font}` | A font by family, size, typeface, style or system font | `Font="{Font Arial, 12, Style=Bold}"` |
| `{Resource}` | An embedded resource, e.g. an image | `Image="{Resource MyApp.Logo.png}"` |
| `{File}` | A file, relative to the app's resources folder | `Image="{File logo.png}"` |
| `{StaticResource}` | An object from the `Properties` of this control or a parent | `Converter={StaticResource myConverter}` |
| `{x:Static}` | A static field or property | `TextColor="{x:Static drawing:SystemColors.Highlight}"` |
| `{x:Type}` | A type | `{x:Type local:MyModel}` |
| `{x:Reference}` | Another named object in the file | `Controller="{x:Reference firstRadio}"` |

Use `{}` at the start of a value to write text that starts with `{`, e.g. `Text="{}{not a binding}"`.

### Resources with StaticResource

Objects in a control's `Properties` can be shared by anything inside it, using `x:Key` to name them:

```xml
<Panel>
  <Panel.Properties>
    <local:UpperCaseConverter x:Key="upper" />
  </Panel.Properties>
  <Label Text="{Binding Name, Converter={StaticResource upper}}" />
</Panel>
```

## Named controls

`x:Name` and `ID` do the same thing: they set the control's `ID`, and the field or property of that name in the code behind. When the class is `partial`, the field is generated for you if you haven't declared one. `x:FieldModifier` sets its access:

```xml
<TextBox x:Name="nameBox" x:FieldModifier="public" />
```

See [Compiling](../Compiling#fields-for-named-controls) for how to change the default access.

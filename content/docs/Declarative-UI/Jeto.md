---
title: "Jeto (JSON)"
weight: 2
---

`.jeto` files describe your UI in JSON. They can be loaded by `JetoReader` from `Eto.Serialization.Xaml` (recommended, see [Jeto with Eto.Serialization.Xaml](../Jeto-with-Xaml)), or `JsonReader` from `Eto.Serialization.Json`. Both read the same files.

```json {title="MyPanel.jeto"}
{
  // the root's type comes from the class it's loaded into
  "Padding": "10",
  "Content": {
    "$type": "TableLayout",
    "Spacing": "5,5",
    "Rows": [
      [ "Name", { "$type": "TextBox", "$name": "nameBox", "Text": "{Binding Name}" } ],
      [ { "ScaleWidth": true, "Control": { "$type": "Button", "Text": "Save", "Click": "HandleSave" } }, null ],
      null
    ]
  }
}
```

## Objects and types

- `"$type"` names the type of an object, e.g. `"TextBox"`. Leave it out where the property already says what it is, such as a `TableCell` in a row, or the root object when loading into an existing class.
- Eto.Forms types need no prefix. Use `drawing:` for `Eto.Drawing` types, and `local:` for your own types (with `JetoReader`), or give the full name, e.g. `"MyApp.MyControl, MyApp"`.
- Properties are set by name, with the same value forms as in [Xeto](../Xeto#values), e.g. `"Spacing": "5,5"` or `"TextColor": "Red"`. Numbers and booleans can be written as plain JSON values.
- Set an event to the name of a method in the code behind, e.g. `"Click": "HandleClick"`.

The JSON is relaxed: comments, unquoted property names, single quotes and trailing commas are all allowed.

## Names and references

- `"$name"` names an object, so the code behind can use it as a field, the same as `x:Name` in Xeto. With `JetoReader` it also sets the control's `ID`; with `JsonReader` it doesn't.
- `"$ref"` refers to a named object, e.g. to share a `RadioButton` controller:

```json
[
  { "$type": "RadioButton", "$name": "first", "Text": "Option 1" },
  { "$type": "RadioButton", "Text": "Option 2", "Controller": { "$ref": "first" } }
]
```

## Shortcuts

Jeto files can leave out a lot of the structure that Xeto needs:

| Where | Write | Means |
| --- | --- | --- |
| `TableLayout` rows | `[ ... ]` | A `TableRow` with those cells |
| `TableLayout` cells | `"Text"` | A `Label` with that text |
| | `{ "Control": ..., "ScaleWidth": true }` | A `TableCell` |
| | `[ [ ... ], [ ... ] ]` | A nested `TableLayout` with those rows |
| | `null` | An empty row or cell, useful to take up leftover space |
| `StackLayout` items | `"Text"` | A `Label` |
| | `{ "Control": ..., "Expand": true }` | A `StackLayoutItem` |
| `DynamicLayout` rows | `{ "Rows": [ ... ] }` / `{ "Control": ... }` | A `DynamicTable` / `DynamicControl` |
| List items, e.g. `DropDown` | `"One"` or `{ "Text": "Two", "Key": "2" }` | A `ListItem` |

## Markup extensions

Strings that look like markup extensions are read as one, the same as in Xeto:

```json
{ "$type": "TextBox", "Text": "{Binding Name, Mode=OneWay}" }
```

Start a string with `{}` when it's plain text that starts with `{`, e.g. `"{}{not a binding}"`.

`JetoReader` supports [every markup extension Xeto does](../Xeto#markup-extensions), such as `{On}`, `{Font}` and `{x:Static}`. `JsonReader` only supports `{Binding}` (with `{StaticResource}` for its converter) and `{x:Reference}`.

## Resources

Objects in `Properties` can be used with `{StaticResource}`:

```json
{
  "Properties": {
    "upper": { "$type": "local:UpperCaseConverter" }
  },
  "Content": { "$type": "Label", "Text": "{Binding Name, Converter={StaticResource upper}}" }
}
```

For images, use a `resource:` or `file:` value, see [images and other resources](../Tips-and-Tricks#images-and-other-resources).

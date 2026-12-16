# Mendix for Visual Studio Code

This is a Visual Studio Code extension that provides preview and viewing capabilities for Mendix Widget XML and MPK files, along with Mendix Widget XML editing assistance.

## Features

Side Preview: View Mendix Pluggable Widget definitions alongside the editor; the live preview updates automatically when the XML is modified.

MPK Package Viewer: Open .mpk files to browse the widget definitions inside the package, with support for switching between multiple widgets in the package.

Mendix Widget Editor: Use the extension-provided Mendix Widget Editor via "Reopen Editor With..." to preview and edit.

XML Editing Assistance: Recognizes Mendix Widget XML and provides element, attribute, and value completion based on the XSD shipped with the extension, tag closing, and XML formatting.

Code Snippets: Provides XML snippets for Mendix Widget definitions, package.xml, pluggable widget properties, and systemProperty, among others.

Theme Adaptation: The MPK viewer prefers widget icons that match the current VS Code theme and falls back to default icons when available.

The preview and viewers are intended for inspecting Widget definitions; they do not run Mendix applications or actually render Widgets.

## Supported Files

| File | Purpose |
| --- | --- |
| Mendix Widget XML `.xml` | Side preview, XML completion, and formatting; can also be opened with the extension-provided Mendix Widget Editor |
| Mendix Widget Pack `.mpk` | View widget definitions in the package and the list of widgets inside the package |

The extension identifies Widget XML through the <widget> element in the XML and the Mendix Pluggable Widget namespace. The default namespace is http://www.mendix.com/widget/1.0/, which can be changed via widgetXml.namespace.xmlns.

## Usage

### Previewing Widget XML

1. Open a Widget's .xml definition file in VS Code.

2. Run Mendix: Mendix Widget Preview from the Command Palette, or click the preview command in the editor title bar/context menu.

3. The preview appears alongside the editor. After saving or editing the XML, the preview content updates automatically.

Keybindings: Ctrl+Shift+Alt+W on Windows/Linux; Cmd+Shift+Alt+W on macOS.

To open the preview automatically, set widgetXml.visualizer.autoOpen to true.

### Viewing MPK

Simply open an .mpk file to use the Mendix MPK Viewer. For packages containing multiple widgets, you can select the widget to view in the viewer.

### Using the XML Editor

Run Reopen Editor With... on an .xml file, then select Mendix Widget Editor. This editor is a read-only viewer; to edit the source XML, use a regular text editor.

## Commands

| Command in Command Palette | Description |
| --- | --- |
| `Mendix: Mendix Widget Preview` | Open a side preview of the current Mendix Widget XML |
| `Mendix: Reopen Editor With...` | Reopen the current file with the Mendix Widget Editor |
| `Mendix: Refresh` | Refresh the current Widget preview or MPK viewer |

## XML Snippets

In a Mendix Widget XML file, type a snippet prefix and select the corresponding snippet from the IntelliSense suggestions. Common prefixes include:

| Prefix | Content |
| --- | --- |
| `mxwidget` | Mendix Widget definition XML skeleton |
| `mxpackage` | Mendix package.xml skeleton |
| `pprop-*` | Mendix Pluggable widget properties, e.g. pprop-string, pprop-boolean, pprop-enum, pprop-datasource, etc. |
| `sprop-*` | systemProperty, e.g. sprop-label, sprop-name, sprop-visibility, etc. |

Snippets are also provided for legacy Widget XML attributes, property types, and other common XML structures.

## Extension Settings

Search for widgetXml in VS Code settings to modify the following options:

| Setting | Default | Description |
| --- | --- | --- |
| `widgetXml.visualizer.autoOpen` | `false` | Automatically open the side preview when opening or switching to a Mendix Widget XML |
| `widgetXml.namespace.xmlns` | [xmlns](http://www.mendix.com/widget/1.0/) | Namespace used to identify Mendix Widget XML |
| `widgetXml.format.collapseContent` | `true` | Collapse plain text content into a single line when formatting |
| `widgetXml.format.spaceBeforeSelfClosing` | `false` | Controls whether a space is kept before the / in self-closing tags |
| `widgetXml.format.forceSelfClosingEmptyTag` | `false` | Whether to force empty tags to be formatted as self-closing tags |
| `widgetXml.format.attributeQuotes` | `double` | Quote style for attribute values; can be double or single |

Formatting options support resource-level configuration. Use VS Code's Format Document command to format Widget XML.

## Installation

If the extension has been published to the extension marketplace you use, search for and install it in the VS Code Extensions view; alternatively, select Install from VSIX... in VS Code to install a .vsix file.

## Limitations

* Visual Studio Code 1.146.0 or later (the minimum compatible version declared by the extension)

* The extension only recognizes a file as Mendix Widget XML if the XML document root contains a <widget> element and the configured Mendix Widget namespace.

* The MPK viewer requires valid widget definition files and corresponding paths in the package; corrupted or structurally incomplete packages cannot be displayed properly.

* The MPK viewer and Mendix Widget Editor are for read-only viewing and do not modify MPK packages or XML files.

* XML files larger than 2 MB skip formatting to avoid stalling the extension host.

## Contributing

Issues and Pull Requests are welcome.

## License

Copyright © [yanhuaiwen]. All rights reserved.

Licensed under the [MIT](./LICENSE.txt) license.

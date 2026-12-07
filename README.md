# GM Code Reformatter — plugin for the GameMaker IDE

![GM Code Reformatter](images/gm-reformatter-logo.png)

> [!TIP]
> If you like this plugin, please consider donating - the money goes into the non-commercial website gmclan.org.
>
> [![Ko-fi](https://ko-fi.com/img/githubbutton_sm.svg)](https://ko-fi.com/gnysek)
> [![Buy me a coffee](https://img.shields.io/badge/%E2%98%95%20Buy%20me%20a%20coffee%20-%20buycoffe.to-FFDD00?style=for-the-badge)](https://buycoffee.to/gnysek)

A code reformatter for **Code Editor 2** and the older **Code Editor 1** in the **GameMaker LTS 2026 IDE**. Made by [gmclan.org](https://github.com/gmclan-org).

**Over 55 options** to make GML look the way you want: spacing, indentation, braces, `switch`, call and function wrapping, `struct` and array layout, `///` JSDoc tags and more. Every option has a live preview.

![Expand to lines](images/expand-to-lines-before.png)

> [!IMPORTANT]
> This is an unofficial plugin. It is not affiliated with or endorsed by YoYo Games. If you hit a problem, disable the plugin first and report it to YoYo Games only if it still happens without it.

> [!IMPORTANT]
> Transparency notice: this plugin was made with help of AI, but QA is always made by human.

## Contents

- [What does it add?](#what-does-it-add)
- [Usage](#usage)
- [Requirements](#requirements)
- [Installation](#installation)
- [Uninstalling](#uninstalling)
- [Features in detail](FEATURES.md)
- [Before and after examples](EXAMPLES.md)
- [Bug reports](#bug-reports)
- [Changelog](CHANGELOG.md)

## What does it add?

_Screenshots and a description of every option are in [FEATURES.md](FEATURES.md)._

**Code Editor 2 and Code Editor 1** _(the editor you have switched on)_

- **Reformat document or selection** _(`Ctrl+Alt+F`, or the editor's context menu)_ — rewrites the code according to your settings.
- **Code actions** _(`Alt+Enter` in Code Editor 2, `Ctrl+Alt+Q` in Code Editor 1)_ — reformat, expand, collapse or align the struct or array under the caret, and expand or collapse arguments and parameters.
- **Reformat on save and build** _(optional, off by default)_ — reformats changed, open code right before the project is saved.
- **`@formatter off` / `on`** — comments which protect your own layout.

**Preferences** _(File > Preferences > Code Editor 2 > Reformatter, or File > Preferences > Text Editors > Reformatter (Beta) with Code Editor 1)_

- [**General**](FEATURES.md#general) — reformat on save, missing `( )` around conditions, missing `;` after `return`, `exit`, `break` and `continue`, alignment of `=`, empty lines at the start and end of a file.
- [**Tabs & Indents**](FEATURES.md#tabs--indents) — tabs or spaces, reindenting by nesting, brace style.
- [**Spaces**](FEATURES.md#spaces) — spaces around operators, commas and brackets, blank lines.
- [**Functions**](FEATURES.md#functions) — wrapping and layout of definitions and calls, spacing of `///` JSDoc tags.
- [**Switch**](FEATURES.md#switch) — indents of `case`, one-line cases, placement of `break`.
- [**Structs & Arrays**](FEATURES.md#structs--arrays) — multiline and one-line literals, nested literals, trailing commas, field alignment.

Every tab shows a preview of a code sample, which follows your choices. With Code Editor 1 the preview is a Code Editor 1 panel with the whitespace shown faintly. [More on Code Editor 1](FEATURES.md#code-editor-1).

## Usage

| Action | How |
| --- | --- |
| Reformat the selection, or the whole document without one | `Ctrl+Alt+F`, or **Reformat code** in the context menu |
| Show actions for the code under the caret | `Alt+Enter` in Code Editor 2, `Ctrl+Alt+Q` in Code Editor 1 |
| Open the settings | **Code Reformatter settings...** in the Edit menu shown while a Code Editor 2 editor has focus, or from File > Preferences |

The hotkeys can be rebound in GameMaker's keyboard shortcut preferences (the **Code Reformatter (Beta)** group). Code Editor 1 does not pass a bare `Alt+key` to plugins, which is why its actions have their own hotkey.

Code which does not parse (has syntax errors) is left unchanged. A reformat is a single undo step.

## Requirements

- **GameMaker LTS 2026** IDE, with Code Editor 2 or Code Editor 1 (support for it is new in v0.2.0)

## Installation

The plugin is installed with GMPM (GameMaker's Package Manager).

**If you haven't added the gmpm.gmclan.org package source yet**

1. In GameMaker click `Tools > Package Manager`.
2. Click `Manage Package sources`.
3. Click `Add`, set **Name** to `gmclan.org` (any name works) and **URL** to `https://gmpm.gmclan.org/`, leave the other fields as they are and click `Apply`.

**Install the plugin**

4. Find **GM Code Reformatter** in the plugin list of the gmclan.org source and click `Install`, or `Update` when a newer version is out.
5. Restart the IDE.

GMPM is still in beta, so it is worth checking for updates by hand from time to time.

## Uninstalling

Click `Uninstall` in GMPM and restart the IDE.

## Bug reports

Please use the [Issues page](https://github.com/gmclan-org/gm-code-formatter-plugin/issues) of this repository. A short code sample, the result you got and the result you expected help the most.

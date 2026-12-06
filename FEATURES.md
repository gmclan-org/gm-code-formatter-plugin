# CE2 Code Reformatter — features in detail

[← Back to README](README.md)

## Contents

- [Reformatting](#reformatting)
- [Code actions](#code-actions)
- [Keeping your own layout](#keeping-your-own-layout)
- [Code Editor 1](#code-editor-1)
- Preferences: [General](#general) · [Tabs & Indents](#tabs--indents) · [Spaces](#spaces) · [Functions](#functions) · [Switch](#switch) · [Structs & Arrays](#structs--arrays)

## Reformatting

Press `Ctrl+Alt+F` or choose **Reformat code** from the editor's context menu (in both Code Editor 2 and Code Editor 1). With a selection only the selected code is reformatted, otherwise the whole document. The result can be reverted with a single undo.

Code with syntax errors is left unchanged. Macro lines and the insides of template strings are protected from changes which could alter their meaning.

## Code actions

Press `Alt+Enter` in a Code Editor 2 editor (`Ctrl+Alt+Q` in Code Editor 1). The first action is preselected, so `Alt+Enter`, `Enter` runs it. What is offered depends on the place of the caret:

| Action | Offered |
| --- | --- |
| Reformat selection | when something is selected |
| Reformat literal | inside a struct or array |
| Expand to lines | inside a one-line or partly multiline literal |
| Collapse to one line | inside a multiline literal |
| Align colons / Align values / Remove alignment | inside a multiline struct |
| Expand / Collapse arguments | inside a function call |
| Expand / Collapse parameters | inside a function definition |
| Reformat document | always |

Actions which would change nothing are not listed.

### Expand to lines

![Expand to lines - menu](images/expand-to-lines-before.png)

![Expand to lines - result](images/expand-to-lines-after.png)

### Collapse to one line

![Collapse to one line](images/collapse-to-one-line.png)

### Align colons

![Align colons - menu](images/align-colons-before.png)

![Align colons - result](images/align-colons-after.png)

### Align values

![Align values - result](images/align-values-after.png)

## Keeping your own layout

Fence off code which reformatting must leave alone:

```gml
/// @formatter off
var m = [
    1,0,
    0,1
];
/// @formatter on
```

`//` comments work too. Without the closing line the protection lasts to the end of the file. `Alt+Enter` actions on a specific literal or call still work inside such a block.

## Code Editor 1

The plugin works with the older Code Editor 1 too, when Code Editor 2 is switched off (the **Enabled** option of Code Editor 2 in the preferences; restart the IDE after changing it). The formatting is the same; what differs is how you reach it:

| | Code Editor 2 | Code Editor 1 |
| --- | --- | --- |
| Reformat | `Ctrl+Alt+F`, context menu | `Ctrl+Alt+F`, context menu |
| Code actions | `Alt+Enter` | `Ctrl+Alt+Q` (Code Editor 1 does not pass a bare `Alt+key` to plugins) |
| Options page | File > Preferences > Code Editor 2 > Reformatter | File > Preferences > Text Editors > Reformatter (Beta) |
| Tab type, tab size, auto indent | Code Editor 2's settings | Code Editor 1's settings (`Keep tabs`, `Tab size`, `Match indent on new lines`, `Auto indent after curly brace`) |
| Preview | Code Editor 2 editor | Code Editor 1 editor, whitespace shown faintly |

The same options are used by both editors, they are stored apart from the editor's own settings. Indentation is always taken from the editor in use, so a file is indented the way that editor is set up.

![General, with Code Editor 1](images/general-ce1.png)

## Preferences

Open **File > Preferences > Code Editor 2 > Reformatter** (with Code Editor 1: **Text Editors > Reformatter (Beta)**), or **Code Reformatter settings...** in the Edit menu shown while a Code Editor 2 editor has focus. Changes are saved with **OK** or **Apply**.

The preview on the right is a sample which follows your choices.

## General

![General](images/general.png)

| Option | Default | What it does |
| --- | --- | --- |
| Reformat changed scripts on save and build | off | Reformats changed, open code before the project is saved. Drag and Drop code actions are skipped. If you undo such a reformat and change nothing else, the next save leaves the code as it is. |
| Add missing ( ) around conditions | off | `if hp == 0` becomes `if (hp == 0)`. Also for `while`, `until`, `switch`, `with` and `repeat`. |
| Align `=` in var declarations | off | Lines up `=` in consecutive `var`, `static` and `globalvar` lines. |
| Align `=` in assignments | off | The same for consecutive assignments. |
| Align `=` in parameter defaults | off | The same for default values of parameters written one per line. |

## Tabs & Indents

![Tabs & Indents](images/tabs-indents.png)

Options marked with `*` are the editor's own settings (Code Editor 2's, or Code Editor 1's when that is in use): they also apply while you type.

| Option | Default | What it does |
| --- | --- | --- |
| Tab type * | — | Spaces or tabs. |
| Tab size * | — | Width of one level of indent. |
| Detect tab type * | — | While typing, existing indents in a file override Tab type. Reformatting uses Tab type. |
| Auto indent on Enter * | — | None, Keep, Braces or Full. |
| Auto insert braces * | — | Code Editor 2's automatic braces. |
| Convert indents to Tab type on reformat | off | Rewrites existing indents as tabs or spaces. |
| Reindent by nesting | on | Gives every line the indent its nesting calls for. |
| Extra indent for all code | None | Keeps one level of indent for the whole code: In object events (files in `objects/<name>/`, scripts stay at the left edge) or In every file. Needs **Reindent by nesting**. |
| Opening `{` | Keep | Keep, Same line or Next line, for multiline blocks. |
| else, catch, finally on a new line | off | Available when a brace position other than Keep is chosen. |

## Spaces

![Spaces](images/spaces.png)

| Option | Default |
| --- | --- |
| Reformat spacing (switches the whole tab) | on |
| Spaces around operators | on |
| Space after `if`, `for`, `while`, `switch`, etc. | on |
| Space before `{` | on |
| Space after commas (everywhere) | on |
| Space after `;` in `for` loops | on |
| Spaces inside `( )` | off |
| Spaces inside index brackets `[ ]` | off |
| Remove extra spaces | on |
| Keep manual column alignment — keeps runs of spaces which line something up with a neighbouring line | off |

**Blank lines**

| Option | Default |
| --- | --- |
| Max consecutive blank lines | on, 2 |
| No blank lines after `{` or before `}` | on |

## Functions

![Functions](images/functions.png)

| Option | Default | What it does |
| --- | --- | --- |
| Reformat functions | on | Switches the whole tab. |
| Wrap lines over | 80 | Length limit used by wrapping; 0 means no limit. |
| Space between commas of skipped arguments | off | `a, , b` instead of `a,, b`. |
| Space before `(` in calls and definitions | off | |
| Min. blank lines around functions | on, 1 | Applies to named functions. |
| JSDoc comments: Tag, {Type}, name | Keep | Spacing in a group of `///` lines (a group ends at an empty line or a line of code). **One space** puts a single space between the tag, `{Type}`, name and description. **Align in group** lines these up in columns. Lines inside `@formatter off` are left alone. |

Definitions and calls are set up separately:

| Option | Default | Values |
| --- | --- | --- |
| Parameters / Arguments | Wrap long lines | Keep line breaks, Join into one line, Wrap long lines, One per line |
| First parameter / argument on a new line | on | |
| Closing parenthesis on a new line | on | |

## Switch

![Switch](images/switch.png)

| Option | Default | What it does |
| --- | --- | --- |
| Reformat switch | on | Switches the whole tab. |
| Reindent switch | off | Reindents the inside of `switch` only. Not needed when **Reindent by nesting** on Tabs & Indents is on. |
| Indent case inside switch | on | Works with either of the two reindent options. |
| Indent code under case | on | Works with either of the two reindent options. |
| Blank line between cases | off | Neighbouring one-line cases stay together, unless the option below is on. |
| Also between one-line cases | off | Sets neighbouring one-line cases apart too. Available with **Blank line between cases**. |
| Align one-line cases | off | Statements of neighbouring one-line cases start in one column. |
| One-line cases | Keep | **Expand** writes them out on separate lines. |
| Placement of break | Keep | Keep, Same line, Own line indented, or Own line like `case`. |

## Structs & Arrays

![Structs & Arrays](images/struct-arrays.png)

| Option | Default | What it does |
| --- | --- | --- |
| Reformat structs and arrays | on | Whether reformatting a document or selection touches literals at all. |
| Trailing comma in multiline literals | on | One-line literals never get one. |
| Align struct fields | on | Aligns the colons of multiline structs. |
| Align values instead of colons | off | Keeps each colon next to its name and aligns the values. |
| Spaces inside `{ }` in one-line structs | on | |
| Spaces inside `[ ]` in one-line arrays | off | |
| Don't expand short literals | off | One-line literals stay on one line while the line fits the limit. |
| Auto-collapse short literals | off | Also joins multiline literals which fit on one line. |
| Max line length for short literals | 80 | Used by the two options above; 0 means no limit. |
| Nested literals | Keep on one line | What happens to one-line literals inside a literal which is being expanded: **Keep on one line**, **Expand if too long** (only those which do not fit the limit above) or **Always expand**. |

Literals containing comments which cannot be kept on one line, or functions, are not collapsed.

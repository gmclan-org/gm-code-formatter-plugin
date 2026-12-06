# Changelog

## v0.2.0 - 2026-12-06

- Code Editor 1 support (used when Code Editor 2 is off): Ctrl+Alt+F reformat, code actions on Ctrl+Alt+Q (Code Editor 1 does not pass a bare Alt+Enter to plugins), reformat on save. Indentation comes from the Code Editor 1 settings.
- The options page is also available under Preferences > Text Editors > Reformatter (Beta), and shows a Code Editor 1 preview, with the whitespace visible, when Code Editor 2 is off.
- "Reformat code" in the right click menu of Code Editor 1.
- "Reindent by nesting" is on by default (a saved choice is kept).
- Redefine Keys: the hotkeys are listed as "Code Reformatter (Beta)" with readable names.
- New option "JSDoc comments" (Functions): spacing of the tag, {Type}, name and description in a group of /// lines. Keep, one space, or align the columns within the group (an empty line or a line of code ends a group). @formatter off is respected.
- New option "Extra indent for all code" (Tabs & Indents): keeps one level of indent for the whole code, in the events of objects only or in every file, instead of reindenting it to the left edge.
- New option "Nested literals" (Structs & Arrays): keep one-line literals inside an expanded literal, expand only those that are too long, or always expand them.

## v0.1.0 - 2026-12-05

- Initial release.

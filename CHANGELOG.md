# Changelog

## v0.5.0 - 2026-12-07

- New option "Add missing ; after return, exit, break, continue" (General), off by default. A `return` with a value gets one when the value ends on the same line (`return a + 1`, `return foo(x)`, `return arr[0]`), but not when it is or contains a struct or function, or is an array literal.
- Fixed: with some options a second reformat could change the code again (nested calls, column alignment, short literals), and with "first argument on a new line" off the indent could grow every time. One reformat now gives the final layout.

## v0.4.0 - 2026-12-07

- New option "Newline at end of file" (General): Keep (default), Add or Remove. Applies when the whole document is reformatted.
- New options "Empty lines before code" and "Empty lines after code" (General), off by default: a whole reformatted document gets exactly that many. Above 0, the "after" number takes the place of "Newline at end of file".
- "Extra indent for all code" (Tabs & Indents) has a new choice "In scripts". "In object events" is now "In object and room code" and also covers the creation code of rooms and instances.

## v0.3.0 - 2026-12-07

- New option "Convert = to == in conditions (experimental)" (General), off by default: `=` and `:=` used as a comparison in `if`, `while`, `until`, `switch`, `with` and `repeat` become `==`.
- "Space after ; in for-loops" now affects only the semicolons of a `for` header. It no longer adds a space in `;}` of a one-line block such as `with (a) {x = 1;}`.
- New option "Spaces inside { } in one-line blocks" (Spaces tab), off by default: `{x = 1;}` or `{ x = 1; }`. Extra spaces inside the braces are removed either way, so with the default `{ return; }` now becomes `{return;}`.
- The preview samples on the General and Spaces tabs show more of their options.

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

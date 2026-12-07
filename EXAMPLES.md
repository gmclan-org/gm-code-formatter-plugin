# CE2 Code Reformatter — before and after

[← Back to README](README.md) · [Features in detail](FEATURES.md)

Each example shows one option changed from its default, unless its title or note says otherwise.

## General

### Add missing ( ) around conditions

Before:

```gml
if hp == 0 {
    instance_destroy();
}
repeat 3 spawn();
```

After:

```gml
if (hp == 0) {
    instance_destroy();
}
repeat (3) spawn();
```

### Convert `=` to `==` in conditions (experimental)

Before:

```gml
if (hp = 0) instance_destroy();
while (a := 1) a = 2;
```

After:

```gml
if (hp == 0) instance_destroy();
while (a == 1) a = 2;
```

### Align `=` in var declarations

Before:

```gml
var a = 1;
var speed_max = 4;
static id_next = 0;
```

After:

```gml
var a          = 1;
var speed_max  = 4;
static id_next = 0;
```

### Align `=` in assignments

Before:

```gml
x = 1;
image_speed = 0.5;
hp += 10;
```

After:

```gml
x           = 1;
image_speed = 0.5;
hp         += 10;
```

### Align `=` in parameter defaults

Parameters: Keep line breaks.

Before:

```gml
function spawn(
    _x = 0,
    _layer_name = "Instances",
    _count = 1
) {
    return _count;
}
```

After:

```gml
function spawn(
    _x          = 0,
    _layer_name = "Instances",
    _count      = 1
) {
    return _count;
}
```

## Tabs & Indents

### Reindent by nesting (default: on)

Before:

```gml
function f() {
if (a) {
        b = 1;
  }
}
```

After:

```gml
function f() {
    if (a) {
        b = 1;
    }
}
```

### Convert indents to Tab type on reformat

Tab type: Spaces. The line before is indented with a tab.

Before:

```gml
if (a) {
	b = 1;
}
```

After:

```gml
if (a) {
    b = 1;
}
```

### Extra indent for all code: In every file

Before:

```gml
var a = 1;
if (a) {
    a = 2;
}
```

After:

```gml
    var a = 1;
    if (a) {
        a = 2;
    }
```

### Opening `{`: Next line

Before:

```gml
if (a) {
    b = 1;
} else {
    b = 2;
}
```

After:

```gml
if (a)
{
    b = 1;
} else
{
    b = 2;
}
```

### Opening `{`: Next line + else, catch, finally on a new line

Before:

```gml
if (a) {
    b = 1;
} else {
    b = 2;
}
```

After:

```gml
if (a)
{
    b = 1;
}
else
{
    b = 2;
}
```

### Opening `{`: Same line

Before:

```gml
if (a)
{
    b = 1;
}
else
{
    b = 2;
}
```

After:

```gml
if (a) {
    b = 1;
} else {
    b = 2;
}
```

## Spaces

### Reformat spacing, with the default settings

Before:

```gml
if(a==1&&b>2){c=max(a,b);}
for(var i=0;i<10;i++)    d+=i;
```

After:

```gml
if (a == 1 && b > 2) {c = max(a, b);}
for (var i = 0; i < 10; i++) d += i;
```

### Spaces around operators: off

Before:

```gml
a = b + c * 2;
```

After:

```gml
a=b+c*2;
```

### Space after `if`, `for`, `while`, etc.: off

Before:

```gml
if (a) b = 1;
```

After:

```gml
if(a) b = 1;
```

### Space before `{`: off

Before:

```gml
if (a) {
    b = 1;
}
```

After:

```gml
if (a){
    b = 1;
}
```

### Space after commas: off

Before:

```gml
var a = max(b, c);
```

After:

```gml
var a = max(b,c);
```

### Space after `;` in for-loops: off

Before:

```gml
for (var i = 0; i < 10; i++) a += i;
```

After:

```gml
for (var i = 0;i < 10;i++) a += i;
```

### Remove extra spaces (default: on)

Before:

```gml
var    total   =  1;
```

After:

```gml
var total = 1;
```

### Spaces inside `{ }` in one-line blocks

Before:

```gml
if (a) {x = 1;}
```

After:

```gml
if (a) { x = 1; }
```

### Spaces inside `( )`

Before:

```gml
if (a > max(b, c)) d = 1;
```

After:

```gml
if ( a > max(b, c) ) d = 1;
```

### Spaces inside index brackets `[ ]`

Before:

```gml
a = values[i] + grid[# x, y];
```

After:

```gml
a = values[ i ] + grid[# x, y];
```

### Keep manual column alignment

Before:

```gml
a      = 1;
longer = 2;
b  =    3;
```

After:

```gml
a      = 1;
longer = 2;
b = 3;
```

### Max consecutive blank lines (default: 2)

Before:

```gml
a = 1;




b = 2;
```

After:

```gml
a = 1;


b = 2;
```

### No blank lines after `{` or before `}` (default: on)

Before:

```gml
if (a) {

    b = 1;

}
```

After:

```gml
if (a) {
    b = 1;
}
```

## Functions

### Space between commas of skipped arguments

Before:

```gml
draw(a,,b);
```

After:

```gml
draw(a, , b);
```

### Space before `(` in calls and definitions

Before:

```gml
function f(a) {
    return max(a, 1);
}
```

After:

```gml
function f (a) {
    return max (a, 1);
}
```

### Min. blank lines around functions (default: 1)

Before:

```gml
var a = 1;
function f() {
    return 1;
}
function g() {
    return 2;
}
b = f();
```

After:

```gml
var a = 1;

function f() {
    return 1;
}

function g() {
    return 2;
}

b = f();
```

### JSDoc comments: One space

Before:

```gml
/// @param {Real}   _x   Position
/// @param {String} _layer_name    Layer
/// @returns {Id.Instance}   The instance
```

After:

```gml
/// @param {Real} _x Position
/// @param {String} _layer_name Layer
/// @returns {Id.Instance} The instance
```

### JSDoc comments: Align in group

Before:

```gml
/// @param {Real} _x Position
/// @param {String} _layer_name Layer
/// @returns {Id.Instance} The instance
```

After:

```gml
/// @param   {Real}        _x          Position
/// @param   {String}      _layer_name Layer
/// @returns {Id.Instance} The instance
```

### Arguments: Wrap long lines (default)

Before:

```gml
draw_sprite_ext(sprite_index, image_index, x, y, image_xscale, image_yscale, image_angle, c_white, 1);
```

After:

```gml
draw_sprite_ext(
    sprite_index,
    image_index,
    x,
    y,
    image_xscale,
    image_yscale,
    image_angle,
    c_white,
    1
);
```

### Arguments: One per line

Before:

```gml
var m = max(a, b, c);
```

After:

```gml
var m = max(
    a,
    b,
    c
);
```

### Arguments: Keep line breaks

Your line breaks stay where they are, so nothing changes here.

Before:

```gml
var m = max(a,
    b, c);
```

After:

```gml
var m = max(a,
    b, c);
```

### Wrap lines over: 40

Before:

```gml
var d = point_distance(x, y, target.x, target.y);
```

After:

```gml
var d = point_distance(
    x,
    y,
    target.x,
    target.y
);
```

### Arguments: Join into one line

Before:

```gml
var m = max(
    a,
    b,
    c
);
```

After:

```gml
var m = max(a, b, c);
```

### First argument on a new line: off

Wrap lines over: 80.

Before:

```gml
draw_sprite_ext(sprite_index, image_index, x, y, image_xscale, image_yscale, image_angle, c_white, 1);
```

After:

```gml
draw_sprite_ext(sprite_index,
                image_index,
                x,
                y,
                image_xscale,
                image_yscale,
                image_angle,
                c_white,
                1
);
```

### Closing parenthesis on a new line: off

Before:

```gml
draw_sprite_ext(sprite_index, image_index, x, y, image_xscale, image_yscale, image_angle, c_white, 1);
```

After:

```gml
draw_sprite_ext(
    sprite_index,
    image_index,
    x,
    y,
    image_xscale,
    image_yscale,
    image_angle,
    c_white,
    1);
```

### Parameters: One per line

Before:

```gml
function spawn(_x, _y, _layer) {
    return _x;
}
```

After:

```gml
function spawn(
    _x,
    _y,
    _layer
) {
    return _x;
}
```

## Switch

### Reindent switch

Before:

```gml
switch (a) {
case 1:
x = 1;
break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
}
```

### Indent case inside switch: off

Before:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 2:
        x = 2;
        break;
}
```

After:

```gml
switch (a) {
case 1:
    x = 1;
    break;
case 2:
    x = 2;
    break;
}
```

### Indent code under case: off

Before:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 2:
        x = 2;
        break;
}
```

After:

```gml
switch (a) {
    case 1:
    x = 1;
    break;
    case 2:
    x = 2;
    break;
}
```

### Blank line between cases

Before:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 2:
        x = 2;
        break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1;
        break;

    case 2:
        x = 2;
        break;
}
```

### Also between one-line cases

Before:

```gml
switch (a) {
    case 1: x = 1; break;
    case 20: x = 2; break;
    default: x = 0; break;
}
```

After:

```gml
switch (a) {
    case 1: x = 1; break;

    case 20: x = 2; break;

    default: x = 0; break;
}
```

### Align one-line cases

Before:

```gml
switch (a) {
    case 1: x = 1; break;
    case 20: x = 2; break;
    default: x = 0; break;
}
```

After:

```gml
switch (a) {
    case 1:  x = 1; break;
    case 20: x = 2; break;
    default: x = 0; break;
}
```

### One-line cases: Expand

Before:

```gml
switch (a) {
    case 1: x = 1; break;
    case 20: x = 2; break;
    default: x = 0; break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 20:
        x = 2;
        break;
    default:
        x = 0;
        break;
}
```

### Placement of break: Same line

Before:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 2:
        x = 2;
        break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1; break;
    case 2:
        x = 2; break;
}
```

### Placement of break: Own line indented

Before:

```gml
switch (a) {
    case 1:
        x = 1; break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
}
```

### Placement of break: Own line like `case`

Before:

```gml
switch (a) {
    case 1:
        x = 1;
        break;
    case 2:
        x = 2;
        break;
}
```

After:

```gml
switch (a) {
    case 1:
        x = 1;
    break;
    case 2:
        x = 2;
    break;
}
```

## Structs & Arrays

### Reformat literal layout, with the default settings

Before:

```gml
var s = {name: "Bob", hit_points: 10};
```

After:

```gml
var s = {
    name       : "Bob",
    hit_points : 10,
};
```

### Trailing comma in multiline literals: off

Before:

```gml
var s = {
    name: "Bob",
    hit_points: 10
};
```

After:

```gml
var s = {
    name       : "Bob",
    hit_points : 10
};
```

### Align struct fields (default: on)

Before:

```gml
var s = {
    name: "Bob",
    hit_points: 10
};
```

After:

```gml
var s = {
    name       : "Bob",
    hit_points : 10,
};
```

### Align values instead of colons

Before:

```gml
var s = {
    name: "Bob",
    hit_points: 10
};
```

After:

```gml
var s = {
    name:       "Bob",
    hit_points: 10,
};
```

### Spaces inside `{ }` in one-line structs: off

Before:

```gml
var s = { a: 1 };
```

After:

```gml
var s = {a: 1};
```

### Spaces inside `[ ]` in one-line arrays

Before:

```gml
var a = [1, 2, 3];
```

After:

```gml
var a = [ 1, 2, 3 ];
```

### Don't expand short literals

Before:

```gml
var s = {name: "Bob", hit_points: 10};
```

After:

```gml
var s = { name: "Bob", hit_points: 10 };
```

### Auto-collapse short literals

Before:

```gml
var s = {
    name: "Bob",
    hit_points: 10
};
```

After:

```gml
var s = { name: "Bob", hit_points: 10 };
```

### Nested literals: Keep on one line (default)

Before:

```gml
var s = {pos: {x: 1, y: 2}, items: ["sword", "shield", "potion", "map"]};
```

After:

```gml
var s = {
    pos   : { x: 1, y: 2 },
    items : ["sword", "shield", "potion", "map"],
};
```

### Nested literals: Expand if too long

Max line length for short literals: 40.

Before:

```gml
var s = {pos: {x: 1, y: 2}, items: ["sword", "shield", "potion", "map"]};
```

After:

```gml
var s = {
    pos   : { x: 1, y: 2 },
    items : [
        "sword",
        "shield",
        "potion",
        "map",
    ],
};
```

### Nested literals: Always expand

Before:

```gml
var s = {pos: {x: 1, y: 2}, items: ["sword", "shield", "potion", "map"]};
```

After:

```gml
var s = {
    pos   : {
        x: 1,
        y: 2,
    },
    items : [
        "sword",
        "shield",
        "potion",
        "map",
    ],
};
```

## Keeping your own layout

### `@formatter off` / `on`

Before:

```gml
/// @formatter off
var m = [
    1,0,
    0,1
];
/// @formatter on
var n=[1,0];
```

After:

```gml
/// @formatter off
var m = [
    1,0,
    0,1
];
/// @formatter on
var n = [1, 0];
```

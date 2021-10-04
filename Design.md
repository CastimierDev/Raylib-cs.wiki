Raylib-cs is designed to be close to the original C API to keep things easy to understand and maintain. However there are some differences to make it easier to use in C#.

## Colors

Raylib-cs color presets are stored as static in the `Color` struct. This is more consistent with other types in C#.

## Enums

Raylib-cs enums are used as the intended type instead of `int` for type safety and ease of use.

## Math types

Some of the math types are replaced with types from `System.Numerics`. This is to make it easier to use Raylib-cs
with other libraries and to provide a nicer api for math operations.

## Functions

Most functions are included in these bindings. There may be some that are not due to issues getting them to work or
because there are preferred C# alternatives.

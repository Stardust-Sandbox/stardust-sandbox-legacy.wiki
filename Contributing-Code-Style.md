We follow the [Microsoft C# coding conventions](https://docs.microsoft.com/en-us/dotnet/csharp/programming-guide/inside-a-program/coding-conventions), with some exceptions.

## Main Preferences

01. Prefix `S` in file names and `IS` for interfaces;
02. Use `this` to reference fields and properties;
03. Avoid asynchronous code in inappropriate contexts.

## Other Preferences

01. Do not use `var`;
02. Mark immutable fields as `readonly`;
03. Use `internal` and `public` sparingly;
04. Utilize object initializers whenever possible.
05. All created constants must be strictly only in the constants directory present in some file.

## Inline `out` Declarations

Prefer inline form for `out` declarations: `SomeOutMethod(42, out PType value);`.

## Member Ordering

Always order members and properties:

01. Properties
02. Variable Fields
03. Events and Delegates
04. Constructors
05. Methods
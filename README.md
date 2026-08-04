# json-side-by-side

Deployed on [znichola.github.io/json-side-by-side](https://znichola.github.io/json-side-by-side/)

Inspect a `json` object, compare all element of a list at once in a table, flatmap nested objects in lists

## Input

Accepts JSON, Base64-encoded JSON, and simple JavaScript or TypeScript object/array literals. Base64 is decoded as UTF-8 only when direct parsing fails.

## Exploring data

Click a field containing an object or array to expand or collapse it. Select Compare list beside an array field to make its elements the active comparison root, then use the breadcrumb to return.

When a list appears inside another list, the nested-list is flatmapped to fold all items into one comparison. This lets corresponding nested data be compared together instead of one parent item at a time.

When the active list contains structurally identical entries, Deduplicate entries temporarily shows one column per unique entry and its repeat count.

## TODO

- Base64 encoding inpu seems buggy
- A standard json tree view, and option to toggle between them, preserve position/property

## Creation

This is primarily a generate project, minimal manual tweaks were made.

''
Initially created: 29 July 2026
Model: GPT-5.6 Terra
''

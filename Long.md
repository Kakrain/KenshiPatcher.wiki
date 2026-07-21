## Long

On this page, we will cover long fields in records.

<p align="center">
  <img src="images/FCS10.png" height="350">
</p>

Long fields can only store discrete (integer) values such as `1`, `2`, or `3`. Decimal values such as `2.34` are not allowed.

If you are unsure whether a field is a `Long`, try entering a decimal value in FCS. If it automatically reverts to an integer, the field is a `Long`.

Some fields in FCS are displayed as enums or drop-down lists. Internally, however, they are still stored as `Long` values.

To determine the actual numeric value associated with an enum entry, **KenshiUtilities** is recommended.

<p align="center">
  <img src="images/FCSKU1.png" height="350">
</p>

<p align="center">
  <img src="images/FCSKU2.png" height="350">
</p>

For regular integer fields, you can use normal arithmetic operations in KenshiPatcher:

```csharp
GetField("material cost") + 1
```

For enum fields, it is recommended to determine the numeric value of the desired option in FCS or KenshiUtilities, and then use that value in KenshiPatcher.

For example, to select all belts:

```csharp
GetField("slot") == 14
```

Some drop-down lists are actually **flags**, where multiple options can be combined into a single integer. To determine which bit corresponds to a specific option, select only that option in FCS and inspect its value with KenshiUtilities.

KenshiPatcher provides several helper functions for working with flags:

```csharp
HasFlag(a: int, b: int): bool
```
Returns `true` if `a` contains the flag `b`; otherwise returns `false`.

```csharp
RemoveFlag(a: int, b: int): int
```
Removes the flag `b` from `a` and returns the resulting value.

```csharp
AddFlag(a: int, b: int): int
```
Adds the flag `b` to `a` and returns the resulting value.
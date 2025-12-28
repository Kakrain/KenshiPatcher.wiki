# Writing Patch Rules (Syntax Guide)

This page explains the full scripting language used by KenshiPatcher `.patch` files.

It is designed for mod creators — not typical users.

---

## Overview

Patch rules are written using three primary statement types:

| Statement Type | Symbol | Purpose |
|---------------|--------|---------|
| Definition | `:=` | Select records into a variable |
| Extraction | `<<<` | Split records into matching and remaining |
| Procedure | `->` / `~>` | Modify records |

Additional syntax elements:

| Feature | Symbol |
|--------|--------|
| Lambda expressions | `=>` |
| Debug helpers | `@` prefix |
| Comments | `;` |

---

## Comments

```
; This is a comment
```

Everything after `;` on the same line is ignored.

---

## Variables & Selectors (`:=`)

Definitions select records from mods into variables.

```
variable := (mod_selector)(mode:TYPE | condition)
```

---

### Mod Selector

| Selector | Meaning |
|---------|---------|
| `(all)` | Search in all loaded mods |
| `(mod1.mod)` | Search only in mod1.mod |
| `(mod1.mod,mod2.mod)` | Search only in these mods |
| `(*mod1.mod,mod2.mod)` | Search in all mods *except* these |

`.mod` extension is required.

---

### Mode

| Mode | Meaning |
|------|---------|
| `A` | Select **all** matching records |
| `E` | Select **first** matching record |
| Number | Select **N** records |

Example:

```
allraces := (all)(A:RACE | !isRemoved())
```

---

### Record Types

You must specify a valid Kenshi record type:  
(e.g. `RACE`, `ARMOUR`, `BUILDING`, `NPC`, …)

Use FCS or KenshiUtilities to find the correct type name.

---

### Condition Expressions

Conditions filter which records are selected.

Logical operators supported:

| Operator | Meaning |
|---------|---------|
| `!` | NOT |
| `&&` | AND |
| `\|\|` | OR |
| `==` | Equals |
| `!=` | Not equals |

Examples:

```
(A:RACE | !isRemoved())
```

```
(A:ARMOUR | GetField("cut into stun") > 0.3 && FieldExist("cut def bonus"))
```

```
(A:RACE | GetField("_stringId_") != "11-test.mod")
```
---

### Condition Functions (valid list)

| Function | Description |
|---------|-------------|
| `isRemoved()` | Record marked as removed |
| `FieldExist("field")` | Field exists |
| `FieldIsNotEmpty("field")` | Field exists and is not empty |
| `GetField("field")` | Returns a field value |
| `GetField("_stringId_")` | Get record string ID |
| `hasAnyAsExtraData(var,"category")` | Record has any var as ExtraData |
| `isExtraDataOfAny(var,"category")` | Record is an ExtraData item of any in var |
| `allExtraDataIsWithin(var,"category")` | All ExtraData belongs to var |
| `ToInt(x)`, `ToFloat(x)` | Type casting |
| `Min(array)`, `Max(array)` | Math helpers |
| `ArrIndex(array,index)` | Index access for lambdas |
| `RandomFloat()` | random float between 0.0–1.0 |
| `RandomBetweenInts(a,b)` | Random integer |
| `ContainsCS(s1,s2)` | is s2 contained in s1? Case-sensitive|
| `ContainsCI(s1,s2)` | is s2 contained in s1? Case-insensitive|

---

### Examples

✔ Valid:
```
allarmors := (all)(A:ARMOUR | !isRemoved())
oneRace := (all)(E:RACE | ContainsCI(GetField("_stringId_"),"shek"))
```
---

## Extraction (`<<<`)

Split records: left gets matching, right keeps remaining.

```
hairyraces <<< (allraces|hasAnyAsExtraData(hairs,"hair"))
```

After this:

- `hairyraces` now contains only matching elements
- `allraces` loses those entries permanently

Use when you want exclusive subsets.

---

## Procedures (`->` and `~>`)

Modify all records in a variable.

### `->` — Apply all-to-all (cross product)

```
allraces -> AddExtraData(hairs)
```

Every race gets every hair.

---

### `~>` — Apply one-to-one (paired lists)

```
someRaces ~> AddExtraData(oneHairEach)
```

❌ Error if input lists differ in size.

---

## Fields & Types

Valid value types:

```
bool
float
long
vec3
vec4
string
filename
```

### Read & Write Fields

```
SetField("strength", x => x + 10)
ForceSetField("speed", 20.0)
```

| Action | SetField | ForceSetField |
|--------|----------|----------------|
| Overwrite existing | ✔ | ✔ |
| Create missing | ❌ | ✔ |

---

## ExtraData

Used for things like hair lists, attachments, rules.

```
AddExtraData(hairs)
```

### Deleting Items

Use sentinel `2147483647` values:

```
RemoveExtraData([2147483647,2147483647,2147483647])
```

---

## Lambda Expressions (`=>`)

```
SetField("attack", x => x * 1.2)
```

You can use other fields too:

```
SetField("strength", x => x + GetField("dexterity"))
```

---

## Debug Helpers (`@`)

```
@Print(allraces)
@Debug
@Stop
@InspectRecord(allraces)
```

---

## Error Behavior

Stops execution if:

- field does not exist
- type mismatch
- `~>` list length mismatch

---

## Quick Cheatsheet

```
; Definitions
races := (all)(A:RACE|!isRemoved())

; Extraction
intelligents <<< (all)(A:RACE|!GetField("dumb"))

; Apply to all
humans -> AddExtraData(hairs)

; Apply paired
towns ~> AddExtraData(squads,"bar squads") 
(each towns[i] will get squads[i] as ExtraData in bar squads)
; Debug
@Print(races)
```

---

## Next Page

➡ Patch Function Library (All Commands)
# Installation & Setup

KenshiPatcher is a standalone Windows tool.  
No installation required -> just run the executable.

---

## Requirements

Before running KenshiPatcher, make sure you have:

- **Kenshi** installed
- **Microsoft Visual C++ 2015–2022 Redistributable (x64)**(most probably you already have, just install it if you can't open it)  

---

## Steam Workshop Install

If you installed KenshiPatcher from Steam Workshop, you can find it here:

```
Steam\steamapps\workshop\content\233860\3585091348\
```

Inside that folder, run:

```
KenshiPatcher.exe
```

<!-- Screenshot placeholder: GUI first launch -->

---

## Manual / Nexus Install

If you downloaded KenshiPatcher manually, extract it anywhere.

KenshiPatcher will automatically detect your Kenshi installation —> any folder works.

---
## First Launch

When the tool opens, you will see:

- All installed mods
- Any `.patch` files found
- A **Patch it!** button

> Just select the mod and click the button.

---

## Using an Existing Patch (Players)

1️⃣ Enable the patch mod in the Kenshi Launcher  
2️⃣ Run KenshiPatcher:

```
KenshiPatcher.exe
```

3️⃣ Select the mod to patch  
4️⃣ Click:

```
Patch it!
```

A **new mod** will be generated with the results.

Enable that new mod in Kenshi → play!

---

## What Happens to Original Mods?

KenshiPatcher never edits original data.

The tool automatically preserves input mods like this:

```
mymod.mod        → original input
mymod.unpatched  → preserved backup
mymod.patched.mod → enable this in Kenshi
```

You can safely rerun patching — it always starts clean.

---

## Where Does the Output Go?

Next to the original `.mod` file:

```
<Same Folder>\mymod.patched.mod
```

You may rename the output mod if you want.

---

## Troubleshooting

| Problem | Cause | Fix |
|--------|-------|-----|
| Mods not listed | Kenshi install not found | Run Kenshi once OR set path manually |
| Patch fails immediately | No `.patch` file found | Ensure base names match exactly |
| Red error messages | Script issue | See **Debugging Errors** page |

---

KenshiPatcher only generates patch mods — once enabled, it has finished its job.
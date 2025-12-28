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

![mainwindow](https://github.com/user-attachments/assets/db53d7c5-6020-4d49-af5a-400471f938e9)

When the tool opens, you will see:

- Kenshi Directory text field with a **Browse** button
- Steam Directory text field with a **Browse** button
- All installed mods with Patch status '-'
- Any `.patch` files found with status either `not patched` or `patched already`
- A **Open Mod Directory** button
- A **Open Steam Link** button
- A **Copy to GameDir** button
- A **Show Log** button
- A **Patch it!** button

> Just select the mod and click the **Patch it!** button.

---

## Using an Existing Patch (Players)

1️⃣ Enable the patch mod in the Kenshi Launcher and press `save config`
2️⃣ Run KenshiPatcher:

```
KenshiPatcher.exe
```

3️⃣ Select the mod to patch  
4️⃣ Click:

```
Patch it!
```

The **new mod** will be generated with the results.  

---

## 🔄 What Happens When You Patch

1. KenshiPatcher reads all **active** mods and basegame data  
2. The original `.mod` file is preserved:

```
mymod.unpatched
```

3. A new version with rule-based changes replaces it:

```
mymod.mod
```

✔ Original data is never modified  
✔ Safe to rerun patching any time  
✔ Load order is respected  
✔ All changes are stored inside the **patch mod**, not any other mods

---

## 🧪 Testing the Output

Enable the patched mod in the Kenshi Launcher if needed.

If you want to tweak something:
- Edit `mymod.patch`
- Press “Patch It!” again

---

## ➜ Next Step

Continue to **Getting Started**.
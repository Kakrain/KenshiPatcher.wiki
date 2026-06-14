## Using Existing Patches

Most of the time, you will never need to write a patch yourself.

Instead, simply download a KenshiPatcher patch created by someone else and use KenshiPatcher to generate a compatible mod for your own load order.

> Just select the mod and click the **Patch it!** button.

---

## Using an Existing Patch (Players)

1. Enable the patch mod in the Kenshi Launcher and press `save config`
2️. Run:

```
KenshiPatcher.exe
```

3️. Select the mod to patch  
4️. Click:

```
Patch it!
```

The **new mod** will be generated with the results.  

---

## What Happens When You Patch

1. KenshiPatcher reads all basegame data and **active** mods   
2. The original `.mod` file is preserved:

```
mymod.unpatched
```

3. A new version with rule-based changes replaces it:

```
mymod.mod
```

 Original data is never modified  
 Safe to rerun patching any time  
 Load order is respected  
 All changes are stored inside the **patch mod**, not any other mods

---

##  Testing the Output

Enable the patched mod in the Kenshi Launcher if needed.

If you want to tweak something:
- Edit `mymod.patch`
- Press “Patch It!” again

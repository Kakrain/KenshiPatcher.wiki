# What Is KenshiPatcher?

Kenshi mods often expect you to update things *by hand*.

Example:
- Mod A changes stats for **all races**
- Mod B adds a **new race**
- Now your changes don’t apply to the new race

Normally you would open FCS, search for the new race records, and fix them manually, every time your mod list changes.
Or wait until someone else does a patch for it.

---

## KenshiPatcher automates the boring part

Instead of editing each record in the FCS, you write **rules** about what you want:

> “For every race that exists, set this field to X.”

KenshiPatcher scans **all your active mods**, finds every record that matches the condition, and applies the change into a **new patch mod**.

Nothing is overwritten.
Your mods remain untouched.

When you add/remove a mod later:
Just run KenshiPatcher again and click **Patch!**

---

## What problems does it help with?

✔ Keeping your gameplay changes applied to new mods  
✔ Mass-editing fields without browsing dozens of mod files  
✔ Rules that work for any load order  
✔ No version-specific patching required

It’s especially useful for:
- balance tweaks
- consistency fixes
- global gameplay changes
- avoiding hand-editing ever again

---

## Who can use it?

- **Players**  
  → can use ready-made '.patch' scripts to generate their own patch mods

- **Modders**  
  → write patch rules once, users regenerate as needed

---

## What it does *not* do

❌ Does not change your original mod files  
❌ Does not patch automatically —> **you must run KenshiPatcher and click Patch!**

---

> Write the rule once → KenshiPatcher applies it to whatever mods people have installed.
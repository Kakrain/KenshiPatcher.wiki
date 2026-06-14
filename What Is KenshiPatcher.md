# What Is KenshiPatcher?

Kenshi mods often require you to update things *by hand*.

After installing a mod, you often also need to install or hunt down patches for compatibility. Finding patches for specific combinations of mods quickly becomes a mess.

In practice, you end up with a mod list that feels like a Picasso painting, every patch doing its thing, patching mods that you don't have, leaving some that you do.
Everything works, kind of...

There should be a better way.

---

## Example problem

- Mod A changes stats for **all races**
- Mod B adds a **new race**

Now your changes don’t apply to the new content.

Normally, you would open the FCS, find the new records, and manually reapply your changes every time your mod list updates.

Or wait for someone else to make a patch.

---

## KenshiPatcher automates the boring part

Instead of editing each record in the FCS, you write **rules** about what you want:

> "For every race that exists, set this field to X."

KenshiPatcher scans **all your active mods**, finds matching records, and applies your rules into a **new generated patch mod**.

Your original mods are never modified.

When your mod list changes, you simply run KenshiPatcher again and regenerate the patch.

---

## What problems does it solve?

- Keeps changes consistent across different mod lists  
- Removes the need for manual FCS editing  
- Applies rules to all matching records.  
- Works regardless of load order or installed mods  

It is especially useful for:
- balance changes
- global gameplay tweaks
- large-scale mod adjustments

---

## Who is it for?

- **Players**
  → use ready-made `.patch` scripts to generate mods automatically

- **Modders**
  → write reusable rules that work across all mod setups

---

> Write rules once → apply them to any mod list.
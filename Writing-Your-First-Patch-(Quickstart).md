# ✍️ Writing Your First Patch (Quickstart)

This guide walks you through writing your first `.patch` file and successfully generating a patched mod using KenshiPatcher.

You will learn:

✔ How to select records using a variable  
✔ How to apply a simple field change  
✔ How to run the patch and see results in-game

No scripting experience required!

---

## 🏗️ Step 1 — Create a Patch Mod

1️⃣ Create a new mod using FCS, example HatPatch:

```
<Where Kenshi Is Installed>\mods\HatPatch\
```

2️⃣ In the same folder, create a text file named:

```
HatPatch.patch
```

⚠ **Both files must share the exact same filename**  
`HatPatch.mod` ↔ `HatPatch.patch`

---

## 🧩 Step 2 — Add Patch Rules

Open `HatPatch.patch` in a text editor and paste:

```patch
; Select all existing playable races
allhumanoidraces:=(all)(A:RACE|!isRemoved())

; Allow hats for those races
allhumanoidraces->SetField("no hats", false)
```

What this does:

| Line | Meaning |
|------|---------|
| Define `allhumanoidraces` | Search all active mods for all RACE records that are not removed |
| SetField | Change the field `no hats` to `false` for every matching race |

---

## 🔧 Step 3 — Run KenshiPatcher

1️⃣ Activate the mod using the Kenshi Launcher and press:  

```
Save Config
```

2️⃣ Launch:

```
KenshiPatcher.exe
```

3️⃣ Select the mod you created:

✔ `HatPatch.mod`

4️⃣ Click:

```
Patch It!
```

KenshiPatcher will generate a new version of the mod:
- Original blank mod saved as: `HatPatch.unpatched`
- Updated version saved as: `HatPatch.mod`

Safe to rerun anytime!

---

## 🎮 Step 4 — Test In-Game

1️⃣ Open the Kenshi Launcher  
2️⃣ Ensure **HatPatch** is enabled  
3️⃣ Start the game  
4️⃣ Check any race that normally **cannot wear hats** (e.g., Hivers)

🧠 If they can now wear hats → success!

---

## 🧹 Troubleshooting

If you see no changes, open HatPatch.log:

| Issue | Fix |
|-------|-----|
| races selected were 0 | Make sure the condition is well written |
| Patch disabled in launcher | Enable patched mod in Kenshi |
| Syntax error | KenshiPatcher will show an error popup, or will show a warning in the logs |

---

## 🎯 What You Learned

✔ How to create a patch mod  
✔ How to write a basic rule  
✔ How to run KenshiPatcher  
✔ How to verify output

---

➡ Next: [Record Definition (Selectors)](Record-Definition-(selectors)) in more Detail.
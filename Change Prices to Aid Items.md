# Change Prices to Aid Items

This guide walks you through writing a specific kind of `.patch`.

You will learn:

- How to select records using multiple conditions
- How to transform a field instead of just overwriting it.

---

## Step 1 -> Inspect Aid Records

Open the FCS and look at a few aid items.

You will notice:

They are records of type ITEM
The field `item function` identifies the type of medical item
The field `value` contains the item's price

You observe that Aid items have field "item function" as ITEM_FIRSTAID, ITEM_MEDRIGGING and ITEM_ROBOTREPAIR.
these are enums, internally these enums are saved as integer numbers which start from 0.
So, as shown in the image, ITEM_FIRSTAID corresponds to 1, ITEM_MEDRIGGING corresponds to 2, and ITEM_ROBOTREPAIR corresponds to 12.

This is however not always the case with enums. Using KenshiUtilities or @Print and @InspectRecord is always recommended, for example slot ATTACH_BELT is 14 even though if you looked at is position you would think is 3.

<p align="center">
  <img src="images/FCS3.png" height="350">
</p>

Additionally, the field "value" seems to be an integer instead of a float, if you try to write decimals, for example 200,1 it will revert back to 200, this is going to be important later.

## Step 1 -> Create a Patch Mod

1. Create a new mod using FCS
I named mine ChangePrices
Of course, the .patch file was also named ChangePrices.patch

---

## Step 2 -> Select the records you want

Open `ChangePrices.patch` in a text editor and write:

```
allaiditems:=(all)(A:ITEM|!isRemoved()&&(GetField("item function")==12||GetField("item function")==1||GetField("item function")==2))
@Print(allaiditems)
```

What this does:

| Text | Meaning |
|------|---------|
| && | is the logical operation AND  |
| GetField | gets the specific field of each record, given that item function is an enum, it will be treated as an integer |
| \|\|| The logical operation OR, pay attention to the parenthesis too! |
| == | The logical operation EQUAL, which means whether the field "item function" is 1, 2 or 12 |

In plain English, this selector means:

- Search all active mods
- Find ITEM records
- Ignore removed records
- Keep only items whose `item function` is:
  - First Aid (1)
  - Med Rigging (2)
  - Robot Repair (12)
  
 
If you inspect the log, you should see only aid items listed.

<p align="center">
  <img src="images/kpUI6.png" height="350">
</p>

---

##  Step 4 -> Change the Value

Open `ChangePrices.patch` in a text editor and write:

```
allaiditems:=(all)(A:ITEM|!isRemoved()&&(GetField("item function")==12||GetField("item function")==1||GetField("item function")==2))
allaiditems->SetField("value",ToInt(GetField("value")/2))
```

The current value is read, divided by 2, and then converted back to an integer using `ToInt()`.

This is necessary because the `value` field only stores whole numbers

---

Rerun this Patch with KenshiPatcher.

Open this mod with FCS, you will be able to see the generated changes

<p align="center">
  <img src="images/FCS4.png" heigth="350">
</p>

At the start it will tell you some mods are not there, don't worry, it is because FCS can't see workshop mods.

---

## Check in Game

1. Open the Kenshi Launcher  
2. Ensure **ChangePrices** is enabled  
3. Start the game  
4. Check all aid items, their price should be halved


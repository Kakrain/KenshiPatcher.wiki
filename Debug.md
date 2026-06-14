## Debugging


### Q: Why does my generated patch mod have missing dependencies?

**A:** Check your mod names.

If a mod name being referenced contains a comma (`,`), Kenshi's launcher may interpret it as multiple separate mods, which can result in incorrect dependency entries.

Otherwise it should work correctly.

---

### Q: Where can I see what KenshiPatcher actually changed?

**A:** Every generated patch produces a log file located next to the patched mod:

```text
modname.log
```

where `modname` is the name of the generated mod.

You can also open the log directly from KenshiPatcher using **Show Log**.

---

### Q: KenshiPatcher does not recognize my mod as a patch.

**A:** Make sure the .patch file has exactly the name of your mod with .patch as extension.

---

### Q: KenshiPatcher tells me the file is currently being used already.

**A:** Make sure the .mod file is not opened in FCS and Kenshi is not running

---
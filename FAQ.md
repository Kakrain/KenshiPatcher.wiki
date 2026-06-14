# KenshiPatcher FAQ

## Error Messages and Startup

### Q: I get the error `Error getting mod file path for...` — what do I do?

**A:** Usually nothing.

KenshiPatcher safely ignores these mods.

Common causes include:

- A mod is stored in a non-numeric folder inside the Steam Workshop directory.
- A Workshop mod was removed but is still referenced by your current mod configuration.

To clean up stale references:

1. Open the Kenshi Launcher.
2. Click **Save Config**.
3. Close the launcher.
4. Start KenshiPatcher again.

---

## Patch Status and Behavior

### Q: All my mods show Patch Status `-`. Is KenshiPatcher working correctly?

**A:** Yes.

KenshiPatcher only displays a patch status for mods that contain a `.patch` file.

Regular Kenshi mods will always show `-`.

---

### Q: Does KenshiPatcher modify my original mods or base game files?

**A:** No.

KenshiPatcher never modifies the original mod files or base game data.

Instead, it generates a new output mod containing the patched changes in each patch respectively .

---

### Q: Is it safe to rerun KenshiPatcher multiple times?

**A:** Yes.

KenshiPatcher is designed to be rerun.

The original mod is preserved as a `.unpatched` backup, allowing you to regenerate the patched output safely from that backup.

---

### Q: Do KenshiPatcher patches stack with each other?

**A:** No.

When a patch is executed, other KenshiPatcher-generated patches are ignored.

This behavior is intentional and prevents accidental double-patching or unexpected compounded effects.

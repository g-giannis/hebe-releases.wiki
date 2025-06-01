# FAQs

## Installation & Setup

### Accessibility Permissions

**Question:** I accidentally clicked “Don’t Allow” when Hebe asked for Accessibility access. How do I fix this?

**Answer:**

1. Open **System Preferences → Security & Privacy → Privacy → Accessibility**.
2. Click the lock icon to unlock, then check the box next to **Hebe**.
3. Relaunch Hebe to ensure it can listen for keyboard shortcuts.

---

## Script & Command Issues

### Script Not Showing Up

**Question:** I added a shell script via **Preferences → Projects**, but it’s not listed in Hebe’s command panel. Why?

**Answer:**

1. **Make sure the script is executable:**

   ```bash
   chmod +x /Users/you/scripts/myscript.sh
   ```
2. **Verify you added it under the correct project (or “Global”)** in **Hebe Preferences → Projects**.
3. **Use an absolute path** for the script (avoid `~`). For example:

   ```
   /Users/you/scripts/myscript.sh
   ```
4. **Restart or refresh Hebe:** Press ⌘ + Shift + Return again to reload the command panel.

*For step-by-step details, see [Adding a Custom Shell Script](Tutorials#1-adding-a-custom-shell-script).*

### Disabling Unused Commands

**Question:** Can I hide specific command categories (e.g., CocoaPods) if I don’t use them?

**Answer:**

1. Go to **Hebe Preferences → Commands**.
2. Find the section for the category you want to disable (for example, “CocoaPods”).
3. Uncheck the checkbox for the items "Pod Install“ + "Pod Update". Those commands will no longer appear in the command panel.

---

## Git & Pull Request Integration

### Pull Requests Not Loading

**Question:** When I select **Open Pull Requests**, the list is blank or shows an error. How can I fix this?

**Answer:**

* **Remote must be named `origin`:** Hebe looks for a Git remote called `origin`. If yours is named differently (e.g., `upstream`), rename it:

  ```bash
  cd /path/to/project
  git remote rename upstream origin
  ```
* **GitHub Enterprise URLs:** If your repository is on GitHub Enterprise, double-check the remote URL points to your Enterprise domain; Hebe will detect and open PRs correctly once `origin` is set.

---

## Logs & Output

### Locating Command Output

**Question:** Where can I find logs or console output for each command I run in Hebe?

**Answer:**

* **Live Output Window:** By default, Hebe shows all output in its detailed output panel. You can copy and paste from there.
* **Persistent Logs:** If you need to keep logs between Hebe sessions, modify your custom scripts to redirect output. For example:

  ```bash
  /Users/you/scripts/myscript.sh &> ~/hebe_logs/myscript.log
  ```

  That way, even after Hebe closes, you can review the log file in `~/hebe_logs/`.

---

## Other Questions

### Project Not Detected

**Question:** Hebe doesn’t detect my Xcode project even when Xcode is running. What should I check?

**Answer:**

1. **Active Xcode Window:** Ensure the Xcode window with your project is in front (focused).
2. **Valid Project File:** Make sure you have an `.xcodeproj` or `.xcworkspace` open.
3. **Restart Hebe:** After switching to Xcode, open Hebe’s command panel again (⌘ + Shift + Return).

### Changing the Default Hotkey

**Question:** Can I change Hebe’s default hotkey (⌘ + Shift + Return)?

**Answer:**

* Currently, Hebe’s hotkey is fixed. We plan to add custom hotkey support in a future release. Check the [Changelog](Changelog) for updates on this feature.

### Reporting a Bug or Feature Request

**Question:** I encountered a bug or want to suggest a new feature. How do I report it?

**Answer:**

* Please open an issue in our [Issues page](https://github.com/g-giannis/hebe-releases/issues) and include:

  1. A clear description of the problem or suggestion.
  2. Steps to reproduce (for bugs).
  3. Hebe version (see **About Hebe** in the menu).
  4. Any screenshots or logs that help illustrate the issue.

---

> **Still have questions?** Feel free to join the discussion or open an issue on our [Hebe Releases repo](https://github.com/g-giannis/hebe-releases).
# Getting Started

## 1. System Requirements
- macOS 10.15 (Catalina) or later
- Xcode 11 or later (for Xcode-integration features)
- Git installed (for Git commands)
- CocoaPods installed (for Pod commands)

## 2. Installation

1. Download the latest Hebe.app from [releases](https://github.com/g-giannis/hebe-releases/releases).  
2. Move `Hebe.app` into `/Applications`.  
3. Launch Hebe from Launchpad or Spotlight.
4. Follow the instructions in the quick guide below


https://github.com/user-attachments/assets/10d8a8ad-6318-4443-9a8a-bda20ee34843




> **Note:** The first time you launch Hebe, you’ll need to grant accessibility permissions under **System Preferences → Security & Privacy → Privacy → Accessibility** so Hebe can listen for keyboard shortcuts.

## 3. Initial Setup

1. Open Hebe’s Preferences:  
   - Click the **Hebe** menu in the macOS menu bar → **Preferences**.

2. Add projects:  
   - Go to **Preferences → Projects**.  
   - Click **➕** and select any Xcode project folder to add.  
   - This enables the **Open Project** command, which can be executed whether Xcode is running or not.
> 💡 Pro Tip: You can import multiple projects at once by dragging the folder which contains the `.xcworkspace` or `.xcodeproj` files into the projects side list. Hebe will automatically import all `.xcworkspace` as projects.

## 4. Launching & Basic Usage

- **When Xcode isn’t running**  
  - Press Hebe's hotkey (default: ⌘ + Shift + Return)  
  - You should see **Open Project** in the list.

- **When Xcode is running**  
  - Press Hebe’s hotkey to open the command palette.  
  - Start typing (e.g., “stash,” “pod install,” “clean data”) and hit ↩︎ to execute.

### 5. Keyboard Shortcuts

| Action                           | Shortcut              |
|----------------------------------|-----------------------|
| Open Hebe command palette        | ⌘ + Shift + Return    |
| Navigate up/down in panel        | ↑ / ↓                 |
| Confirm selection                | ↩︎                    |
| Dismiss panel                    | Esc                   |

---

> **Next:** See [Use Cases](Use%20Cases) to understand which commands you’ll use day-to-day.

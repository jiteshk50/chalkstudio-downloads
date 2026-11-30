# ChalkStudio — Installation Guide (Windows, macOS & Linux)

Welcome to **ChalkStudio**, a cross-platform teaching whiteboard and recording studio designed for educators, tutors, and content creators.

Follow the instructions below for your operating system.

---

## 1. Windows (`ChalkStudio Setup X.Y.Z.exe` or Portable)

### Option A: Standard Installer (`.exe`)
1. Download **`ChalkStudio Setup X.Y.Z.exe`** from the release folder.
2. Double-click the `.exe` file to start the installation wizard.
3. **If Windows Defender SmartScreen appears (*"Windows protected your PC"*):**
   - Click **More info**
   - Click **Run anyway**
   *(This appears because the free release is not signed with a paid commercial certificate.)*
4. Choose your preferred installation folder (or keep the default) and click **Install**.
5. Once complete, launch **ChalkStudio** from your **Desktop shortcut** or **Start Menu**.

### Option B: No-Install (Unpacked / Portable Folder)
1. If you received the **`win-unpacked`** folder (or a `.zip` archive), extract it to any folder on your PC.
2. Open the folder and double-click **`ChalkStudio.exe`**.
3. If SmartScreen appears, click **More info → Run anyway**.

---

## 2. macOS (`ChalkStudio-X.Y.Z.dmg` or `.zip`)

1. Download **`ChalkStudio-X.Y.Z.dmg`** (or `.zip`).
2. Double-click the `.dmg` file to mount it.
3. Drag the **ChalkStudio** icon into your **Applications** folder.
4. Open **Applications** and launch **ChalkStudio**.
5. **If macOS Gatekeeper blocks the app (*"cannot be opened because the developer cannot be verified"*):**
   - **Method 1 (GUI):** Right-click (or **Control + Click**) **ChalkStudio.app** in Applications → click **Open** → click **Open** in the confirmation dialog.
   - **Method 2 (macOS Sequoia / Sonoma Privacy & Security):** Go to **System Settings → Privacy & Security**, scroll down to the ChalkStudio message, and click **Open Anyway**.
   - **Method 3 (Terminal):** Run:
     ```bash
     xattr -cr /Applications/ChalkStudio.app
     ```
6. *(Optional)* Grant **Camera** and **Microphone** permissions in **System Settings → Privacy & Security** if you plan to use the built-in Recording Studio.

---

## 3. Linux (`.AppImage` or `.deb`)

### Option A: Universal `.AppImage` (Ubuntu, Fedora, Arch, Mint, Pop!_OS, etc.)
1. Download **`ChalkStudio-X.Y.Z.AppImage`**.
2. Open a terminal in your Downloads folder and make the file executable:
   ```bash
   chmod +x ChalkStudio-*.AppImage
   ```
3. Run ChalkStudio:
   ```bash
   ./ChalkStudio-*.AppImage
   ```
   - *Tip:* If your distro (e.g., Ubuntu 22.04/24.04) complains about missing `libfuse2`, install it with:
     ```bash
     sudo apt update && sudo apt install -y libfuse2
     ```
   - *Sandbox note:* If Electron reports a SUID sandbox error on some distros, run:
     ```bash
     ./ChalkStudio-*.AppImage --no-sandbox
     ```

### Option B: Debian / Ubuntu (`.deb` Package)
1. Download **`chalkstudio_X.Y.Z_amd64.deb`**.
2. Install via terminal (automatically resolves dependencies):
   ```bash
   sudo apt update
   sudo apt install ./chalkstudio_*.deb
   ```
3. Launch **ChalkStudio** from your application menu or by running `chalkstudio` in the terminal.

---

## Quick Controls & Shortcuts
- **`M` or Right-Click:** Open/Close the Circular Radial Quick Wheel (colors, tools, polygons, 3D shapes, geometry tools, eraser modes)
- **`Space + Drag` / Middle-Click:** Pan canvas
- **`Mouse Wheel`:** Zoom in/out
- **`Shift + Drag` (Shapes/Ruler/Protractor):** Snap proportions & 15° angles
- **`F1`:** Start / Stop Recording
- **`F2`:** Pause / Resume Recording
- **`F11`:** Toggle Fullscreen Mode
- **`Ctrl + Z` / `Ctrl + Y`:** Undo / Redo

---

## Support & Creator Contact
- **Creator:** Jitesh Kumar Sahu
- **Email:** jiteshk50@gmail.com
- **Phone / WhatsApp:** 9577158833

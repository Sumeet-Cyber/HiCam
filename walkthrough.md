# Walkthrough: hiCam v1.0.0 Linux AppImage Release

We have configured, packaged, and verified the first Linux desktop release of **hiCam** as an **AppImage** placed in the dedicated `release/` directory.

---

## 🛠️ Changes Made

### 1. Build & Release Configuration
- **[package.json](file:///home/sumeetj/space/code/projects/hiCam/package.json)**:
  - Added `"main": "electron/main.cjs"` to define the desktop entrypoint.
  - Added `"predist": "npm run build"` to automatically build the Vite production bundle before packaging.
  - Configured `electron-builder` under `"build"`:
    - Directed all release binaries to `release/` using `"directories": { "output": "release" }`.
    - Specified `"files": ["dist/**/*", "electron/**/*", "build/icon.png", "package.json"]` to package only needed runtime assets into `app.asar`.
    - Configured Linux packaging for `AppImage`, category `AudioVideo`, and custom high-resolution icon.
  - Added `electron` to `devDependencies`.

- **[vite.config.js](file:///home/sumeetj/space/code/projects/hiCam/vite.config.js)**:
  - Added `base: './'` so that Vite builds relative asset links (`./assets/...`) compatible with Electron's `file://` protocol.

- **[.gitignore](file:///home/sumeetj/space/code/projects/hiCam/.gitignore)**:
  - Added `release` to keep release binaries untracked in git.

---

### 2. Electron Integration & Permissions
- **[electron/main.cjs](file:///home/sumeetj/space/code/projects/hiCam/electron/main.cjs)**:
  - Creates the main 1280x800 application window.
  - Auto-grants camera and microphone permissions via `setPermissionCheckHandler` and `setPermissionRequestHandler` so native Linux webcam and microphone access works without permission popups.
  - Appends `WebRTCPipeWireCapturer` flag for Linux Wayland/X11 compatibility.
  - Loads `dist/index.html` from the local production bundle.

---

### 3. Application Assets
- **[build/icon.svg](file:///home/sumeetj/space/code/projects/hiCam/build/icon.svg)** and **[build/icon.png](file:///home/sumeetj/space/code/projects/hiCam/build/icon.png)**:
  - Created a 512x512 high-resolution icon matching hiCam's camera brand identity for Linux desktop integration and AppImage bundling.

---

## 🚀 Verification Results

### 1. AppImage Build
Ran `npm run dist`, which triggered `vite build` followed by `electron-builder --linux AppImage`.
The build succeeded and produced the binary in `release/`:

```
-rwxr-xr-x 1 sumeetj sumeetj 103M Sep 12 16:28 release/HiCam-1.0.0.AppImage
```

### 2. AppImage Bundle Inspection
Extracted and inspected the internal squashfs structure:
- **Desktop Entry**: `hicam.desktop` configured with `StartupWMClass=HiCam`, `Categories=AudioVideo;`, and `Icon=hicam`.
- **Icon**: Bundled at `usr/share/icons/hicolor/512x512/apps/hicam.png`.
- **Application Bundle (`app.asar`)**:
  - `dist/index.html`
  - `dist/assets/*`
  - `electron/main.cjs`
  - `build/icon.png`
  - `package.json`

---

## 📦 How to Run the AppImage

From your terminal on Linux:
```bash
./release/HiCam-1.0.0.AppImage
```
Or double-click the AppImage file in your file manager.

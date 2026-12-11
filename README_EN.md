# PSCRCPY

> An enhanced QtScrcpy build for "mobile game + keyboard & mouse" on PC.
> High-precision mouse aiming, automatic keymap loading, and a built-in visual keymap editor.

**[简体中文](README.md)** ｜ English

Current version **v4.2.8**

## Features

- **High-precision mouse** — On Windows, raw mouse input (Raw Input) is read directly, so aiming never loses pixels. Toggle it in the launch panel; the multiplier applies in real time.
- **Keymaps load automatically** — PSCRCPY remembers the last keymap you used and loads it on connect.
- **Visual keymap editor** — Align keys against a real device screenshot; press a key to bind it.
- **Aim assist** — YOLO pose detection pulls the crosshair toward the target's head. `F8` toggles it, `F9` shows boxes.
- **Input self-healing** — If a touch ever gets stuck, click "Fix Input" to release it without rebooting the phone.
- **Clean** — No promotional text in the startup log; the version is shown in the title bar.

## Download

| Platform | File |
|---|---|
| Windows 10 / 11 | `PSCRCPY-v4.2.8.zip` |
| macOS Apple Silicon (M1 – M4) | `PSCRCPY-macos-arm64.zip` |
| macOS Intel | `PSCRCPY-macos-x64.zip` |
| macOS keymap editor | `PSCRCPY-Keymap-Editor-macOS.zip` |
| macOS usage notes | `PSCRCPY-macOS-README.txt` |

All files are on the [Releases](https://github.com/olkiqo/PSCRCPY/releases) page.

---

## 1. Preparing your phone (read this first)

PSCRCPY talks to the phone over adb, so **USB debugging must be enabled**. Menu names differ slightly between vendors; the steps below cover the common cases.

### 1.1 Enable Developer options

Developer options are hidden by default:

| System | Steps |
|---|---|
| Most Android phones | Settings → About phone → tap "Build number" 7 times until "You are now a developer" appears |
| Xiaomi / Redmi (HyperOS, MIUI) | Settings → My device → All specs → tap "OS version" 7 times |
| OPPO / OnePlus / realme | Settings → About device → Version info → tap "Version number" 7 times |
| vivo / iQOO | Settings → About phone → tap "Software version" 7 times |
| Huawei / Honor | Settings → About phone → tap "Build number" 7 times |

If you see "You are already a developer", it is already enabled — skip to the next step.

### 1.2 Enable "USB debugging"

Settings → System → Developer options (some phones put it under Settings → More settings / Additional settings), then turn on:

- **USB debugging** (required)
- **Install via USB** (needed on some models; recommended)
- **USB debugging (Security settings)** (required on Xiaomi/Redmi for simulated taps; recommended)

> OPPO / OnePlus / realme additionally need "**Disable permission monitoring**" turned on, otherwise the permission dialog reappears on every connection.

### 1.3 Connect the phone with a USB cable

- Use a cable that supports **data transfer**; charge-only cables will not work.
- After plugging in, the notification shade shows the USB mode. **Choose "File transfer / MTP"** (on some phones, "Charging only" suppresses the authorization dialog).

### 1.4 Authorize the computer on the phone

A dialog asks "**Allow USB debugging?**". Tick "**Always allow from this computer**" and tap **Allow**.

If no dialog appears:

1. Unplug and replug the cable.
2. In Developer options, tap "**Revoke USB debugging authorizations**", then reconnect.
3. Make sure the USB mode is "File transfer".

### 1.5 Confirm the computer sees the phone

PSCRCPY ships its own adb. Open Command Prompt (Win + R → `cmd`), `cd` into the extracted folder and run:

```bat
adb devices
```

Expected output:

```
List of devices attached
3B66AK0085B00000        device
```

`device` means it is ready — start PSCRCPY.

| Output | Meaning | What to do |
|---|---|---|
| Empty list | No device detected | Try another cable / USB port; check the USB mode is "File transfer" |
| `unauthorized` | Not authorized | Check the phone screen for the dialog; tick "Always allow" and tap Allow |
| `offline` | Connection is broken | Replug the cable, or restart the adb service on the phone |
| `no permissions` | Insufficient permissions | Linux needs udev rules; on Windows reinstall the driver |

### 1.6 Windows drivers

Windows 10 / 11 usually installs the driver automatically. If the phone shows a yellow warning icon in Device Manager:

1. Install the vendor's official USB driver (Xiaomi Assistant, OPPO Suite, etc.).
2. Or install the [Google USB Driver](https://developer.android.com/studio/run/win-usb).
3. Replug the cable afterwards.

macOS and Linux need no extra driver.

---

## 2. Using PSCRCPY on Windows

1. **Extract** `PSCRCPY-v4.2.8.zip` to any folder (do **not** run it from inside the archive).
2. Connect the phone, enable USB debugging and authorize it (see section 1).
3. Double-click **`PSCRCPY.exe`**.
4. Click "**Refresh device list**" and select your phone.
5. Click "**Start server**" and wait a few seconds for the mirroring window.
6. Open "**Launch configuration**" in the mirroring window to set:
   - **Keymap** — defaults to `cj2.json` (Game for Peace); pick another script for other games.
   - **Raw mouse** — enables high-precision mouse input (recommended).
   - **Raw ×** — sensitivity multiplier from `0.1` to `10`, **applied immediately** without restarting.
   - **Resolution** — choose "Original" if the PC is fast enough, lower it if it stutters.
7. Back in the mirroring window, press **`~`** (the key above Tab) to enter keymap mode; press it again to exit.

In keymap mode: moving the mouse turns the view, left click fires, and the keyboard handles movement, ADS, reload, etc., depending on the active script.

> If input gets stuck (the character keeps running, or the view keeps spinning), click "**Fix Input**" in the launch panel. It releases the stuck press immediately — no need to reboot the phone or reconnect.

---

## 3. Using PSCRCPY on macOS

1. Check your chip first:

   ```bash
   uname -m
   ```

   - `arm64` → use `PSCRCPY-macos-arm64.zip`
   - `x86_64` → use `PSCRCPY-macos-x64.zip`

2. Extract and drag `PSCRCPY.app` into **Applications**.
3. If macOS reports "unidentified developer" on first launch, run:

   ```bash
   xattr -dr com.apple.quarantine /Applications/PSCRCPY.app
   ```

   Then **right-click → Open**.
4. Prepare the phone as in section 1 (no driver needed on macOS).
5. The rest is the same as Windows: refresh devices → start server → pick a keymap → press `~`.

> The macOS build has no Raw × control (Raw Input is Windows-only). Tune `speedRatioX` / `speedRatioY` in the keymap file instead.

---

## 4. Aim assist (YOLO pose detection)

Detects other players on the mirrored frame and pulls the crosshair toward their head.

- Requires the `aim\` folder next to the executable; both files are mandatory:
  - `aim\yolov8n-pose.onnx` — 12.9 MB, pose model
  - `aim\onnxruntime.dll` — 10.3 MB, inference runtime
- Inference runs on its own thread, so mirroring keeps its frame rate; about 14-30 ms per frame
- The head point comes from pose keypoints: nose, then eyes, then ears; the box top is used as a fallback

| Hotkey | Action |
|---|---|
| `F8` | Toggle aim assist |
| `F9` | Show / hide detection boxes |

Parameters in "Start Config":

| Parameter | Description |
|---|---|
| Enable | Turn it on; `F8` toggles it during play |
| Show boxes | Draw the target box and head point so you can judge detection quality |
| Skip downed / dead | On by default. Downed enemies and corpses are ignored and the next target is used |
| Range | Only look for targets inside this square around the crosshair, 300-900 px |
| Strength | 5-100; too high oscillates, 50-60 is a good start |
| Head offset | Fallback height when keypoints are missing, 12% by default |

Notes:

- Only active in keymap mode (mouse capture is required)
- Your own character is excluded automatically in third-person view
- Box colours: green = standing, amber = crouching, grey dashed = downed/corpse (skipped)
- Pose is decided from the box aspect ratio, whether head keypoints exist, whether the head is above the shoulders, and knee position relative to the hips
- Prone or occluded targets lose keypoints, so accuracy drops
- Log: `%APPDATA%\PSCRCPY\PSCRCPY\aim.log`; `hit` means a target was detected

## 5. Keymap editor

PSCRCPY ships a visual keymap editor: **align against a real screenshot, click to place a key, press a key to bind it**, then write the result back with automatic backups.

### 5.1 Opening the editor

| Platform | How to open |
|---|---|
| Windows | Double-click `键位编辑器\PSCRCPY-Keymap-Editor.exe` in the extracted folder (no Python required) |
| macOS | Download `PSCRCPY-Keymap-Editor-macOS.zip`, extract, then double-click `启动键位编辑器.command` |
| Developers | Run `python server.py` inside the extracted `键位编辑器\` folder and open `http://127.0.0.1:8765` |

The Windows standalone build starts a local server and opens a chrome-less app window. **Closing that window exits the editor**; no background process is left behind.

### 5.2 Interface overview

Top toolbar:

| Button | Purpose |
|---|---|
| **Capture from device** | Grabs the current phone screen via adb as the alignment background (recommended; most accurate coordinates) |
| **Open local image** | Uses a local screenshot as the background |
| **Paste image** | Pastes a screenshot from the clipboard (Ctrl+V) |
| **Auto-crop black bars** | Removes black bars from a local screenshot to avoid coordinate offset |
| **Restore full image** | Undoes the crop |
| **File** | The keymap file to edit, `cj2.json` by default |
| **Reload** | Re-reads that file from disk |
| **Write to** | `Both (recommended)` / `Runtime dir only` / `Template dir only` |
| **Replace now** | Saves and writes back to the keymap file (backed up first) |
| **Download JSON** | Downloads the result instead of writing it into QtScrcpy |
| Status light (top right) | Green = server online; red means the background server stopped — restart the editor |

The right panel has two tabs:

- **Visual editing** — the graphical workflow, used day to day.
- **Raw JSON** — edit the JSON directly, then click "Apply JSON to editor" to sync back.

### 5.3 Building a keymap in 6 steps

1. **Connect the phone**, click "**Capture from device**", and grab an in-game screen (enter the lobby or training ground first).
2. Click "**+ Add key**"; the cursor becomes a crosshair — click where the button is on screen.
3. In the editor box that appears, **press the keyboard key you want to bind** (or click "Bind key"); the name is filled in as `Key_XX`.
4. Drag the marker to fine-tune, or type exact `x` / `y` values in the fields.
5. Repeat steps 2–4 for fire, ADS, jump, reload, backpack, etc.
6. Click "**Replace now**" to save.

> Coordinates are **relative** (0–1, origin at the top-left corner), so `x = 0.5, y = 0.5` is the exact center. A device capture matches the real game frame, so wherever you click is where the key lands.

### 5.4 View parameters (mouse sensitivity)

The "**View parameters (mouseMoveMap)**" section:

| Parameter | Description |
|---|---|
| `startPos` x / y | Anchor used for view dragging — where the drag starts on screen. It defaults near the center; use "**Place on image**" and click the image to move it |
| `speedRatioX` / `speedRatioY` | Horizontal / vertical sensitivity. **Smaller is more sensitive, larger is slower**; the two can differ so you can tune horizontally and vertically independently |

Tuning tip: set X and Y equal first. If horizontal turning is too fast, increase X; if vertical is too slow, decrease Y. After each change click "Replace now", then **re-select the keymap** in PSCRCPY and press `~` to apply.

> On Windows you can also fine-tune with "Raw ×" in the launch panel; that applies instantly without editing JSON.

### 5.5 Small eyes (field of view zoom)

The "**smallEyes (field of view)**" section configures the ADS/FOV button:

| Item | Description |
|---|---|
| Trigger key | Which key triggers it; defaults to `Key_Alt` |
| Position x / y | Where the small-eyes button is on screen; use "Place on image" to set it |
| Delete small eyes | Removes `mouseMoveMap.smallEyes` from the file if you do not need it |
| Type | Fixed to `KMT_CLICK` (small eyes is a normal tap) |

### 5.6 Key node types

Select any node in the "**Key nodes**" list and change its `type`:

| Type | Description |
|---|---|
| `KMT_CLICK` | Single tap — for fire, ADS, reload, jump |
| `KMT_CLICK_TWICE` | Double tap — for actions that need two taps |
| `KMT_STEER_WHEEL` | Steering wheel / joystick — for movement and driving; it adds `centerPos` plus up/down/left/right keys and `offset` values |

Each node also supports:

- `comment` — a readable label only
- `key` — the bound key
- `switchMap` — when ticked, pressing this key switches to another keymap script (for multi-keymap setups)

### 5.7 Mouse button support

The full set of mouse buttons can be bound:

| Button | Key name |
|---|---|
| Left button | `LeftButton` |
| Right button | `RightButton` |
| Middle button | `MiddleButton` |
| Side button 4 | `XButton1` |
| Side button 5 | `XButton2` |

So you can bind fire to left click, ADS to right click, and reload or prone to a side button.

### 5.8 Writing, backups and applying changes

- "Write to" has three options:
  - **Both (recommended)** — writes to the runtime folder and the template folder; safest
  - **Runtime dir only** — only `%APPDATA%\PSCRCPY\PSCRCPY\keymap`
  - **Template dir only** — only the `keymap` folder in the install directory
- Every write creates a **`.bak-<timestamp>` backup** in the same folder, so a bad edit is easy to undo.
- **To apply:** return to the PSCRCPY window → re-select the keymap (or restart PSCRCPY) → press `~` to enter keymap mode.

### 5.9 Tips

- Switch the UI between **Chinese / English** in the top right; the choice is remembered.
- If you used the wrong background image, just capture again — placed keys are kept.
- To build a new keymap from scratch: change "File" to a new name (e.g. `my.json`) → edit → "Replace now" creates the file.
- To reuse someone else's config: paste the JSON in the **Raw JSON** tab → click "Apply JSON to editor" → "Replace now".

### 5.10 Editor troubleshooting

| Symptom | Cause and fix |
|---|---|
| Status light turns red ("server offline") | The background server window was closed. Restart the editor. |
| Capture fails with `Failed to fetch` | Same as above — the server is not running. |
| macOS: double-clicking `.command` does nothing | Run `chmod +x 启动键位编辑器.command` in Terminal; if Gatekeeper blocks it, run `xattr -dr com.apple.quarantine PSCRCPY-Keymap-Editor` |
| macOS: adb not found | `brew install android-platform-tools`, or point the `ADB_PATH` environment variable at adb |
| Device list is empty | The phone is not connected or not authorized — see section 1 |
| Coordinates are off | Use "Capture from device" instead of a local screenshot; for local images click "Auto-crop black bars" first |
| Changes have no effect | Re-select the keymap in PSCRCPY, then press `~` |

---

## 6. Keymap JSON structure

Keymap files live in `keymap/` and are plain JSON:

```json
{
  "switchKey": "Key_QuoteLeft",
  "mouseMoveMap": {
    "startPos": { "x": 0.5299, "y": 0.4112 },
    "speedRatioX": 4.5,
    "speedRatioY": 4.5,
    "smallEyes": {
      "comment": "small eyes",
      "type": "KMT_CLICK",
      "key": "Key_Alt",
      "pos": { "x": 0.7669, "y": 0.3134 },
      "switchMap": false
    }
  },
  "keyMapNodes": [
    {
      "comment": "fire",
      "type": "KMT_CLICK",
      "key": "LeftButton",
      "pos": { "x": 0.79, "y": 0.717 },
      "switchMap": false
    }
  ]
}
```

| Field | Description |
|---|---|
| `switchKey` | Toggles keymap mode; defaults to `Key_QuoteLeft` (the `~` key) |
| `mouseMoveMap.startPos` | View-drag anchor, relative coordinates |
| `mouseMoveMap.speedRatioX/Y` | View sensitivity; **larger means slower** |
| `mouseMoveMap.smallEyes` | Small-eyes config; safe to delete if unused |
| `keyMapNodes[].type` | `KMT_CLICK` / `KMT_CLICK_TWICE` / `KMT_STEER_WHEEL` |
| `keyMapNodes[].key` | Keyboard key name `Key_XX`, or a mouse button such as `LeftButton` |
| `keyMapNodes[].pos` | Tap position, relative coordinates |
| `keyMapNodes[].centerPos` | Steering-wheel type only: joystick center |
| `keyMapNodes[].switchMap` | Whether pressing switches keymap scripts |

All coordinates are **relative values from 0 to 1** with the origin at the top-left corner, so one keymap works at any resolution.

---

## 7. FAQ

| Question | Answer |
|---|---|
| Cannot connect / device list is empty | See section 1 — check USB debugging, the authorization dialog, and that the USB mode is "File transfer" |
| Pressing `~` does nothing | The keymap was not loaded (select it once in the launch configuration), or the game is not in the foreground |
| The mouse moves but the game ignores it | You are not in keymap mode (press `~`), or wrong keys are bound |
| Sensitivity feels wrong | Windows: adjust "Raw ×". Any platform: tune `speedRatioX/Y` — smaller is more sensitive |
| The view is too twitchy or occasionally snaps | Increase `speedRatio` to lower sensitivity; make sure `startPos` is not on top of an ability button |
| A key gets stuck (character runs by itself, view spins) | Click "Fix Input" in the launch panel; if that fails, reconnect the phone |
| Do I need a new keymap per game? | Yes, each game needs its own script; build it with the same editor workflow |
| No "Raw mouse" option in the launch panel | Windows only; the macOS build uses system mouse events |

---

## 8. Folders

| Content | Windows | macOS |
|---|---|---|
| Config | `%APPDATA%\PSCRCPY\PSCRCPY\config\` | `~/Library/Application Support/PSCRCPY/PSCRCPY/config/` |
| Keymaps | `%APPDATA%\PSCRCPY\PSCRCPY\keymap\` | `~/Library/Application Support/PSCRCPY/PSCRCPY/keymap/` |
| Program | The extracted folder (`adb.exe`, `scrcpy-server`, `keymap\` templates, `键位编辑器\`) | Inside `PSCRCPY.app` |

---

## 9. Building from source

Windows (Qt 5.15.2 + MinGW 8.1 + CMake):

```bat
cmake -S . -B build -G Ninja -DCMAKE_BUILD_TYPE=Release -DCMAKE_PREFIX_PATH=<Qt path>
cmake --build build
```

macOS builds run on real macOS runners in GitHub Actions and upload straight to Releases:

- `.github/workflows/macos-arm64.yml` — Qt 6.5.3, `macos-15`, arm64 output
- `.github/workflows/macos-x64.yml` — Qt 5.15.2, `macos-15-intel`, x86_64 output

Source archive: `pscrcpy-src.zip` in the repository root.

---

## 10. Credits and license

Based on [QtScrcpy](https://github.com/barry-ran/QtScrcpy) (Apache-2.0); the keymap editor is an independent implementation (MIT).

Original copyright belongs to barry-ran and the QtScrcpy contributors. This project is distributed under Apache-2.0.

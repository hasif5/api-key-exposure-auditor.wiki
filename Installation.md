# Installation

The repository folder is the extension. There is nothing to build.

## Option A: one-command install

Downloads and unpacks the extension.

```powershell
# Windows PowerShell
iwr -useb https://raw.githubusercontent.com/hasif5/api-key-exposure-auditor/main/install.ps1 | iex
```

```bash
# macOS / Linux
curl -fsSL https://raw.githubusercontent.com/hasif5/api-key-exposure-auditor/main/install.sh | bash
```

## Option B: clone

```bash
git clone https://github.com/hasif5/api-key-exposure-auditor.git
```

## Option C: release zip

Download the latest `.zip` from [Releases](https://github.com/hasif5/api-key-exposure-auditor/releases/latest) and unzip it.

## Load it into the browser

1. Open `chrome://extensions` (Chrome) or `edge://extensions` (Edge).
2. Enable **Developer mode** (top-right toggle).
3. Click **Load unpacked** and select the extension folder (the one containing `manifest.json`).

The toolbar badge shows the number of distinct keys found on the active tab.

## Updating

Pull or re-download the new version, then click the reload icon on the extension's card at `chrome://extensions`. Stored findings persist across reloads. Use the dashboard's **Clear all** to reset them.

## Next

[Usage](Usage)

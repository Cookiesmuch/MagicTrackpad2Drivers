# Magic Trackpad 2 Unified Driver

**Provider:** Fierin & Claude  
**Version:** 1.0.0  
**Covers:** Magic Trackpad 2 — USB (Lightning + USB-C) and Bluetooth

---

## What this is

A single INF that installs the correct driver components for your Magic
Trackpad 2 regardless of whether it's connected over USB or Bluetooth,
from one entry in Driver Store Explorer.

It merges:
- **Bingxing Wang's AmtPtp driver** (`AmtPtpDeviceUsbUm.dll`,
  `AmtPtpHidFilter.sys`) — best-in-class USB touch quality and the
  control panel app support
- **Apple's Boot Camp BT driver** (`ApplePrecisionTrackpadBluetooth.sys`)
  — the BT activation sequence that wakes the trackpad from basic mode
  into full multitouch over Bluetooth

The Magic Utilities / AmtPtp control panel app continues to work for
**both** wired and wireless connections because the registry keys and
HID report paths it uses are preserved exactly.

---

## Files required (put all of these in the same folder)

```
MagicTrackpad2Unified.inf              ← this file
MagicTrackpad2Unified.cat             ← new catalog (see Signing below)
AmtPtpDeviceUsbUm.dll                 ← from Bingxing's AmtPtp package
AmtPtpHidFilter.sys                   ← from Bingxing's AmtPtp package
ApplePrecisionTrackpadBluetooth.sys   ← from Apple Boot Camp BT package
AmtPtpDevice.cat                      ← original catalog (keep for binary validation)
ApplePrecisionTrackpadBluetooth.cat   ← original catalog (keep for binary validation)
```

Copy all of these into one folder. You already have all the `.sys`/`.dll`/`.cat`
files from the two driver packages you were using separately.

---

## Signing — required before installation

Windows requires every INF to have a signed catalog. The `.sys` and `.dll`
files are already signed by their original authors and don't need
re-signing. Only the new `.inf` needs a catalog.

### Option A — Test signing (personal use, easiest)

```bat
:: Run as Administrator. Reboot after.
bcdedit /set testsigning on
```

Then generate a self-signed catalog:

```bat
:: From the driver folder (requires Windows SDK / WDK inf2cat + signtool)
inf2cat /driver:. /os:10_X64,Server10_X64
signtool sign /fd sha256 /a MagicTrackpad2Unified.cat
```

If you don't have inf2cat, use **[CertMgr + MakeCert](https://learn.microsoft.com/en-us/windows-hardware/drivers/install/test-signing)**
or the WDK tools. The WDK is a free download from Microsoft.

### Option B — Skip the catalog entirely (test signing mode only)

With test signing enabled, pnputil accepts unsigned drivers:

```bat
pnputil /add-driver MagicTrackpad2Unified.inf /install
```

### Option C — WHQL submission (for sharing/distribution)

Submit to the Windows Hardware Compatibility Program via
[partner.microsoft.com](https://partner.microsoft.com). Not needed for
personal use.

---

## Installation via Driver Store Explorer

1. Uninstall your current trackpad drivers:
   - Open **Driver Store Explorer (Rapr.exe)**
   - Find and delete `amtptpdevice.inf` (Bingxing's package)  
   - Find and delete `appleprecisiontrackpadbluetooth.inf` (Apple BT)
   - Disconnect the trackpad while doing this

2. Add the unified driver:
   - In Driver Store Explorer → **Add Driver**
   - Browse to the folder containing `MagicTrackpad2Unified.inf`
   - Check **"Install"** so it takes effect immediately

3. Reconnect your trackpad (USB or BT — both should work now)

---

## Installation via pnputil (command line)

```bat
:: As Administrator
pnputil /add-driver "C:\path\to\MagicTrackpad2Unified.inf" /install /subdirs
```

---

## Verifying it worked

Open **Device Manager → Human Interface Devices**. You should see:

**Wired:**
- `Apple Magic Trackpad 2 (USB)` — using `AmtPtpDeviceUsbUm.dll`

**Bluetooth (three entries, all from this INF):**
- `Apple Magic Trackpad 2 (Bluetooth)` — BTHENUM layer, BT init
- `Apple Magic Trackpad 2 (Bluetooth PTP Filter)` — HID Col01, touch data
- `Apple Magic Trackpad 2 (Bluetooth Auxiliary)` — HID Col02, null device

If you see any yellow exclamation marks, right-click → Update Driver →
Browse my computer → select the folder with this INF.

---

## Control panel compatibility

The AmtPtp / Magic Utilities control panel reads and writes settings via
the `HKR` device registry keys and HID feature reports (Report 0x07,
0x08, 0x09). This INF preserves those paths exactly, so the control
panel continues to work for both USB and BT connections.

One caveat: the control panel may enumerate only the USB device instance
if it searches by hardware ID. If settings don't apply over BT, try
connecting via USB, making your changes, then switching to BT — the
trackpad firmware retains haptic/mode settings across connections.

---

## Uninstalling

```bat
:: Find the published name first
pnputil /enum-drivers | findstr "MagicTrackpad2Unified"

:: Then remove it (replace oemXX.inf with the actual name found above)
pnputil /delete-driver oemXX.inf /uninstall
```

Or use Driver Store Explorer → select the package → Delete.

---

## Troubleshooting

**Bluetooth touchpad does nothing after pairing**  
The BTHENUM driver didn't load. Check Device Manager for the raw BT
device (under Bluetooth, not HID). Right-click → Update Driver → point
to this folder.

**"Windows requires a digitally signed driver"**  
Test signing is not enabled. Run `bcdedit /set testsigning on` and reboot,
or sign the catalog properly (see Signing section).

**Control panel can't find the device**  
The control panel may need the device instance path. Check that the
FriendlyName registry value was written: open `regedit`, search for
`Apple Magic Trackpad 2` under `HKLM\SYSTEM\CurrentControlSet\Enum`.

**Reverting**  
Reinstall the original two packages separately via Driver Store Explorer.
The original `.cat` files are still in the package folder — add them
back the same way you added this one.

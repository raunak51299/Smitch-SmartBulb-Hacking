# Smitch Smart Bulb Hacking Guide

The company behind the Smitch smart bulb has gone out of business, which caused the bulb to stop functioning through its official app. This guide explains how to hack the Smitch smart bulb, which is based on the TYWE3L module, and flash WLED firmware to regain control of the RGB+CCT LEDs. One can also use other binaries like tasmota using this guide.

---

## Components Required

1. Smitch Smart Bulb (TYWE3L module-based). [mine](https://templates.blakadder.com/smitch_SB161001-B22.html)
2. USB to TTL adapter (e.g., FTDI adapter) or as I have used the ESP32-WROOM-32 for serial flashing.
3. Soldering tools and jumper wires
4. Computer with a flashing tool (e.g., `esptool.py`) or web installer

---

## Pins

| GPIO Pin | Function                                    |
| -------- | ------------------------------------------- |
| GPIO04   | PWM1 - Red                                  |
| GPIO12   | PWM2 - Green                                |
| GPIO14   | PWM3 - Blue                                 |
| GPIO05   | PWM4 - Warm White                           |
| GPIO13   | PWM5 - Cold White                           |
| GPIO00   | Flash Mode (connect to GND during flashing) |

![image](https://github.com/user-attachments/assets/8c298bfa-4df6-4619-8b88-a9c217428250)

![temp_image_20250412_000703_1ae801d6-9aca-4558-8d0f-3d33fd5b1823](https://github.com/user-attachments/assets/2de4e5a5-0510-4357-820e-92417bc3b2e7)

![image](https://github.com/user-attachments/assets/72dbd71f-cc15-4369-ab7b-230ce75c2e49)


---

## Steps to Hack the Bulb

### 1. Open the Bulb

Carefully open the Smitch smart bulb to expose the PCB. Identify the TYWE3L module and locate its pins as shown in the schematic above.

### 2. Solder Wires

Solder wires to the following pins on the TYWE3L module:

- **TX**
- **RX**
- **VCC (3.3V)**
- **GND**
- **GPIO00 -> gnd** (for enabling flash mode)

Refer to this images for soldering pins.

![undefined - Imgur](https://github.com/user-attachments/assets/c6386fd0-6396-46fd-8bc2-05c1d284b78a)

### 3. Prepare for Flashing

1. Connect the wires to a USB to TTL adapter as follows:

   - **TX** -> **RX** on the adapter
   - **RX** -> **TX** on the adapter
   - **VCC** -> **3.3V** on the adapter
   - **GND** -> **GND** on the adapter
   - **GPIO00** -> **GND** (for flash mode)

OR in my case due to unavailibility of adapter I used my nodemcu esp32-wroom-32 microcontroller instead
remember to connect the en pin to gnd to disable the onboard chip and to connect  **TX** -> **TX** and  **RX** -> **RX**.
![WhatsApp Image 2025-01-01 at 09 19 31_2fd78def](https://github.com/user-attachments/assets/98a41cf0-9d3e-44c4-a86a-64d1e2da38e4)



### 4. Flash WLED Firmware

1. Use the [WLED Web Installer](https://install.wled.me/) for an easier flashing process.

2. Follow the on-screen instructions to select your device and flash [the firmware.](https://github.com/Aircoookie/WLED)

3. If you prefer manual flashing, download the latest WLED firmware binary and use a tool like `esptool.py.`

4. Install the Python tool `esptool.py` by running:

   ```bash
   pip install esptool
   ```

5. Erase the existing firmware:

   ```bash
   esptool.py --port <PORT> erase_flash
   ```

6. Flash the WLED firmware:

   ```bash
   esptool.py --port <PORT> --baud 115200 write_flash -fm dout 0x0 <WLED_BINARY>
   ```

   Replace `<PORT>` with your USB port (e.g., `/dev/ttyUSB0` or `COM3`) and `<WLED_BINARY>` with the path to the WLED binary file.

7. Disconnect **GPIO00** from GND and restart the bulb.

### 5. Configure WLED

1. Connect to the WLED access point (SSID: `WLED-AP`). (password: wled1234)
2. Open the WLED web interface by navigating to `http://4.3.2.1`.
3. Set up Wi-Fi credentials to connect the bulb to your network.
4. Configure the GPIOs for LED control:
   - Open the "LED Preferences" section.
   - Set the following:
     - **GPIO04** -> PWM1 (Red)
     - **GPIO12** -> PWM2 (Green)
     - **GPIO14** -> PWM3 (Blue)
     - **GPIO05** -> PWM4 (Warm White)
     - **GPIO13** -> PWM5 (Cold White)

![image](https://github.com/user-attachments/assets/b9d26308-e3e6-41e6-9f4f-c0d98e66ed53)

---

## Updating WLED Later — Keep AutoSave (Custom ESP02 Build)

> Tested with WLED **16.1.0** on the Smitch SB161001-B22 above (TYWE3L /
> ESP8266, **2 MB flash**, `"release":"ESP02"` in `/json/info`).

### Why a custom build is needed

Because this is a bulb on a wall switch, turning the mains off and on again
should bring it back in the last colour/brightness you set. WLED by itself
only applies a fixed *boot preset*, so on its own it does not remember the
last manually-set state across a power cycle.

That is what the **AutoSave usermod** (`usermod_v2_auto_save`) is for. After a
manual change has settled for `AUTOSAVE_AFTER_SEC` seconds it saves the state
to a preset (here preset **100**, timestamp-named `~ MM-DD HH:MM:SS ~`), and on
the first loop after boot it loads that preset again — so a mains power cycle
restores the last manual state instead of the boot preset/brightness.

Stock WLED builds (including stock `ESP02`) only bundle the AudioReactive
usermod, **not** AutoSave. Updating this bulb with a stock binary therefore
silently loses the feature: the boot still succeeds and Wi-Fi/LED-pins/presets
are preserved, but the `Autosave` section disappears from `cfg.json` (`um`
then only contains `AudioReactive`), preset 100 stops updating, and the bulb
boots to the configured boot preset instead of the last state. The original
build for this bulb was custom-compiled for exactly this reason, so every
future WLED update needs a rebuild with AutoSave included.

Notes on AutoSave behaviour:

- The compile-time defines below only set the *defaults*; the values can be
  changed later in `Config → Usermods → Autosave` without rebuilding
  (the usermod bounds them to 10–3600 s and preset 100–250).
- With its default `autoSaveIgnorePresets`, simply applying an existing
  preset is *not* captured (to avoid duplicating presets). Make a manual
  colour/brightness tweak afterwards, wait for the settle time, and that
  state will be saved.

### What is `ESP02_min`?

`ESP02_min` is **not an older version** — it is the same WLED version built
with optional features stripped out (`[env:esp8266_2m_min]`). In 16.1.0 the
decompressed sizes were roughly: full ESP02 902,464 bytes, `ESP02_min`
761,504 bytes (sizes vary by version; the custom AutoSave build below was
906,000 bytes).

That matters because the TYWE3L has only 2 MB of flash: the 512 KB filesystem
(`2m512k` config) plus the running firmware leave little room to stage a
full OTA image beside it, so a direct full-to-full OTA can fail with
“not enough space”. Running the smaller `_min` build first frees enough room
for the full image — hence the two-step update below.

`_min` disables Alexa, HueSync, IR, MQTT, Adalight, Loxone, WebSockets,
ESPNow, 2D effects, particle systems, PixelForge and Improv Wi-Fi scan. Core
light control, Wi-Fi, the web UI, presets/config storage and — deliberately —
OTA stay enabled. Treat it purely as a stepping-stone/recovery build:

- do **not** save settings while running `_min` (settings belonging to the
  disabled features are dropped), and
- expect a firmware-validation prompt, because its release name
  (`ESP02_min`) differs from `ESP02`. Tick **Ignore firmware validation**
  (when scripting the upload, send `skipValidation=1` as a form field
  *before* the file field).

### 1. Build the custom firmware locally

You need Git, Node.js and Python 3.12 (the version WLED CI uses), plus
PlatformIO. On Windows, for example with `uv`:

```powershell
git clone --depth 1 --branch v16.1.0 https://github.com/wled/WLED.git
cd WLED
npm ci

uv python install 3.12
uv venv --python 3.12 .pio-venv
uv pip install --python .pio-venv\Scripts\python.exe platformio
```

(Or use any other Python 3.12 venv and `pip install -r requirements.txt`.)

Then patch the `[env:esp8266_2m]` section in `platformio.ini` — add the
AutoSave defines and the usermod, and change nothing else (board
`esp_wroom_02`, the `2m512k` ldscript and `-D WLED_RELEASE_NAME="ESP02"` must
stay as they are):

```ini
[env:esp8266_2m]
; ... board / platform / ldscript lines unchanged ...
build_flags = ${common.build_flags} ${esp8266.build_flags} -D WLED_RELEASE_NAME=\"ESP02\"
  -D WLED_DISABLE_PARTICLESYSTEM2D
  -D WLED_DISABLE_PARTICLESYSTEM1D
  -D USERMOD_AUTO_SAVE
  -D AUTOSAVE_AFTER_SEC=10
  -D AUTOSAVE_PRESET_NUM=100
  -D USERMOD_AUTO_SAVE_ON_BOOT=true
lib_deps = ${esp8266.lib_deps}
custom_usermods =
  audioreactive
  auto_save
```

`audioreactive` is kept to match the stock feature set (the earlier custom
build for this bulb had AutoSave only; either works — AutoSave is tiny).
See the [AutoSave usermod readme](https://github.com/wled/WLED/tree/v16.1.0/usermods/usermod_v2_auto_save)
for the meaning of each define.

Build it:

```powershell
.\.pio-venv\Scripts\pio.exe run -e esp8266_2m
```

The first build downloads the ESP8266 toolchain/libraries and takes a few
minutes. The results land in `build_output\release\` as
`WLED_<version>_ESP02.bin` and `WLED_<version>_ESP02.bin.gz`. Rename your
local copy of the `.gz` (e.g. to `WLED_<version>_ESP02_autosave.bin.gz`) so
it can't be confused with the identically-named stock download.

### 2. Back up, then flash by OTA in two steps

Keep the bulb on stable power and near its access point during the update
(check `rssi` in `/json/info`; a weak signal makes OTA uploads painful).

1. **Back up first.** Download `/cfg.json` and `/presets.json` from the bulb
   (the *Backup presets* / *Backup configuration* links under
   `Config → Security & Updates`). Passwords are not included in the backup,
   but a normal OTA does not wipe the filesystem.
2. **Step 1 — stock `_min` build of the same version.** Download
   `WLED_<version>_ESP02_min.bin.gz` from the matching
   [WLED release](https://github.com/wled/WLED/releases). At
   `http://<bulb-ip>/update` (or *Manual OTA Update* / *Update WLED* under
   Security & Updates), upload it with **Ignore firmware validation**
   ticked. Wait for the reboot and confirm `/json/info` reports
   `"release":"ESP02_min"`. Do not save any settings in this state.
3. **Step 2 — your custom full build.** Upload your custom
   `ESP02.bin.gz` the same way, again with validation ignored.
4. **Expect a misleading error on step 2.** In 16.1.0 a gzipped update whose
   release name differs can report “Update failed! Firmware release name
   mismatch …” *after* the image is already written, yet the device still
   reboots into the uploaded image (WLED issue #6130). Do not retry blindly —
   poll `/json/info` until `uptime` resets and the version/release change.

Never use the stock **Auto update** button on this bulb, and never upload
`ESP8266` (4 MB), `ESP01` (1 MB), any `ESP32*` build, or the overclocked
`ESP02_160` variant to it — you want the plain **ESP02** build, and the file
whose name matches the `release` the bulb itself reports.

### 3. Verify AutoSave survived

1. `http://<bulb-ip>/json/info` should show the new version,
   `"release":"ESP02"`, and `u` containing `Autosave` (in the tested 16.1.0
   custom build `um` was `[32, 9]` = AudioReactive, Autosave) with the
   AutoSave toggle **on**.
2. `http://<bulb-ip>/cfg.json` should contain
   `um.Autosave = {enabled:true, autoSaveAfterSec:10, autoSavePreset:100, autoSaveApplyOnBoot:true}`.
   Also sanity-check that your network settings (SSID/static IP) and the LED
   instance from step 5 above (pins `[4,12,14,13,5]`) are still intact.
3. **Functional test:** manually change the colour/brightness (not just a
   preset tap), wait ~15 s, then check `/presets.json` — preset 100 should
   have a fresh timestamp name and the new brightness/colours.
4. Reboot with `http://<bulb-ip>/reset` (reboot only, **not** a factory
   reset) and poll `/json/state`: it should come back as `ps:100` with the
   state from step 3 — this is the same code path a wall-switch power cycle
   takes.
5. Finally set the light to whatever state you actually want, wait >10 s so
   AutoSave captures *that* as preset 100, and leave it there.

### If OTA fails entirely

Fall back to serial flashing the **uncompressed** custom binary, with the
bulb opened and powered from 3.3 V only (never AC mains while open, per the
Notes below):

```bash
esptool.py --port <PORT> --baud 115200 write_flash -fm dout 0x0 WLED_<version>_ESP02.bin
```

with GPIO00 held to GND for flash mode while you start the flash (steps
1–3 above). Flashing the stock `_min` binary over serial and then OTA-ing
the custom full build is the recovery route the `_min` build was made for.

### For the next WLED release

Repeat the whole flow for the new tag: fresh clone at that version, re-apply
the `platformio.ini` patch above (it does not carry over between clones),
rebuild, back up, `_min` step, custom step, verify. A stock update in
between will always drop AutoSave again — that is expected, not a config
problem on your part.

---

## Notes

1. Always ensure the power supply is 3.3V for the TYWE3L module.
2. Do not connect to AC mains while the bulb is opened; use the 3.3V pin to power it instead.

---

## Resources

- [Tasmota Getting Started Guide](https://tasmota.github.io/docs/Getting-Started/)
- [OpenHAB Community Discussion](https://community.openhab.org/t/noob-new-help-add-unlisted-smitch-wifi-lights-esp8266-google-alexa/96119/16)
- [WLED](https://kno.wled.ge/)

---

Happy Hacking!

---

## Flashing Smitch SB161001 (B22) to Tasmota Without Opening the Bulb

You can flash Tasmota Lite directly without opening the bulb or using a USB adapter.

### Direct-to-Lite Steps

1. **Download the firmware:** Get `tasmota-lite.bin.gz` from the [official Tasmota GitHub releases](https://github.com/arendst/Tasmota/releases).
2. **Put the bulb in reset mode:** Turn it on and off five times at two-second intervals until it starts pulsing or blinking.
3. **Connect to Wi-Fi:** Connect your PC to the bulb's Wi-Fi network, which usually appears as `Smitch_xxxx`.
4. **Open the update page:** Navigate to [http://192.168.4.1:1336/update](http://192.168.4.1:1336/update).
5. **Enter credentials** when prompted:
   - **Username:** `admin`
   - **Password:** `c21pdGNo`
6. **Flash the file:** Upload the `tasmota-lite.bin.gz` file you downloaded.
7. **Complete setup:** After the bulb restarts, connect to the new `tasmota-xxxx` Wi-Fi network and apply this template in **Configuration > Configure Other** to configure the colors:

   ```json
   {"NAME":"Smitch SB161001 - B22","GPIO":[0,0,0,0,416,419,0,0,417,420,418,0,0,0],"FLAG":0,"BASE":18}
   ```

Using the update page on port `1336` accesses the bulb's native bootloader. Flashing Lite directly keeps access to the Web UI and Console.

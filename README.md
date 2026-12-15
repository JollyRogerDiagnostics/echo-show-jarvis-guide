# Echo Show 8 (2nd gen, "athena") as a local voice assistant: TECHO5 + Goodix touch fix + Home Assistant + Jarvis with Grok

A field log of one complete, working build of an **Amazon Echo Show 8, 2nd gen (2021, codename `athena`)** turned into a private Home Assistant voice display. It wakes on **"Jarvis"**, listens with local Whisper, answers through **xAI Grok**, and speaks in a British voice (Piper "Alan"), with no Amazon cloud.

Everything here was done on real hardware in December 2026. Where a command was not recorded or could not be sourced, the guide marks it **(illustrative)** instead of guessing. A summary of those spots is at the end.

> [!WARNING]
> Unlocking an Echo uses bootloader exploits. It can brick the device, voids any warranty and wipes its data. Use a unit you can afford to lose, keep it on mains power, and never unplug it while it is writing. Not affiliated with Amazon, Home Assistant, xAI or any project credited below.

## This build at a glance

| Item | Value |
|---|---|
| Device | Echo Show 8, 2nd gen (2021), `athena` |
| Device serial | `[REDACTED-SERIAL]` |
| Firmware | [TECHO5](https://github.com/HuskerMinion/techo5) v1.6.74 with a custom Goodix touch boot image |
| Boot image | `techo5-goodix-boot-v2.img`, sha256 `fdeaa699c53d2a9a5e62fafba69ab8331d25ad015a656dcb9e23017d3764f683` |
| Boot partition | `/dev/mmcblk0p20` |
| Echo Show (Wi-Fi) | `[REDACTED-IP]`, ESPHome API port `6053` |
| Home Assistant VM | `[REDACTED-IP]`, web UI on port `80` |
| Home Assistant | HAOS 18.4 (`haos_ova-18.4.vdi`), Home Assistant 2026.12.2 |
| Voice | Whisper (faster-whisper `base-int8`, `en`) and Piper `en_GB-alan-medium` |
| AI brain | [braytonstafford/grok_conversation](https://github.com/braytonstafford/grok_conversation) v1.11.2 |

Secrets are shown as `********` and are never published: passwords, Home Assistant tokens, xAI API keys, ESPHome encryption keys and private keys.

## Contents

1. [Initial unlock with saiyaku-athena](#1-initial-unlock-with-saiyaku-athena)
2. [Flash the custom Goodix boot image](#2-flash-the-custom-goodix-boot-image)
3. [Goodix touchscreen fix: corrected state.json](#3-goodix-touchscreen-fix-corrected-statejson)
4. [Home Assistant OS in a VirtualBox VM](#4-home-assistant-os-in-a-virtualbox-vm)
5. [ESPHome: encrypted link from the Echo to Home Assistant](#5-esphome-encrypted-link-from-the-echo-to-home-assistant)
6. [Jarvis voice pipeline: Whisper, Piper and Grok](#6-jarvis-voice-pipeline-whisper-piper-and-grok)
7. [ADB recovery workflow](#7-adb-recovery-workflow)
8. [Troubleshooting](#troubleshooting)
9. [Costs](#costs)
10. [Credits](#credits)
11. [What is illustrative](#what-is-illustrative)

## How the pieces connect

```mermaid
flowchart LR
    U["Mac + USB data cable<br/>adb, TWRP (recovery only)"] -.->|"flash boot, push state.json"| E
    E["Echo Show 8<br/>[REDACTED-IP]<br/>TECHO5 + ESPHome :6053"] <-->|"encrypted ESPHome API<br/>2.4 GHz Wi-Fi"| H
    H["Home Assistant OS 18.4<br/>VirtualBox VM on iMac<br/>[REDACTED-IP] :80"] --> W["Whisper<br/>speech to text"]
    W --> G["xAI Grok<br/>conversation agent<br/>(cloud)"]
    G --> P["Piper en_GB-alan-medium<br/>length_scale 0.75"]
    P -->|"audio back"| E
```

Only the Grok step leaves the house. The wake word, Whisper and Piper stay local.

---

## 1. Initial unlock with saiyaku-athena

**Goal:** unlock the bootloader, get root and TWRP on the Echo so a custom firmware can be installed. This is the riskiest step. The unlock is the work of its authors, so this guide points to their instructions instead of copying them.

1. **Check the model.** The 2nd gen Show 8 is codename `athena` (model A8H3N2). The 1st gen looks almost identical but is a different device.
2. **Get the tool.** The unlock is distributed in the [XDA thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-8-2nd-gen-2021-athena.4804958/). (A link to its GitHub page returned 404 when we checked, so use the XDA thread.) Download and unpack it. Our copy unpacked to a folder named `saiyaku-athena-v1/saiyaku-athena/`.
3. **Run it.** In that folder the entry script is `meta-step.sh`. It changes into its own `modules` folder and runs `python3 main.py` with whatever arguments you give it. Follow the thread for the exact order of steps, arguments and key presses:

```bash
cd saiyaku-athena-v1/saiyaku-athena
./meta-step.sh
```

   The same folder also holds `clear-rpmb-step.sh` and `unbrick-step.sh`; their use is described in the thread.
4. The unlock can take several tries; that is normal. **Stop when TWRP shows on the Echo's screen.**
5. **Never write** the `tee1`, `lk` or preloader partitions. That is where the unlock lives, and writing them bricks the unit.
6. **Install TECHO5 from TWRP.** Boot to TWRP (hold **Volume Up** while it powers on). Confirm `adb devices` lists the unit as `recovery`, then run TECHO5's installer from a clone of its repo. It backs up your partitions first (keep that backup), verifies each image by sha256, writes `system` then `boot`, and saves your Home Assistant key under `backups/<serial>/`:

```bash
git clone https://github.com/HuskerMinion/techo5
cd techo5
python3 tools/install-athena.py --dry-run         # checks everything, writes nothing
python3 tools/install-athena.py --name [REDACTED-DEVICE]    # the real install
```

   Details: [install-athena.md](https://github.com/HuskerMinion/techo5/blob/main/docs/install-athena.md) and [Getting started](https://github.com/HuskerMinion/techo5/blob/main/docs/getting-started.md).

**Result:** TECHO5 v1.6.74 booted to its first-run welcome screen on serial `[REDACTED-SERIAL]`. The touchscreen was dead on our unit, which is sections 2 and 3.

---

## 2. Flash the custom Goodix boot image

**Why:** our unit has a **Goodix GT911** touch controller (I²C address `0x5d`), not the FocalTech part TECHO5's daemon expects. The stock kernel built the Goodix driver as a module and left its device-tree node disabled, so no touch input device existed. TECHO5 v1.6.74 only opens an input device named `generic ft5x06*` or `EP0430M09`.

**The custom boot image** is `techo5-goodix-boot-v2.img` (12,720,128 bytes). It was built in two revisions:

- **v1:** build the Goodix driver into the kernel (`CONFIG_TOUCHSCREEN_GOODIX=y`), enable the `touchscreen@5d` node (`goodix,gt911`, IRQ on GPIO10, reset on GPIO158), disable the unused FocalTech node, and name the input device `EP0430M09` through a small kernel patch.
- **v2:** add the device-tree property `touchscreen-inverted-x;`. The chip's raw X axis maps to the screen's Y axis and read backwards, so taps landed upside down.

The kernel changes are in [`patches/goodix-gt911-athena-v2.patch`](patches/goodix-gt911-athena-v2.patch). Build with TECHO5's own [kernel build script](https://github.com/HuskerMinion/techo5/blob/main/tools/linux/athena/kernel/build.sh) (Linux or WSL, with an aarch64 cross compiler).

**Verify the image before flashing.** The expected hash is:

```
fdeaa699c53d2a9a5e62fafba69ab8331d25ad015a656dcb9e23017d3764f683
```

```bash
shasum -a 256 techo5-goodix-boot-v2.img     # macOS
sha256sum techo5-goodix-boot-v2.img         # Linux
```

In our build the hash was re-checked on the Mac that holds the image, immediately before this guide was written, and it **matched** exactly.

**Flash it from TWRP.** Write **only** the `boot` partition, which is `/dev/mmcblk0p20` on this model. Keep the backup of the original boot image first (the installer made one: `techo5-v1.6.74-boot.img.bak`). The installer's own pattern is: copy to TWRP's RAM disk, check sha256, write, read back and compare. The commands below follow that pattern but are **(illustrative)**; the exact flash commands we typed were not recorded:

```bash
# Echo in TWRP, USB data cable to the Mac
adb devices                                        # should list the unit as "recovery"
adb push techo5-goodix-boot-v2.img /tmp/boot.img
adb shell sha256sum /tmp/boot.img                  # must equal the hash above
adb shell dd if=/tmp/boot.img of=/dev/mmcblk0p20 bs=1M
adb shell sync
adb shell "dd if=/dev/mmcblk0p20 bs=1M count=12 | sha256sum"   # compare the start of the partition (illustrative sanity check)
```

> [!NOTE]
> The exact repacking commands used to produce `techo5-goodix-boot-v2.img` from the unit's own boot image were not recorded here. Read TECHO5's kernel README and the installer before writing any boot image it did not produce.

**Tell TECHO5 the new kernel is good.** TECHO5 can revert a kernel it has not marked healthy. We set the state file on `userdata` so it stays **(illustrative; the path is TECHO5's, our exact command was not recorded)**:

```bash
echo good > /data/techo5-linux/kernel/state
```

---

## 3. Goodix touchscreen fix: corrected state.json

With touch dead the first-run "tap anywhere to begin" screen cannot be dismissed. The fix is a corrected `state.json` with **first-run marked done**.

- **Target path on the Echo:** `/data/techo5/misc/techo5/state.json`
- **The key that matters:** `"done": true` under `first_run`.

```json
"first_run": {
  "seen": true,
  "done": true
}
```

**Procedure** (pull, validate, push; run in TWRP, see section 7). The commands are **(illustrative)**; the path and the JSON key are real, the exact adb invocations were not recorded. TWRP mounts `/data` at `/data`, so mount it first if needed:

```bash
adb shell mount /data                                              # if TWRP has not mounted it
adb pull /data/techo5/misc/techo5/state.json ./state.json          # 1. pull
# 2. edit state.json so first_run.done is true, then VALIDATE:
python3 -m json.tool state.json > /dev/null && echo "valid JSON"   # must print: valid JSON
python3 -c "import json;print(json.load(open('state.json'))['first_run']['done'])"   # must print: True
adb push state.json /data/techo5/misc/techo5/state.json            # 3. push only if both checks passed
adb reboot
```

**Always validate before pushing.** A broken `state.json` is worse than none. Keep a copy of the original (ours were saved as `state.json.before-alexa.bak` and `state.json.broken-2215.bak`).

**Alternative path we also used:** TECHO5 exposes a root shell on a USB serial console. A small helper that base64-sends a file over that console and then `mv`s it into place worked for pushing files when ADB was not available. That helper is local to our build and is not included.

**Verify the axis fix** (after section 2): tap the four corners of the screen and watch the raw events:

```bash
getevent -lt        # root shell on the device; compare ABS_MT_POSITION_X/Y to where you tapped
```

If one axis runs backwards, that is the inversion that `touchscreen-inverted-x` corrects. You can also confirm the property reached the running device tree: `ls /proc/device-tree/` and look for the i2c `touchscreen@5d` node **(illustrative)**.

**Result:** taps, swipes and Settings lined up. We then set the wake word to **Jarvis** on the device.

> [!NOTE]
> This touchscreen fix was a community-patch-level change, not an official TECHO5 release at the time of writing. Check the [TECHO5 releases](https://github.com/HuskerMinion/techo5/releases/latest) first; your unit may already work.

---

## 4. Home Assistant OS in a VirtualBox VM

Home Assistant OS runs in a **VirtualBox VM on a 27-inch Intel iMac** (macOS 13 Ventura). Background: [Home Assistant installation](https://www.home-assistant.io/installation/).

**Image:** HAOS **18.4**, file `haos_ova-18.4.vdi`, from the [operating-system releases](https://github.com/home-assistant/operating-system/releases). Unzip it. Plan on about 30 GB of free disk; the voice add-ons later took roughly 10 GB.

| VM setting | Value |
|---|---|
| Firmware | **EFI** enabled |
| Memory | 4096 MB |
| CPUs | 2 |
| Chipset | **ICH9** |
| Audio | off |
| Disk | `haos_ova-18.4.vdi` on a SATA controller |
| Network | **Bridged** to the iMac's wired adapter `en0`, **virtio** NIC |

The same settings as VirtualBox command-line calls. These are **(illustrative)**: reconstructed from the settings above; only the `startvm` line is verbatim from our session:

```bash
VBoxManage createvm --name HomeAssistant --ostype Linux_64 --register
VBoxManage modifyvm HomeAssistant --memory 4096 --cpus 2 --firmware efi --chipset ich9 \
  --audio-driver none --nic1 bridged --bridgeadapter1 en0 --nictype1 virtio
VBoxManage storagectl HomeAssistant --name SATA --add sata
VBoxManage storageattach HomeAssistant --storagectl SATA --port 0 --device 0 \
  --type hdd --medium haos_ova-18.4.vdi
VBoxManage startvm HomeAssistant --type headless
```

**First boot:** wait a few minutes, then open the VM's address. In our build **the web UI answers on port 80 at http://[REDACTED-IP]/** (also http://[REDACTED-HOST]/). Port 8123 failed or redirected, so try both if yours differs. Create your account and finish onboarding.

On macOS Ventura we did **not** need to approve Oracle's kernel extension. If VirtualBox will not start the VM, check System Settings, Privacy & Security.

> [!TIP]
> A VM started with `--type headless` stops when the Mac restarts or you log out. Auto-start was not set up in this build.

---

## 5. ESPHome: encrypted link from the Echo to Home Assistant

TECHO5 speaks Home Assistant's native **ESPHome API on port 6053**. Home Assistant connects *to the Echo*, so the Echo needs no Home Assistant address. The connection is **encrypted** with a per-device key.

1. **Same network first.** The Echo must be on the **2.4 GHz Wi-Fi on the same subnet as Home Assistant** (ours: the `192.168.1.x` network). The Echo is at **[REDACTED-IP]**. Check reachability from another computer:

```bash
nc -vz [REDACTED-IP] 6053
```

2. In Home Assistant: **Settings, Devices & services, Add Integration**, then **type "ESPHome" in the search box** (it does not appear until you type).
3. Host `[REDACTED-IP]`, port `6053`.
4. Paste the **encryption key**: `********`. The TECHO5 installer saved it on the computer you flashed from, in `backups/[REDACTED-SERIAL]/home-assistant.key`. Treat it like a password and never publish it.
5. Home Assistant creates entities named after the device: **[REDACTED-DEVICE]**, **[REDACTED-DEVICE]** and **[REDACTED-DEVICE]** (`[REDACTED-DEVICE]`, `[REDACTED-DEVICE]`, `[REDACTED-DEVICE]`). Set the **Area** (we used [REDACTED-DEVICE]) and finish.

Docs: [ESPHome integration](https://www.home-assistant.io/integrations/esphome/). From then on Home Assistant controls the Echo's speaker, screen backlight and voice assistant over Wi-Fi, with no USB cable.

---

## 6. Jarvis voice pipeline: Whisper, Piper and Grok

**Speech to text: Whisper.** Install the official Whisper add-on (Settings, Add-ons, Add-on store) and start it. We used the faster-whisper model **`base-int8`**, language **`en`**. Home Assistant discovers it through the Wyoming integration; accept it.

**Text to speech: Piper.** Install the official Piper add-on and start it. Voice: **`en_GB-alan-medium`**, the closest to a calm British "JARVIS" we found. Hear the options in the [Piper voice samples](https://rhasspy.github.io/piper-samples/).

**Speed it up.** Out of the box the British voice talked slowly. Piper's `length_scale` controls speaking length: values below 1 are faster. We set **`length_scale` to `0.75`**, about a third faster (1 / 0.75 = 1.33). Set it in the Piper add-on's configuration (a Home Assistant add-on option) and restart the add-on. Raise the number toward 1 if it is too fast.

**Create the pipeline.** Settings, Voice assistants, Add assistant:

- Name **Jarvis**; make it the **preferred** assistant
- Speech-to-text **faster-whisper** (`stt.faster_whisper`)
- Text-to-speech **piper** (`tts.piper`), voice **en_GB-alan-medium**
- **Prefer handling commands locally** on, so devices Home Assistant knows about are handled without the cloud

Assign it to the Echo by setting `[REDACTED-DEVICE]` to **Jarvis**. Test with a spoken line to the Echo's speaker and then say "Jarvis, what time is it?"

### Switch the conversation agent to xAI Grok

1. **HACS does not work here.** On Home Assistant 2026.11 and newer, [HACS](https://hacs.xyz/) refuses to run. Use Home Assistant's built-in **Marketplace** instead, and accept its warning that community code is not reviewed by Home Assistant.
2. In the Marketplace search **"grok"** and install **xAI Grok Conversation** ([braytonstafford/grok_conversation](https://github.com/braytonstafford/grok_conversation), v1.11.2). Restart if asked.
3. **Make an xAI API key** at the [xAI Console](https://console.x.ai/team/default/api-keys). The API **needs pay-as-you-go billing**: it is billed separately from any SuperGrok/X subscription, a subscriber login cannot be used for the API, and credit must be added first. The key looks like `xai-********`. Paste it only into Home Assistant's setup box, never into chat, issues or screenshots.
4. Settings, Devices & services, Add Integration, **xAI Grok**, paste the key. This creates the agent `conversation.xai_grok` and entities such as `sensor.xai_grok_api_requests`.
5. Settings, Voice assistants, **Jarvis**: set Conversation agent to **Grok**. Keep Whisper and Piper. Grok's own speech entities exist but we kept Piper's British voice.
6. **Live search.** Without it Grok only knows its training data (ours said it lacked live data about a Starship launch). In the Grok integration's options set **Live Search** to **full** (web and X). Our test then answered with that week's news.
7. **Persona and citations (optional).** By default he introduces himself as "Grok". Add a Jarvis-style persona in the integration's prompt option if you want one. Grok adds source links that Piper may read aloud; the integration has an option to turn citations off.

**Costs seen:** about **$0.002** for a plain answer and about **$0.05** for an answer with live search.

---

## 7. ADB recovery workflow

**ADB only works in TWRP.** In a normal TECHO5 boot ADB is **not exposed over USB** (and ADB over Wi-Fi and SSH were off), so `adb devices` shows nothing. Day-to-day control is over Wi-Fi through Home Assistant; USB and ADB are for flashing and recovery.

1. **Use a USB data cable.** Many micro USB cables are charge-only. If the Echo never appears in TWRP, suspect the cable. On macOS you can check what enumerates with `system_profiler SPUSBDataType`.
2. **Boot to TWRP (a physical step):** with the Echo plugged into the Mac, unplug power, then hold **Volume Up** while powering it on. TWRP shows on the screen.
3. **Confirm ADB:**

```bash
adb devices          # expect: <serial>   recovery   ([REDACTED-SERIAL] on this unit)
```

4. **The state.json cycle** (pull, validate, push; commands in section 3):

```bash
adb pull /data/techo5/misc/techo5/state.json .
python3 -m json.tool state.json > /dev/null && echo "valid JSON"
adb push state.json /data/techo5/misc/techo5/state.json
```

5. **Reboot cycle:** reboot with `adb reboot`, let it boot normally, and note what the screen shows after each boot (welcome screen, clock, or blank). If it is still stuck, power-cycle, go back to TWRP and repeat.
6. **getevent diagnostics.** Touch problems are diagnosed from the raw input events. On the device's root shell (TECHO5 serial console, or an ADB shell where available) run `getevent -lt`, tap the corners, and check the `ABS_MT_POSITION_X/Y` values. See section 3.
7. **Escape hatch:** the installer's backup (all partitions except `cache` and `userdata`, including `techo5-v1.6.74-boot.img.bak`) is your way back. To restore the original boot image, repeat the section 2 flash with that file **(illustrative)**.

The TWRP volume-button boot and the "ADB only in TWRP" behaviour are as observed in our build; the exact adb command lines above are **(illustrative)**.

---

## Troubleshooting

| Problem | What was happening | Fix |
|---|---|---|
| Home Assistant cannot reach the Echo; port 6053 fails | Echo joined a different Wi-Fi (`192.168.2.x`) than Home Assistant (`192.168.1.x`) | Join the Echo to the 2.4 GHz Wi-Fi on **the same subnet** as Home Assistant |
| `adb devices` shows nothing while the Echo is on | ADB is only exposed in TWRP | Boot to TWRP (Volume Up at power-on) |
| `adb devices` empty even in TWRP | Charge-only cable, or TWRP not up | Try a known data cable; check the screen shows TWRP |
| Stuck on "tap anywhere to begin" | Touch dead | Flash the Goodix boot image (section 2), or push a validated `state.json` (section 3) |
| Taps land upside down | Goodix axis inverted | `touchscreen-inverted-x` (boot image v2) |
| ESPHome missing from Add Integration | The list is empty until you search | Type "ESPHome" in the search box |
| Home Assistant will not open on 8123 | Ours answered on port 80 | Use `http://[REDACTED-IP]/` (your VM's address) |
| HACS will not install | HA 2026.11+ refuses HACS | Use the built-in Marketplace |
| Grok says it lacks live data | Live Search off | Set Live Search to **full** |
| Grok claims to switch on a light that does not exist | The model said it, but no such device exists | Add real devices to Home Assistant; Jarvis can only control what it knows |
| Voice talks too slowly | Piper default speed | Lower `length_scale` (we use 0.75) |
| Host Mac low on disk | Add-ons added about 10 GB | Keep 10+ GB free and watch the VM disk's growth |

## Costs

| Item | Cost |
|---|---|
| Echo Show 8 (2nd gen) | whatever you pay for the unit |
| TECHO5, Home Assistant, ESPHome, Whisper, Piper, VirtualBox | free |
| Grok, plain answer | about **$0.002** |
| Grok, live-search answer | about **$0.05** |
| xAI API credit | pay-as-you-go; credit must be loaded first |

Skip the Grok step and the build costs nothing beyond the hardware.

## Credits

- **[TECHO5](https://github.com/HuskerMinion/techo5)** by HuskerMinion: the firmware, installer and docs this build stands on; [ATHENA page](https://github.com/HuskerMinion/techo5-athena). TECHO5 builds on [EchoLocal](https://github.com/ygelfand/echolocal).
- **saiyaku-athena** unlock by [R0rt1z2](https://github.com/R0rt1z2) with bengris32 and FieryFlames: [XDA thread](https://xdaforums.com/t/unlock-root-twrp-unbrick-amazon-echo-show-8-2nd-gen-2021-athena.4804958/). [TWRP](https://twrp.me/) is the recovery it installs.
- [Home Assistant](https://www.home-assistant.io/), [HAOS releases](https://github.com/home-assistant/operating-system/releases), [ESPHome integration](https://www.home-assistant.io/integrations/esphome/), [Voice control](https://www.home-assistant.io/voice_control/).
- [Whisper add-on](https://github.com/home-assistant/addons/blob/master/whisper/DOCS.md) ([faster-whisper](https://github.com/SYSTRAN/faster-whisper)), [Piper add-on](https://github.com/home-assistant/addons/blob/master/piper/DOCS.md) ([Piper](https://github.com/rhasspy/piper)).
- [VirtualBox](https://www.virtualbox.org/wiki/Downloads), [Android platform tools](https://developer.android.com/tools/releases/platform-tools).
- Grok in Home Assistant: [braytonstafford/grok_conversation](https://github.com/braytonstafford/grok_conversation), [xAI Console](https://console.x.ai), [xAI docs](https://docs.x.ai/).

This build was done entirely by voice by a user with limited hand function; an AI assistant ran the command-line work while the user did the few physical steps (power cycles and the volume-button boot into recovery).

## What is illustrative

Not sourced from a recorded command, so treat as examples to check against the linked docs:

- Section 1: the exact unlock steps (see the XDA thread; only `./meta-step.sh` is real).
- Section 2: the `adb push` / `dd` flash commands, the read-back check, the `kernel/state` command, and how the boot image was repacked.
- Section 3: the adb pull / validate / push command lines and the device-tree check.
- Section 4: the `VBoxManage` create, modify, storage commands (only `startvm` is verbatim).
- Section 6: where exactly the Piper `length_scale` option lives in the add-on UI.
- Section 7: the adb command lines and the restore step.

*Secrets are replaced with `********`. Never publish yours.*

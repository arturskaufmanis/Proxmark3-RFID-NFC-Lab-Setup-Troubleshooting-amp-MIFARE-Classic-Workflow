# Proxmark3 RFID/NFC Lab — Setup, Troubleshooting & MIFARE Classic Workflow

*Portfolio log — Dec 7, 2026*

A hands-on lab log documenting bring-up of a Proxmark3 (PM3 GENERIC) RFID research tool across two platforms (Kali Linux laptop and Android/Termux), and a full end-to-end MIFARE Classic 1K attack-and-clone workflow using a Chameleon Ultra (clone) as a safe, repeatable test target.

## Hardware

| Component | Detail |
| --- | --- |
| Proxmark3 | PM3 GENERIC target, MCU AT91SAM7S512 (512 KB flash), no external SPI flash (Easy-class board, not RDV4) |
| Firmware | Iceman/RRG fork, v4.23346-239-g1b71dfbbd, built from source |
| Primary host | Kali Linux laptop (USB, /dev/ttyACM0) |
| Secondary host | Android phone via Termux, connected over OTG using a TCP UART bridge app |
| Test emulator | Chinese clone "Chameleon Ultra" (Bluetooth app, firmware v2.3.0-14-g4c5bc2c) |
| Test card | Blank white Fudan-based magic card — Gen1a and Gen4 GDM/USCUID capable |

## 1. Initial bring-up on Kali

**Goal:** get the proxmark3 client talking to the hardware.

```
sudo proxmark3
```

Launched in `[offline]` mode — client had no port specified.

### Problem: client offline

Checked the device node:

```
ls /dev/ttyACM*
dmesg | tail
```

→ `/dev/ttyACM0` present, device recognized at kernel level.

First connect attempt had a typo (`ttyACMO` — letter O instead of zero). Corrected:

```
sudo proxmark3 /dev/ttyACM0
```

### Problem: firmware/client version mismatch

```
[!!] Capabilities structure version sent by Proxmark3 is not the same as the one used by the client!
[!!] Please flash the Proxmark3 with the same version as the client.
[!!] ERROR: cannot communicate with the Proxmark3
```

Root cause: the client was built from a newer/different git commit than the firmware already flashed on the board.

**Fix — flash firmware matching the client:**

```
sudo find / -name fullimage.elf 2>/dev/null
# → /home/kali/proxmark3/armsrc/obj/fullimage.elf

cd ~/proxmark3
sudo ./pm3-flash-fullimage
```

(The earlier attempt, `sudo pm3-flash-fullimage` run from the home directory, failed with "can't find fullimage.elf" because it wasn't run from inside the source tree.)

**Result:** client, bootrom, and OS all reporting `v4.23346-239-g1b71dfbbd / f9d0f1f89` — mismatch resolved.

```
pm3 --> hw version
[Client]   Iceman/master/v4.23346-239-g1b71dfbbd-suspect ...
[Bootrom]  Iceman/master/v4.23346-239-g1b71dfbbd-suspect ...
[OS]       Iceman/master/v4.23346-239-g1b71dfbbd-suspect ...
```

### Confirming board identity (not an RDV4)

```
hw status
mem info     # → "This command is not available in this mode"
```

`mem info` being unavailable confirms no external SPI flash chip — this is a GENERIC/Easy-class board, not an RDV4 (RDV4 has flash, a smartcard slot, Bluetooth module). Full 512 KB internal flash is fitted, so no reduced `PLATFORM_SIZE=256` build is needed.

## 2. Antenna health check

```
hw tune
```

| Band | Result |
| --- | --- |
| LF 125.00 kHz | 22.98 V |
| LF 134.83 kHz | 15.67 V |
| HF 13.56 MHz | OK |

Both antennas healthy — clean resonance peak on the LF graph, no hardware fault.

## 3. Second platform: Termux on Android (OTG)

**Goal:** run the identical Proxmark3 client on a phone, connected over OTG via a TCP UART bridge app, so fieldwork doesn't require a laptop.

### Problem: same firmware/client mismatch, different direction

The Termux-installed client package was an older/different build than the firmware now flashed on the board (from step 1).

**Fix — build the exact same commit in Termux, rather than reflashing the board:**

```
pkg install git clang make pkg-config readline libbz2 liblz4 python
git clone https://github.com/RfidResearchGroup/proxmark3
cd proxmark3
git checkout 1b71dfbbd
make client SKIPQT=1 SKIPBT=1
```

Verified:

```
./client/proxmark3 --version
# Client: Iceman/HEAD/v4.23346-239-g1b71dfbbd-suspect ... f9d0f1f89
```

Commit hash matched the board exactly.

### Connecting over OTG

1. Plug Proxmark3 into the phone via OTG.
2. Start the bridge in the TCP UART app, note the local port.
3. Connect the client:

```
./client/proxmark3 tcp:127.0.0.1:PORT
```

Result: `hw version` / `hw status` matched the Kali laptop output exactly — same firmware, same capabilities, \~765 KB/s transfer vs \~900 KB/s on the laptop (negligible difference).

**Takeaway:** client and firmware must always be built from the same commit across every host that talks to one physical Proxmark3. After any `git pull`, rebuild and reflash from one "master" host (Kali), then rebuild the client identically on any secondary host (Termux).

## 4. LF test — EM410x via Chameleon Ultra

Chameleon Ultra slot configured to emulate an EM410x tag (`DEADBEEF88`).

```
lf search
```

```
[+] EM 410x ID DEADBEEF88
[+] EM410x ( RF/64 )
[+] Chipset ... T55xx
```

The tool also prints a long "possible de-scramble patterns" table (HID IdentKey, Paxton, Electra formats, etc.) — this is just the same raw ID reformatted for various access-control encodings; it does not mean the tag belongs to any of those systems.

### Problem: intermittent blank reads

`lf em 410x reader` occasionally returned nothing. Cause: Chameleon not centered/stationary on the coil, or wrong slot active. Fixed by re-centering and confirming the active slot/LED.

## 5. HF test — MIFARE Classic 1K via Chameleon Ultra

```
hf search
```

```
UID: 09 D1 C4 03   (ONUID, re-used)
ATQA: 00 04   SAK: 08 [2]
Possible types: MIFARE Classic 1K
Prng detection: weak        <- classic crypto1 weakness, expected
```

### Full key recovery

```
hf mf autopwn
```

All 16 sectors cracked via dictionary attack (`D`) using default key `FFFFFFFFFFFF`. Keys auto-saved to `hf-mf-09D1C403-key.bin`.

### Problem: dump step failed mid-way (emulator timing)

```
Sector 13 - Auth error
BCC0 incorrect, got 0x00, expected 0x0e
Card not found
Dump file is PARTIAL complete
```

**Root cause:** not a crypto/key failure — the autopwn dump phase performs rapid repeated re-authentication across all 64 blocks. A software-emulated tag (Chameleon) has to answer each challenge in real time over its own firmware/RF loop; any slight movement or RF timing hiccup under sustained load breaks the sequence partway through. A physical silicon chip doesn't have this failure mode.

**Fix:** skip re-running the slow attack; dump directly using the already-recovered key file, keeping the Chameleon dead still:

```
hf mf dump -k hf-mf-09D1C403-key.bin
```

Result: succeeded in 8 seconds, full 1024-byte dump + JSON saved (`hf-mf-09D1C403-dump.bin` / `.json`), with a few transient auth retries auto-recovered along the way.

Dump analysis:

- Block 0: `DEADBEEF220804...` — matches Chameleon's configured UID/manufacturer bytes
- Data blocks: all-zero (blank emulated tag)
- Sector trailers: `FF FF FF FF FF FF | 07 80 69 | FF FF FF FF FF FF` — standard factory-default MIFARE Classic access bits

## 6. Selecting a real blank card

Criteria for choosing a target card format:

- **Chip family matters more than form factor.** LF (T55xx) and HF (MIFARE Classic magic) are different silicon families — one blank doesn't cover both.
- Prefer **Gen2/CUID/"direct write"** cards for HF — no backdoor unlock sequence needed to rewrite block 0.
- **Gen1a** also works but needs explicit backdoor commands (`hf mf csetuid`, etc.) on tools that don't auto-detect it.
- 1K capacity matches the most common access-control deployments and this lab's target spec.

### Identifying an unmarked blank card

```
hf search
hf mf info
```

Found:

```
UID: F5 CF 01 AE
Fingerprint: Fudan based card
Magic capabilities: Gen 1a
Magic capabilities: Gen 4 GDM / USCUID (Gen4 Magic Wakeup)
Magic capabilities: Gen 4 GDM / USCUID (Gen1 Magic Wakeup)
Backdoor key: same as key A/B
```

A multi-generation magic card supporting both legacy Gen1a backdoor commands and the newer Gen4/GDM direct-write protocol — the most flexible and tool-compatible spec to standardize on for future purchases.

## 7. Cloning the dump onto the blank card

```
hf mf cload -f hf-mf-09D1C403-dump.bin
```

```
[=] Copying to magic gen1a MIFARE Classic 1K
[+] Card loaded 64 blocks from file
[=] Done!
```

Auto-detected as Gen1a and wrote all 64 blocks — including block 0 (UID) — in a single command, no manual `csetuid` step required.

Verified with `hf search` / `hf mf info`: UID `09 D1 C4 03` and all data/trailer blocks matched the original dump.

## Summary of the full workflow proven

```
Chameleon Ultra (emulated tag)
        |  hf search / lf search
        v
Proxmark3 — identify tag type, UID, ATQA/SAK
        |  hf mf autopwn
        v
Recover all sector keys (dictionary attack, weak PRNG)
        |  hf mf dump -k <keyfile>
        v
Full 1K memory dump (.bin + .json)
        |  hf mf cload -f <dump.bin>
        v
Blank Gen1a/Gen4 magic card — cloned, UID + data restored
        |  hf search / hf mf info
        v
Verified identical to source
```

## Key problems solved (quick reference)

| Problem | Root cause | Fix |
| --- | --- | --- |
| Client stuck `[offline]` | No port specified at launch | `hw connect` or relaunch with `/dev/ttyACM0` |
| `invalid serial port /dev/ttyACMO` | Typo — letter O vs digit 0 | Correct device path |
| Capabilities/firmware mismatch | Client built from different commit than flashed firmware | `./pm3-flash-fullimage` from the matching source tree |
| `pm3-flash-fullimage` can't find image | Run from wrong directory | `cd` into the proxmark3 repo root first |
| `mem info` not available | No external SPI flash — board is GENERIC/Easy, not RDV4 | Expected behavior, not a fault |
| Termux client mismatch | Different/older build than board firmware | Built identical commit from source in Termux instead of reflashing |
| Blank LF reads | Chameleon emulator not centered / wrong slot active | Reposition, confirm active slot/LED |
| `autopwn` dump "PARTIAL" / auth errors | Emulated tag timing dropout under rapid re-auth load | Dump separately with saved keys (`hf mf dump -k`), keep device still |

---

*Lab notes — tooling: Proxmark3 Iceman/RRG fork, Chameleon Ultra (clone), Kali Linux, Termux on Android.*

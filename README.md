![OpenWrt logo](include/logo.png)

# OpenWrt for the Jio Skyworth JCOW407 (JCOW407-IN)

This branch adds and builds OpenWrt for the **JioFiber Skyworth JCOW407 / JCOW407-IN**
optical network router (EcoNet **EN7528**). It targets the **Airoha EN7528 subtarget** and
builds the out-of-tree Airoha/EcoNet xPON stack, so the GPON WAN is available in addition
to LAN switching, both Wi-Fi radios and WireGuard.

The xPON/OMCI drivers are not in the upstream OpenWrt kernel yet. The `airoha` branch
therefore builds against Matheus Sampaio Queiroga's
[`airoha_all`](https://sirherobrine23.com.br/airoha/kernel.git) kernel tree. The previous
`econet` target/defconfig is kept as `jcow407-econet.defconfig` for reference and for
running without GPON.

The device has two flash banks. OpenWrt is written to **bank 0 (`tclinux`)** and the stock
Jio firmware stays untouched in **bank 1 (`tclinux_slave`)**. That second bank is your
recovery path, so do not erase it.

---

## Contents

- [Read this first (disclaimers)](#read-this-first-disclaimers)
- [Current progress](#current-progress)
- [Hardware](#hardware)
- [Prerequisites: get root before you flash](#prerequisites-get-root-before-you-flash)
- [Building the firmware](#building-the-firmware)
- [Flashing](#flashing)
- [Recovery and boot-bank switching](#recovery-and-boot-bank-switching)
- [First boot and verification](#first-boot-and-verification)
- [Credits](#credits)
- [License](#license)

---

## Read this first (disclaimers)


> [!CAUTION]
> **Flashing custom firmware can permanently brick your router and will void its warranty.**
> You proceed entirely at your own risk.

- This project is **not affiliated with, endorsed by, or supported by** Jio, Reliance,
  Skyworth, EcoNet/Airoha, or the OpenWrt Project.
- Only flash hardware **you own**. Getting root and flashing may violate your ISP's terms
  of service or your local law. You are responsible for how you use this.
- **Back up every MTD partition before writing anything.** Without a dump you have no
  recovery if you have also damaged bank 1.
- **Never** write to `bootloader`, `romfile`, or `tclinux_slave`. Write **only** `tclinux`
  (bank 0). Keeping bank 1 stock is what makes the device recoverable.
- Opening the case and using UART means **3.3 V logic only**. Do **not** connect VCC.
- No warranty of any kind is provided. See [License](#license).

---

## Current progress

Status of the build on this branch:

| Feature | Status |
|---|---|
| LuCI web interface | **Working**, reachable at `http://192.168.1.1` |
| Memory | **Working**, full RAM usable (no highmem truncation) |
| LAN | **Working**, `lan1`–`lan4` at 1 GbE through the DSA switch |
| Wi-Fi | **Working**, 2.4 GHz (MT7603E) and 5 GHz (MT7615E/MT7663) |
| GPON / OMCI | **Working** (bring-up; not yet tested on a live Jio connection) |
| EPON | **Untested** |
| Optical module | Airoha EN7571 BOSA (`airoha-en7571-firmware`) |

**GPON is working on this branch, but it has not been tested with a Jio connection.**
The downstream `net/xpon` + `net/omci` stack and the Airoha EN7571 optical frontend are
up and `pon0` registers; live JioFiber OLT provisioning (GPON serial, password, OMCI
profile) has not been verified. EPON support is present in the same stack but is
**untested**. The stock Jio firmware in bank 1 remains the recovery path. If you only want
a router/AP without GPON, build `jcow407-econet.defconfig` instead.

---

## Hardware

| Component | Specification |
|---|---|
| Model | Skyworth JioFiber JCOW407 / JCOW407-IN |
| SoC | EcoNet EN7528, MIPS 1004Kc, little-endian @ ~900 MHz |
| RAM | 512 MB DDR3 (~448 MB usable) |
| Flash | 256 MB SPI NAND (Micron MT29F2G01), dual bank |
| LAN | 4× GbE via internal switch, DSA ports `lan1`–`lan4` |
| Wi-Fi 2.4 GHz | MediaTek MT7603E (802.11b/g/n, 2×2) |
| Wi-Fi 5 GHz | MediaTek MT7615E / MT7663 (802.11a/n/ac) |
| USB | USB 2.0 / 3.0 host |
| PON | EcoNet xPON MAC + Airoha EN7571 BOSA (`pon0`) |
| LEDs / buttons | RGB status LED (red GPIO 2, green GPIO 3, blue GPIO 4), reset GPIO 0, WPS GPIO 1 |

### Flash layout (do not get this wrong)

| Partition | Offset | Size | Role |
|---|---|---|---|
| `bootloader` | `0x0` | 256 KiB | TcBoot. **Never touch.** |
| `romfile` | `0x40000` | 256 KiB | vendor config. **Never touch.** |
| `tclinux` | `0x80000` | 40 MiB | **bank 0 - write OpenWrt here** |
| `tclinux_kernel` | `0x80000` | 4 MiB | kernel slot inside bank 0 |
| `tclinux_rootfs` | `0x480000` | 36 MiB | rootfs slot inside bank 0 |
| `tclinux_slave` | `0x2880000` | 40 MiB | **bank 1 - stock Jio; keep it** |
| `reservearea` | `0xddc0000` | 2.25 MiB | EEPROM + **boot flag** (byte at `0xdfc0000`) |

Always refer to partitions by **name** (`tclinux`, `tclinux_slave`), never by MTD number
the numbers differ between kernels and vendor releases.

### Boot flag

The bootloader picks the bank from one byte in `reservearea` (`0x30` = bank 0 / OpenWrt,
`0x31` = bank 1 / factory). Switched from Linux or from the bootloader; see
[Recovery](#recovery-and-boot-bank-switching).

---

## Prerequisites: get root before you flash

You must have a **root shell on the stock firmware** to flash from Linux over telnet/SSH
(the recommended method). The stock web UI does not expose one.

### 1. Get root with JFxploit

Use [**JFxploit**](https://github.com/JFC-Group/JFxploit) (JFC-Group), a Python toolkit that
exploits stock Jio web-UI command injection to start `telnetd` and set a root password.

```sh
git clone https://github.com/JFC-Group/JFxploit.git
cd JFxploit
uv sync                       # or: pip install -e .
uv run jfxploit exploits      # list available vectors
uv run jfxploit run 192.168.29.1
```

The stock LAN address is `192.168.29.1`. The stock web UI defaults are:

| Username | Password |
|---|---|
| `admin` | `Jiocentrum` |

Pass these to JFxploit if its defaults don't match (`-u admin -P 'Jiocentrum'`). On newer
units the web password may be the Wi-Fi password instead, and some builds also accept the
generic ONT account `telecomadmin` / `nE7jA%5m`.

When it finishes, confirm you have a shell:

```sh
telnet 192.168.29.1
# login: root   (password: the one JFxploit set, or empty on older firmware)
```

### 2. Check the boot flag, then re-root if needed

The stock firmware is dual-bank and JFxploit's persistence lives on the bank you are
currently running. **Check the flag first:**

```sh
/usr/bin/sys bootflag read
```

If it reports `current boot_flag = 0`, the next boot may land on the other bank. Switch it
to `1` and boot back into the rooted stock image before flashing:

```sh
/usr/bin/sys bootflag swap      # 0 -> 1
reboot
```

After the reboot, **run JFxploit again** to get your root shell back, then confirm the flag
reads `1` before continuing. Do not flash until you have root **and** a stable bank.

> The exact `sys bootflag` syntax is vendor-specific. If `/usr/bin/sys` is missing, note the
> current bank and use the [UART recovery](#recovery-and-boot-bank-switching) path instead.

### 3. Back up the flash [ Optional, if you like it risky :) ]

From the root shell, dump each partition, checksum it, copy it off the device, then delete
the local copy. Do this **one partition at a time**  `/tmp` is a small tmpfs and the full
flash is 256 MB, so dumping everything at once will fill it.

```sh
cat /proc/mtd
for n in $(awk -F: '/^mtd[0-9]+:/{print $1}' /proc/mtd); do
    dd if="/dev/$n" of="/tmp/$n.bin" 2>/dev/null
    sha256sum "/tmp/$n.bin"
    # now copy /tmp/$n.bin to your PC before continuing, then:
    rm -f "/tmp/$n.bin"
done
```

The stock shell often has no `scp`; pull the files with `nc`/TFTP from your PC, or push them
from the router with `wget`/`nc`. Keep the dumps and their checksums somewhere safe.

---

## Building the firmware

You can build in a **container** (recommended) or natively on Debian/Ubuntu. Either way the
build needs a **case-sensitive filesystem**, GNU `make` ≥ 4.1, GCC ≥ 10, and roughly
**20 GB of free disk** and **4 GB+ RAM**.

### Recommended: build in a container

Use a **Debian** container so the build never fights your host's packages. Save this as
`Dockerfile` in the repository root:

```dockerfile
FROM debian:bookworm
ENV DEBIAN_FRONTEND=noninteractive \
    FORCE_UNSAFE_CONFIGURE=1
RUN apt-get update && apt-get install -y --no-install-recommends \
      bc bsdextrautils build-essential ca-certificates clang file flex bison \
      g++ gawk gettext git libelf-dev libncurses-dev libssl-dev \
      python3 python3-dev python3-setuptools rsync swig unzip wget zlib1g-dev && \
    rm -rf /var/lib/apt/lists/*
WORKDIR /src
```

Build the image and drop into a shell with the repository mounted:

```sh
docker build -t owrt-build .
docker run --rm -it \
    -e HOME=/tmp \
    -v "$PWD":/src -w /src \
    owrt-build bash
```

`FORCE_UNSAFE_CONFIGURE=1` lets autoconf-based packages configure. Run the container as
root (the default) so `apk` can preserve package ownership. If you use `-u "$(id -u):$(id -g)"`
and the build fails with `failed to preserve ... owner`, rerun as root or under
`unshare -r`. After a root build, fix ownership from the host:

```sh
sudo chown -R "$(id -u):$(id -g)" bin build_dir staging_dir
```

`HOME=/tmp` gives git a writable home. On Windows, run this inside WSL2 — a case-sensitive
filesystem is mandatory.

> **Do not mix a normal-user build with a previous `unshare -r` build.** Fake-root builds
> can leave source files owned by `nobody`; a later normal build then fails while
> re-extracting with `tar: Cannot open: File exists` /
> `tar: Cannot utime: Operation not permitted`. Fix it with:
>
> ```sh
> rm -rf build_dir
> ```
>
> or run the build in the root container described above.

If you already have Docker and want a prebuilt toolchain image, the OpenWrt buildworker
works the same way:

```sh
docker run --rm -it -e HOME=/tmp \
    -e FORCE_UNSAFE_CONFIGURE=1 -v "$PWD":/src -w /src \
    ghcr.io/openwrt/buildbot/buildworker-v3.8.0:v9 bash
```

Then follow [Compile](#compile) inside the container.

### Native build (Debian / Ubuntu)

```sh
sudo apt-get update
sudo apt-get install -y build-essential clang flex bison gawk gettext git \
  libncurses-dev libssl-dev python3 python3-dev python3-setuptools rsync swig \
  unzip wget zlib1g-dev file libelf-dev subversion bc bsdextrautils ca-certificates
```

### Compile

Run these **inside the container** (or your native shell), from the repository root:

```sh
# 1. Fetch package feeds (mandatory: LuCI comes from the feed)
./scripts/feeds update -a
./scripts/feeds install -a

# 2. Load the JCOW407 configuration
cp jcow407.defconfig .config
make defconfig

# 3. Fetch sources, then build
# The external airoha_all kernel is cloned by the build; download failures here
# are non-fatal.
make download -j"$(nproc)" || true
make -j"$(nproc)"
```

If a parallel build fails, re-run serially for readable errors: `make -j1 V=s`.

The first build also clones the external `airoha_all` kernel tree; this can take a few
minutes and needs network access to `sirherobrine23.com.br`. To pre-fetch and warm it
before a full build, run `make target/linux/prepare`. The images land in
`bin/targets/airoha/en7528/`:

```
openwrt-<version>-airoha-en7528-jiofiber_jcow407-squashfs-tclinux.trx      # flash this
openwrt-<version>-airoha-en7528-jiofiber_jcow407-squashfs-sysupgrade.bin  # later upgrades
```

Flash the **`.trx`** for the first install. The `sysupgrade.bin` is only for upgrading an
already-running OpenWrt.

### Build on GitHub Actions (Debian image)

A ready-made workflow is included at
[`.github/workflows/build-jcow407.yml`](.github/workflows/build-jcow407.yml). It builds on a
**Debian bookworm** container on every push to `airoha` and on manual dispatch, then
uploads the images as a workflow artifact.

1. Push this repository (branch `airoha`) to GitHub.
2. Open **Actions → Build JCOW407 OpenWrt → Run workflow** (or just push).
3. Download `openwrt-jcow407-<run>` from the run's **Artifacts** section.

Verify a download before flashing:

```sh
sha256sum -c sha256sums --ignore-missing
```

---

## Flashing

> **Only ever write `tclinux` (bank 1).** Leave `bootloader`, `romfile` and `tclinux_slave`
> alone. A verified bank-2 rollback is your safety net; test it *before* you rely on it.

You will need: root shell on stock (see [Prerequisites](#prerequisites-get-root-before-you-flash)),
the built `.trx`, and your PC and router on the same LAN.

### Method A :  from the root shell (recommended)

This is the fastest and least invasive path; no case opening and no UART adapter.

1. **Serve the image from your PC** (note your PC's LAN IP, e.g. `192.168.29.100`):

   ```sh
   python3 -m http.server 8000
   ```

2. **On the router (root shell)**, fetch, verify, and write bank 0:

   ```sh
   cd /tmp
   # use the exact filename from your build output
   wget http://192.168.29.100:8000/openwrt-<version>-airoha-en7528-jiofiber_jcow407-squashfs-tclinux.trx -O fw.trx
   sha256sum fw.trx          # must match the build's sha256sums
   mtd -f write /tmp/fw.trx tclinux
   ```

   `mtd -f` bypasses the vendor TRX signature check and is **required** for an OpenWrt
   image.

3. **Switch the boot flag to bank 0 and reboot:**

   ```sh
   /usr/bin/sys bootflag swap
   /usr/bin/sys bootflag read
   # Must retrun bootflag=0
   reboot
   ```

   If `/usr/bin/sys` is unavailable, use the UART bootloader sequence in
   [Recovery](#recovery-and-boot-bank-switching).

4. Wait ~60 s, connect a LAN cable to `lan1`–`lan4`, and open **http://192.168.1.1**.

### Method B : UART (alternative / recovery)

Use this if you cannot get a root shell, or if the device no longer boots. I haven't tested this personally.

1. Power off, open the case, and locate the UART header (a 3.3 V USB-TTL adapter is
   required). Connect **GND, TX→RX, RX→TX** only. **Do not connect VCC.**
2. Open a serial terminal at **115200 8N1**, then power on.

   **Serial login (if the console prompts for one):**

   | Username | Password |
   |---|---|
   | `telecomadmin` | `nE7jA%5m` |

   This is the generic, well-known ONT factory account (same on every device, not
   per-unit). It is the **stock web/config** credential and is not guaranteed to open the
   serial console on newer firmware the console login is serial-derived or randomised, and
   repeated failures can reset the unit. Try it once, quietly; don't brute-force it.

3. Interrupt the boot when prompted (`Press any key in 1 secs to enter boot command mode`)
   to reach the `bldr>` console.
4. Boot an OpenWrt initramfs into RAM and flash from its shell. xmodem is slow at 115200;
   use the bootloader's TFTP server if it offers one.

   ```
   bldr> xmdm 80020000 <initramfs-length-in-hex>
   # ...send the initramfs over your terminal's xmodem...
   bldr> jump
   ```

   Then, in the initramfs shell:

   ```sh
   mtd -f write /tmp/fw.trx tclinux
   ```

   The `bldr>` transfer syntax and staging address vary between bootloader builds. `0x80020000`
   is the usual staging address; this board's kernels are linked to load at `0x80002000`. Do
   not name the initramfs `tcboot.bin` or `tclinux.bin`, and verify the address on your unit
   before relying on it.

5. Set the boot flag to bank 0 with the bootloader (after verifying the address on your
   unit `reservearea + 0x200000 = 0xdfc0000`), or reboot and switch it from Linux.

---

## Recovery and boot-bank switching

Bank 1 (`tclinux_slave`) still holds the factory Jio firmware, so switching the boot flag
back is your recovery.

### From OpenWrt

```sh
en75_chboot             # show current boot flag
en75_chboot factory     # boot the stock bank (bank 1)  <- rollback
en75_chboot openwrt     # boot bank 0 (OpenWrt)
reboot
```

`en75_chboot` is the OpenWrt-native tool for this board: it edits the flag byte in
`reservearea` block 16 with `flash_erase` + `dd`. (`fw_setenv bootflag 1` is *not*
reliable here  this boot flag is not a U-Boot environment.)

### From the stock firmware

```sh
/usr/bin/sys bootflag read      # current flag
/usr/bin/sys bootflag swap      # toggle bank
reboot
```

### From the UART bootloader (`bldr>`)

Switch the boot flag to the factory bank without booting an OS (addresses verified against
this board's `reservearea` at `0xdfc0000`):

```
bldr> memwl 80020000 31
bldr> flash dfc0000 80020000 1
bldr> go
```

To boot OpenWrt instead, write `30` in place of `31`.

### If it does not boot
There are scenarios when switching might still load OpenWRT, but a reboot from inside OpenWRT fixes it.
You can get into Openwrt failsafe mode when the prompt appears and run `mount_root` then `reboot -f`.
Else:

1. Connect UART and interrupt the boot to reach `bldr>`.
2. Switch the boot flag back to the factory bank (`31`) as above.
3. **Do not erase anything "to start clean"** the stock bank is the recovery.
4. Re-check that the image you wrote was the `tclinux.trx` for `jiofiber_jcow407` and that
   its checksum matched.

---

## JioFiber GPON identity

The first-boot defaults target the stock JCOW407/JioFiber identity:

- vendor ID `SKYW`, equipment ID `ECONET`
- hardware version `RP0101`
- software version `JCOW407_R2.59.1`
- OMCC version `0xA0`
- OLT interoperability profile `nokia-alcl` (forced)
- WAN on `pon0.1015` (DHCP + DHCPv6, hostname `*`)

The hardware GPON serial is read from the stock `reservearea` NVMEM cell at
`0x14029c`. The unit-specific PLOAM password / SLID and WAN MAC can be set with the
included helper:

```sh
# Use the hardware serial and pon0 MAC
jiofiber-config native

# Or clone a subscribed router
jiofiber-config clone SKYW12345678 AA:BB:CC:DD:EE:FF 00000001 [SLID]

# Show the current identity
jiofiber-config status
```

`clone` maps the optional 4th argument to the PLOAM password and the optional 5th
argument to the OMCI/registration ID (SLID). The WAN DHCP Option 60/61 values are
derived from the WAN MAC.

> GPON bring-up is working, but it has not yet been verified against a live Jio
> connection. EPON is present in the same stack but untested.

---

## First boot and verification

After the first boot, OpenWrt comes up at **http://192.168.1.1** with DHCP on `lan1`–`lan4`.
The root password is **empty** and Wi-Fi is **disabled** by default set a password and
configure Wi-Fi immediately (LuCI, or `passwd` + `uci`).

Sanity checks over SSH or the UART console:

```sh
cat /proc/mtd                    # tclinux is bank 1
ip -br link                      # lan1-4 up, DSA bridge br-lan
iwinfo                           # 2.4 GHz + 5 GHz radios present
dmesg | grep -iE 'mt76|pcie|nand|ubi'
en75_chboot                      # boot flag points at OpenWrt
```

Checklist:

- [ ] LuCI reachable at `192.168.1.1`; SSH works.
- [ ] `lan1`–`lan4` link at 1 GbE through the DSA bridge.
- [ ] Both radios probe and pass traffic (EEPROM loads, no EFUSE errors).
- [ ] Config changes survive a reboot (UBI overlay is writable).
- [ ] Rollback to stock works (`en75_chboot factory` + reboot), then switch back.

Future upgrades use the `sysupgrade.bin` from LuCI or `sysupgrade -n <file>`.

---

## Credits

- **[JFxploit](https://github.com/JFC-Group/JFxploit)** by **JFC-Group** : The stock
  WebUI exploitation toolkit used to obtain root before flashing.
- **[jcow407-openwrt](https://github.com/galaxy338/jcow407-openwrt)** by **galaxy338**: The community JCOW407 port (defconfig, dual-bank flashing notes, `jiofiber-config`) Based on `airoha` target.
- **OpenWrt Project** and all kernel/platform contributors for the upstream EcoNet/Airoha
  EN7528 support.

### xPON / OMCI

- **[Matheus Sampaio Queiroga (@Sirherobrine23)](https://github.com/Sirherobrine23)** —
  the main author of the downstream Airoha/EcoNet xPON work: the
  [`airoha_all`](https://sirherobrine23.com.br/airoha/kernel.git) kernel tree,
  `net/xpon`, `net/omci`, the Airoha xPON PHY/optical frontend support,
  `xpon-agent`, `luci-app-xpon`, and the related OpenWrt device bring-up.
- **OpenWrt PR [#20104](https://github.com/openwrt/openwrt/pull/20104)**
  (*airoha: Add many devices and enable drivers and draft xPON driver*) — the upstream
  integration point for the Airoha/EcoNet xPON stack.
- The contributors to the downstream `airoha_en7523_all` patch series, including the
  xPON/OMCI, Airoha Ethernet, EN7571 BOSA and OLT-interoperability work. The xPON draft
  also builds on earlier work by **Merbanan** and other Linux xPON/OMCI contributors.
- **EcoNet / Airoha** for the EN7528, EN7571 and related hardware documentation used by
  the downstream drivers.

---

## License

OpenWrt is licensed under **GPL-2.0**. See [COPYING](COPYING) and [LICENSES/](LICENSES/).

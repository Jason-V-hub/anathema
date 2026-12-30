<!-- SPDX-License-Identifier: MIT -->
# X870 development handoff for the MacBook Air

26 December 2026 · Anathema installer 0.1.2 · macOS 27.3 target · [MIT](../../LICENSE)

**29 December follow-up** · [X870 Resizable BAR measurements](REBAR.md) document a 32 GiB RX 7900 XTX BAR0 after native enumeration and a working onboard RTL8125D link. The build notes below describe the earlier baseline.

**First task on the Mac** — build and verify the Intel x86_64 AnathemaRGE kernel extension for the desktop's Realtek RTL8125D. Keep the bundle local and unsigned. The Mac is the build host. Hardware testing belongs on the X870 PC.

## Get the right sources

| Repository | Starting point | Role |
|---|---|---|
| [Jason-V-hub/anathema](https://github.com/Jason-V-hub/anathema/tree/agent/x870-handoff) | `agent/x870-handoff` based on `ca6fd01` | This document, platform tools and bootloader |
| [Jason-V-hub/anathema-drivers](https://github.com/Jason-V-hub/anathema-drivers) | `main` at `ba0ab3a7649eb29662fbcc41ac7217468e02261d` | Native build, firmware fetcher and GitHub workflow |
| [Upstream drivers](https://github.com/summythq/anathema-drivers) | `a49b73c9dc58238a833a2ab8b8747c86007acecb` | Parent's submodule pin and base for upstream contributions |

For a fresh checkout, use an empty parent directory. This uses a per-clone submodule URL override so the tracked .gitmodules stays unchanged. For an existing checkout, inspect status and remotes first and preserve any work.

```bash
set -e
git clone --branch agent/x870-handoff https://github.com/Jason-V-hub/anathema.git
cd anathema
git remote add upstream https://github.com/summythq/anathema.git
git config submodule.tools/m27/kext.url https://github.com/Jason-V-hub/anathema-drivers.git
git submodule update --init tools/m27/kext
cd tools/m27/kext
git remote add upstream https://github.com/summythq/anathema-drivers.git
git remote -v
git diff --exit-code HEAD ba0ab3a7649eb29662fbcc41ac7217468e02261d -- AnathemaRGE shared/pci_quiet.h
git switch -c agent/mac-rtl8125d ba0ab3a7649eb29662fbcc41ac7217468e02261d
```

Run the next block from the driver repository root. The fork's extra commit adds CI. The parent will show a changed submodule while the branch is checked out. Keep that pointer out of commits. Avoid submodule updates while working on the driver branch. The existing root HANDOFF.md is for installer front ends.

## Build and verify

Use Xcode 27.3 or matching Command Line Tools on the Mac with the macOS 27 SDK, kernel headers, Clang and Python 3. If the tools are missing, check Software Update or Apple's developer downloads. The owner reviews and accepts any Apple agreements. No Apple SDK material belongs in Git. An Apple Silicon Mac can run the host tests natively while the build script targets Intel. Verify the result even if compilation exits cleanly.

```bash
set -e
git status --short --branch
git rev-parse HEAD
xcode-select -p
xcrun clang --version
python3 --version
sdk=$(xcrun --sdk macosx --show-sdk-path)
version=$(xcrun --sdk macosx --show-sdk-version)
echo "macOS SDK $version"
test "${version%%.*}" = 27
test -f "$sdk/System/Library/Frameworks/Kernel.framework/Headers/IOKit/network/IOEthernetController.h"
CXX=clang++ bash AnathemaRGE/tests/run.sh
bash AnathemaRGE/build.sh
bundle=AnathemaRGE/AnathemaRGE.kext
k="$bundle/Contents"
bin="$k/MacOS/AnathemaRGE"
plutil -lint "$k/Info.plist"
grep -q 0x812510ec "$k/Info.plist"
lipo -verify_arch x86_64 "$bin"
file "$bin"
otool -hv "$bin" | grep KEXT_BUNDLE
cmp AnathemaRGE/rge-license "$k/Resources/rge-license"
out=$(mktemp -d "$HOME/Downloads/AnathemaRGE.XXXXXX")
ditto -c -k --keepParent "$bundle" "$out/AnathemaRGE.zip"
cp LICENSE "$out/"
git rev-parse HEAD > "$out/BUILD.txt"
echo "macOS SDK $version" >> "$out/BUILD.txt"
xcrun clang --version >> "$out/BUILD.txt"
(cd "$out" && shasum -a 256 AnathemaRGE.zip > SHA256SUMS && shasum -a 256 -c SHA256SUMS)
echo "$out"
```

The build uses pinned OpenBSD firmware tables. Keep the Realtek notice with them. If any check fails, record the first error, source revision and tools used. Do not load the extension on the Air, disable security controls, or change the PC's boot media. A standalone kext still needs a matching kernel collection for the [one-boot Ethernet test](../ethernet-test.md).

## Evidence from Fedora and bare metal

- ASUS TUF Gaming X870-PLUS WIFI, Ryzen 9 9900X (12 cores / 24 threads), 32 GB. RX 7900 XTX is the intended display GPU. RTX 5070 over OCuLink is optional. Arc A380 is planned for development. No verified accelerated desktop.
- WD Blue SN5000 2 TB is the Anathema drive. The 4 TB SN850X holds Fedora and Windows. Neither disk needs changes for this build.
- Onboard Realtek `10ec:8125`, revision 0c, ASUS `1043:88e1`, Linux r8169 XID 0x688, RTL8125D-1 firmware. Driver selects MAC_R25D_1. No wired carrier on that port at last check. The dock's RTL8153 at 1 Gb/s is a separate device. A real 2.5 Gb/s test needs the motherboard jack and a capable peer.
- Fedora's original and expanded simulations passed with GCC and Clang. The extra tests on Fedora branch `agent/rtl8125d-tests` (local commit `c199386`) cover D1/D2 selection, PHY patch versions, 2.5 Gb/s advertisement and link transitions. A separate duplex patch is also local. Neither is in this checkout. No functional driver fix or native validation is claimed.
- [GitHub Actions build](https://github.com/Jason-V-hub/anathema-drivers/actions/runs/52003452135) could not acquire a hosted Mac twice. No compiler result or artifact came out of those attempts.

### Sanitized diagnostic excerpts

These excerpts come from different boots. The NVMe timeout was transcribed from a photo. No private logs or screenshots are included.

```text
Unrestricted boot with serial logging
  kdp_core zlib memory 0x7000
  Started cpu 22 (lapic id 0000001a)
Storage incident
  IONVMeController::CommandTimeout
  Still waiting for root device
Later one-CPU run with USB override
  AppleUSBHostController::setPowerStateGated: going to state 2 failed with 0xe00002d8
  AppleUSBHostController::hardwareExceptionThreadCallGated: 0x00000040 (command failure)
```

1. The kernel continued beyond 0x7000. Keeping verbose output, removing `serial=3` and adding `cpus=1` reached a slow desktop. BIOS defaults also changed. The cause of the unrestricted stall is unresolved. No proof that CPU count caused the storage timeout. The SSD appeared on a later run.
2. Direct USB input initially worked, then failed intermittently at login. ASMedia ASM4242 `1b21:2426` feeds two VIA `2109:2822` hubs. The four-port type 9 override did not restore input and was removed. Last staged state was one CPU, no serial redirect, no custom USB map. Retest direct input with the dock disconnected before changing CPU count independently.
3. Priorities after the Ethernet build are reproducible boot and input, multicore and NVMe isolation, then dock recovery. Other targets include Arc A380 (DG2), ALC1220 audio and MT7925 Wi-Fi. Record actual PCI IDs before graphics work.

## Collaboration and licensing

Keep all original contributions MIT licensed. Use SPDX-License-Identifier: MIT for new standalone source files. Preserve notices, review each dependency and avoid importing non-MIT code into MIT contributions. Firmware retains its own terms. Keep SDKs, compiled artifacts, generated firmware, device identifiers unique to the machine, credentials, private paths and raw diagnostics out of commits.

Fedora owns hardware baselines, host regression tests and recovery. The Air owns native builds. Coordinate changes through separate branches on the forks, record exact commit IDs and review diffs before publishing. Keep fork-only CI changes out of upstream patches. Driver changes go to the driver repository first. Follow [CONTRIBUTING.md](../../CONTRIBUTING.md) for the later parent pin update. No upstream PR or external post is part of the initial Mac build.

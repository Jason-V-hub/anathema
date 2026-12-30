<!-- SPDX-License-Identifier: MIT -->
# RX 7900 XTX Resizable BAR on X870

29 December 2026 · [MIT license](../../LICENSE) · [X870 handoff](HANDOFF.md)

**Anathema retained a 32 GiB BAR0 on bare metal.** PCI enumeration moved
the window. The OS published the full length at its new address in two
snapshots taken 129 seconds apart. The integrated Radeon 610M drove the
desktop. Metal reported zero devices.

## What ran

- ASUS TUF Gaming X870-PLUS WIFI, BIOS 1805, Ryzen 9 9900X, 32 GiB RAM.
- Anathema 0.1.5, macOS 27.3 build 26C62, one logical CPU enabled.
- RX 7900 XTX at `03:00.0` (`1002:744c`, revision `c8`, subsystem
  `1eae:7901`), Radeon 610M at `75:00.0` and RTX 5070 at `07:00.0`.
- The local BAR32 v2 test loader preserved the XTX allocation, selected
  the 610M framebuffer and checked the XTX bridge windows before USB
  handoff. The test used `npci=0x1000` and `anxpci64=1`. The test kernel
  collection included paired IOPCIFamily changes for large BAR sizing and
  lazy mapping. This report records the experiment. The [stock loader](../../crates/anathema-xboot/src/rebar.rs)
  still normally shrinks large display BARs.

## Comparing the two stages

The loader recorded ReBAR code 15 and a final successful readback. Its
log timestamp preceded kernel boot by ten seconds. The arguments, GPU
identity and display selection agree across stages. The records lack a
shared boot identifier, so the correlation rests on those observations.

| Resource | Before kernel handoff | In Anathema | OS length |
| --- | --- | --- | ---: |
| XTX BAR0 | `0xe800000000` | `0x1000000000` | 32 GiB |
| XTX BAR2 | `0xf000000000` | `0x1800000000` | 256 MiB |
| XTX BAR5 | `0xdd200000` | `0xdd200000` | 1 MiB |

Both the PCI `assigned-addresses` entry and the IOKit memory descriptor
give **34,359,738,368 bytes** for BAR0. Its final inclusive range was
`0x1000000000` through `0x17ffffffff`. BAR2 started at the next byte.
All three parent bridges (`00:01.1`, `01:00.0`, `02:00.0`) published
prefetchable windows covering `0x1000000000` through `0x180fffffff`.
Their non-prefetchable windows covered BAR5. No other enumerated memory
BAR overlapped BAR0.

For future checks, match the card and BAR number, check width and alignment,
and verify containment against the bridge windows at each stage. Record
relocation separately. Use the current OS resource when testing access.
Reusing the firmware address here would target the wrong range.

## What remains to test

The EFI PCI command word was `0x0006`. The OS observations did not establish
whether memory decoding remained enabled or whether the CPU could read
VRAM. A 32 GiB aperture does not measure installed or accessible VRAM.
Next, verify decode and the accessible VRAM bounds before attempting a
small discovery read. No native SDMA job ran during this test.

The 610M owned the 1024 × 768 boot display. The XTX and RTX 5070 had idle
framebuffer objects. The default Metal device was absent and the active
display reported no OpenGL acceleration. The loader reduced the 5070's
BAR1 from 16 GiB to 256 MiB.

Onboard RTL8125D Ethernet negotiated 1 Gbit/s full duplex. DHCP, DNS and
HTTPS worked. The ASM4242 xHCI controller matched a driver but published
no child ports. Neither the expected VIA hubs nor the dock RTL8153 appeared.
The physical dock connection was unconfirmed.

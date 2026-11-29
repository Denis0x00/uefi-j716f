# UEFI for Lenovo TB-J716F

Board UEFI firmware sources for the Lenovo Xiaoxin Pad Pro 2021 (`TB-J716F`,
Snapdragon 870 / SM8250-AC), built on Mu-Silicium for the
[UniXNU](https://github.com/UniXNU/UniXNU) bring-up flow.

## Current Capabilities

- **Board memory map & early protection (`J716fEarlyHandoffLib`, `MemoryMapLib`)**:
  reserves ABL FDT, initrd, inherited framebuffer, boot log, and DXE/XNU windows
  with non-overlapping descriptor checks before HOB publication and MMU setup,
  exposing `High RAM` (`0xD0000000..0x1F8000000`, 4.625 GiB) and `Low RAM 0/1`
  (`0x90500000..0x9BC00000`, `0xB0080000..0xBCC00000`) to host 4.25 GiB
  (`0x110000000`) contiguous XNU memory plus ~909 MiB dynamic GPU WC VRAM and
  64 MiB 32-bit WCN DMA arenas via `/chosen/darwinboot-memory-outside`.
- **Display ownership & console (`J716fInheritedFbDxe`, `J716fKeysDxe`, `J716fIoConsoleBdsDxe`)**:
  verified `oc-like` boot menu entry, volume/power key navigation, clean
  rendering without overlay corruption, restart, and power-off (with external
  USB power removed).
- **Retained early XNU logs (`J716fRamLogLib`, `J716fEarlyLogSecLib`, `J716fHandoffDiagnosticsDxe`)**:
  survives diagnostic reset and long-power-button reset, with Advanced Logger QR
  export and ReadyToBoot payload CRC32 reporting.
- **r35–r38 UFS/SMMU RAM handoff slot (`J716fR35RecordLib`, `J716fR35RecordDxe`, `PlatformSecLib/R35Handoff.c`)**:
  captures the SM8250 UFS HCI + APPS SMMU handoff state in SEC and publishes a
  versioned, checksummed RAM record for the companion XNU storage driver
  (`UniXNU-j716f`, supporting read-only `SHNGROOT` windows and opt-in
  `ShengUfs`-converged 8-slot + GIC SPI 265 persistent Data writeback).
- **Verified iPadOS 17.7.11 hardware handoff (`UniXNU-j716f` full desktop & peripherals)**:
  r38 `SILICIUM_UEFI.fd` (`DarwinBoot` + 80–88 MiB initrd `CRC32` verification +
  `2560x1600` BGRX32 GOP + `PackedRAMDisk` + `GpuAddon` `NGPUADD2` +
  `owner-trust.bundle` + `4.25 GiB` `darwinboot-memory-size` + outside-RAM
  ranges) successfully handed off to XNU through real APFS root mount
  (`disk3s1`), `ShengUfs`-converged 8-slot/SPI-265 25 GiB persistent UFS Data
  (`data-persist=2`) + full built-in apps (`owner-staged-apps=1`), 8-core Kryo
  585 SMP + EPSS CPUfreq + PM8150 RTC, zero-copy SM8250 DPU 6.0 90 Hz scanout +
  RM692E6 DSI0 CoreBrightness backlight, Goodix GT7386 touch + PM8150 buttons,
  Adreno 650 Metal 3D acceleration, QCA6390 Wi-Fi 6 + Bluetooth 5.2, and SM8250
  ADSP full-duplex CoreAudio (4× CS35L41 quad speakers + Bolero DMIC
  microphones) while retaining full `JXLG` early XNU logs across resets.

## Building

See [Building.md](Building.md) for the official UniXNU Format 2 firmware build
path (`./unixnu build firmware`) as well as standalone EDK II `CLANGPDB`
compilation instructions.

The optional core menu-hold patch for local diagnostic builds is kept at
`Resources/UniXNUPatches/j716f-menu-hold.patch`. Without `-D J716F_MENU_DIAGNOSTIC=1`,
`Platforms/Lenovo/j716fPkg/j716f.dsc` compiles directly against upstream
`UniXNU/UniXNU` and produces a 7,340,032-byte (`0x700000`) `SILICIUM_UEFI.fd`.

## Scope & Provenance

- The six upstream submodule gitlink pins are preserved; only `Common/Mu` and
  `Common/Mu_OEM_Sample` are required alongside UniXNU's pinned `mu_basecore`
  feed (`edk2`).
- Generated firmware volumes, boot images, kernels, IPSW/ROM binaries, private
  identities, and device logs are excluded from this repository.
- Original notices, per-file SPDX headers, and [LICENSE](LICENSE) are retained.

References:
- [UniXNU](https://github.com/UniXNU/UniXNU)
- [TB-J716F Device Repository](https://github.com/Denis0x00/UniXNU-j716f)

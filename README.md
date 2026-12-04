# RL78_G22_Xmodem_Transfer

[繁體中文](README.zh-TW.md) | [English](README.md)

Standalone, non-destructive XMODEM-CRC128 communication sample for R7F102GGE2DFB. Sources, configuration and build helpers are included in this project.

[G22 configuration and board results](https://released.github.io/slide_boot_loader_for_RL78/xmodem-device.html#upgrade-g22-xmodem).

Paired examples: [RL78_G22_ISP_Boot_loader_Xmodem](https://github.com/released/RL78_G22_ISP_Boot_loader_Xmodem) and [RL78_G22_ISP_Boot_loader_Xmodem_app](https://github.com/released/RL78_G22_ISP_Boot_loader_Xmodem_app).
## Board and interface

| Item | Configuration |
| --- | --- |
| Clock | HOCO / CPU 32 MHz |
| Update link | UART1 TX / RX P00 / P01, 115200 8-N-1 |
| Diagnostic Log | UART0 TX / RX P12 / P11, 115200 8-N-1 |
| Update interrupt | UART1 RX vector 0x26 |
| Timer vector | 0x2E |
| Flash implementation | RFD Type01; startup copies the Flash driver to RAM |

Vector values are physical byte addresses, not channel numbers. UART0 carries text only. Cross UART TX/RX. Share ground and verify logic levels.

## Image and interrupt ownership

Boot is 0x0000..0x1FFF (8 KiB), with at least 512 bytes spare. App vectors are 0x2000..0x20FF, metadata is 0x2100..0x21FF (256 bytes), and App code starts at 0x2200.
The paired Boot and App support a complete update BIN of up to 54 KiB (55,296 bytes), including vectors, metadata, padding, and the four-byte CRC32. The App region spans `0x02000` through `0x0F7FF`. The final 2 KiB erase block (`0x0F800` through `0x0FFFF`) is reserved.
Boot owns physical vectors: AA selects Boot handlers; 55 forwards through the App table. Normal handlers use RETI; BRK retains RETB.

Standalone Transfer uses its own programmer HEX and requires no App BIN.

## Configuration and application editing

- `image_metadata_config.h`: neutral MCU/Flash/format/Boot identity.
- `isp_transport_config.h`: selected ISP bus/protocol settings; metadata readers use the same values.
- `boot_app_handoff.h`: reserved RAM and AA/55 owner.
- `hal/isp/`: ISP protocol and transport. Device adapters are under `hal/device/` and `hal/flash/`.
- `image_metadata.c/.h`, `image_metadata_profile.c`: independent parser and expected profile.

No protocol parser, Flash operation or formatted log belongs in an ISR.

## Smart Configurator

Open this project's same-name `.scfg` from the CS+ Smart Configurator node.
After editing, use **Generate Code**, then **Rebuild** or the PowerShell command
below. Xmodem uses UART peripherals; UART0 remains the independent text Log.

Pre-build checks the MCU, pins, clocks, serial contract and actual generated
registers, then creates this project's `sc_peripheral_config.generated.h` for
runtime initialization. This header is an output, not an authoring input.
Update-link changes also need the paired Boot's `isp_transport_config.h` and
matching Boot/App/Transfer SC settings.

The existing runtime retains ISR, queue, mailbox, protocol and vector handling.
Configuration steps and the seven-bit I2C / SVA conversion are in the
[SC workflow](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-scfg-workflow).

## Build and files

Open this project's `.mtpj` in CS+ with CC-RL and select **Build / Rebuild**. Existing project build hooks run automatically.

<details><summary>Optional command-line build</summary>

Run in this project root using installed CS+/CC-RL and Windows PowerShell:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

</details>

Use `-Compiler <CubeSuite+.exe>` for a different installed CS+ path. Firmware authoring/build requires no Python or JSON editor. Generated INC/identity files are outputs, not inputs. App/Transfer wrappers build only themselves.

| File under DefaultBuild | Use |
| --- | --- |
| `RL78_G22_Xmodem_Transfer.hex` | Programmer installation of this standalone reset-based diagnostic image |

This is neither an App update BIN nor a Boot-only HEX. It reports device/protocol identity, not installed Boot/App metadata.

## Tool operation and protocol

App/Transfer can advertise optional command0x25 UART diagnostics. Device RX
errors/drops,TX timeouts and queue snapshots are separate from bridge counters.
See [diagnostic fields](https://released.github.io/slide_boot_loader_for_RL78/serial-device.html#serial-uart-diagnostics).

Install the standalone HEX with a programmer. Select **UART / Xmodem > Xmodem Transfer**, then **Discover Test Target > Transfer Test**. A BIN is not required. Flash update commands and ENTER are rejected; INFO capability 0x10 identifies this role.

Framed ISP control stages metadata and checks START. XMODEM-CRC128 carries data (128-byte blocks, CRC16, final 0x1A padding). A complete-image CRC32 still gates EOT and launch; one EOT only.

Diagnostic command 24 starts a RAM CRC32 sink in App/Transfer, not Flash programming. The Tool checks 389 bytes (including a short final block), PING, 96-byte ECHO and counters. Receiver duplicate blocks are compared exactly; diagnostic data never erases/writes Flash or requests reset.

Only a valid installed App supplies the version floor. Enabled policy permits same/newer versions. The explicit force operation skips version ordering for one transaction only; identity, layout, minimum Boot, metadata, vector and CRC checks remain active.

See the local [protocol reference](PROTOCOL.md) for byte layouts and transport behavior.
[Tool operation and wiring](https://released.github.io/slide_simple_renesas_isp_tool/xmodem.html) provides the common operation flow and report links.
Offline build/model results do not establish electrical, physical IRQ/Flash, dynamic-stack, restart or power-interruption acceptance.

## User code entry

`custom_func.c` provides `hardware_init()` for initialization and `loop()` for
foreground service. Add application initialization and foreground work through
these callbacks, retaining the existing communication service calls.
The selected main/startup adapter owns entry and handoff. Generated peripheral
files remain under `src/`; retain the project's MTPJ source selection when using
Code Generator or Smart Configurator, then rebuild to validate the image and vectors.

## Project layout and standalone build

This project includes its own source files, configuration headers and build tools.
A sibling Boot, App or Transfer checkout is not required to compile it.
Keep the project directory name aligned with its `.mtpj` filename; remove a ZIP download suffix when necessary.
Build with CS+ Rebuild, or run the local PowerShell entry:

```powershell
powershell -NoProfile -ExecutionPolicy Bypass -File .\build.ps1
```

| Location | Responsibility |
| --- | --- |
| `custom_func.c` | Project initialization in `hardware_init()` and recurring work in `loop()`; runtime orchestration stays here |
| `hal/can` | CAN service, controller driver and CAN adapter, when used by this project |
| `hal/device` | Device, clock, peripheral and CPU handoff APIs |
| `hal/image` | Metadata parser/profile, image validation and software CRC |
| `hal/flash` | Flash access/geometry APIs, when required by the selected image |
| `hal/isp` | Update/Transfer protocol and transport processing APIs |
| Root configuration headers | Local MCU/Flash, handoff and communication contract |
| `tools` and root PowerShell helpers | Local metadata/IRQ generation and linked-image checks |
| `src` | Code Generator or Smart Configurator peripheral sources |

Only the sources registered in this project's CS+ configuration are linked.
Generated main/vector implementations must not become a second active entry.
Retain the `custom_func.c` callbacks and the selected startup adapter after code generation.

- Boot and App each carry local contracts. Keep MCU, Flash layout, image format, IRQ ABI, handoff and communication settings compatible when installing a pair.
- Edit App releases in `app_image_config.h` and `app_irq_handlers.h` in the App project. Rebuild the selected App to regenerate metadata, vectors, update BIN and timing BINs.
- An App-only build does not require Boot sources and does not rewrite Boot. Optional combined-image packaging may read validated Boot artifacts when available.

## UART0 diagnostic console

- Open the separate diagnostic UART0 terminal at115200/8-N-1. Startup announces the firmware and console. UART1 remains binary-only.
- Valid framed ISP requests/replies print sequence, command, length and payload, eight hexadecimal bytes per CRLF row. CRC128 data blocks belong to the independent stream receiver rather than the framed trace.
- UART0 z/Z requests a normal MCU reset when the binary bus is idle and no stream/update/partial frame remains. The key is deferred during streaming; it does not request the Tool ENTER operation.
- Diagnostic output is bounded; text loss is reported without changing binary wire bytes or CRC acceptance.

## Third-party components

Renesas Flash Driver RL78 Type 01 and generated Renesas components retain their original notices. See the [Renesas G22 support notice](https://www.renesas.com/en/document/tnn/notification-added-rl78g22-group-renesas-flash-driver-rl78-type-01-and-eeprom-emulation-software).

## Role and startup flow

- Role: Transfer.
- [G22 / Xmodem Boot/App flow and platform differences](https://released.github.io/slide_boot_loader_for_RL78/architecture.html#boot-flow-g22-xmodem).
- Transfer uses its own programmer HEX and has no Flash-update path.
- Boot and App must retain matching image and IRQ contracts.

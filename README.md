# Firmngin Factory CLI

Flash and provision Firmngin devices on a factory production line.

## 1. Installation

```bash
curl -fsSL https://firmngin.dev/install | bash
```

Restart your terminal, then confirm the command is available:

```bash
firmngin-factory --help
ff --help
```

The installer also creates an `ff` shortcut in the same directory. On Windows
it writes `ff` for Git Bash and `ff.cmd` for cmd/PowerShell. Pass `--no-alias`
to skip it; an unrelated existing `ff` is never overwritten.

Supported platforms: macOS and Linux on amd64/arm64, and Windows amd64/arm64
through Git Bash. Flashing requires `esptool`:

```bash
pip install esptool
```

## 2. How to use Factory CLI

Sign in and open the interactive factory interface:

```bash
firmngin-factory login
firmngin-factory
```

In the interface, select your workspace, production batch, Master Fleet
firmware, and serial port. The CLI downloads and verifies the firmware, flashes
the board, injects its device identity, and updates the provisioning status.

For non-interactive provisioning:

```bash
firmngin-factory unit provision \
  --workspace "WORKSPACE_ID" \
  --port "/dev/ttyUSB0" \
  --secret-id "DEVICE_SECRET_ID" \
  --firmware-code "FIRMWARE_CODE"
```

Use a factory firmware built with `FIRMNGIN_FACTORY_SERIAL=1`. Master Fleet
firmware must be a complete `.merged.bin` image.

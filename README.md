# firmngin-factory CLI

Public releases and installer for the Firmngin factory-line CLI.

The application source is maintained separately. This repository contains the
public installer and compiled release binaries only.

## Install

```bash
curl -fsSL https://raw.githubusercontent.com/firmngin/factory-cli/main/install | bash
```

Install a specific release:

```bash
curl -fsSL https://raw.githubusercontent.com/firmngin/factory-cli/main/install \
  | bash -s -- --version 0.1.0
```

Supported release targets:

- macOS amd64 and arm64
- Linux amd64 and arm64
- Windows amd64 through Git Bash

Downloaded binaries are verified against the release `checksums.txt` before
installation.

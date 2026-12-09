# Nova Assistant releases

Installers and update files for Nova Assistant, the AI receptionist for Windows. This repository holds release files
only: no source code.

Each release has three files:

- `Nova-Assistant-Setup-<version>.exe`: the installer. Download it and double-click to install; no administrator
  rights are needed.
- `Nova-Assistant-Setup-<version>.exe.blockmap` and `latest.yml`: used by installed copies to update themselves.

Installed copies check here for updates a minute after they start and every 6 hours, and install them at a quiet
moment, never during a call.

# Quick Start

### Requirements
- Arch Linux (or compatible) with `archiso` installed
- Docker (for non-Arch systems)
- `git`, `bash`, standard Linux utilities

### Build ISO

```bash
# Clone the repository
git clone https://github.com/Sage563/SENDUNE-ARCHINSTALLER.git
cd SENDUNE-ARCHINSTALLER

# Build ISO with default settings
sudo ./build_arch_iso.sh SENDUNE_installer

# Build ISO with custom output
sudo ./build_arch_iso.sh SENDUNE_installer out-iso/my-sendune.iso

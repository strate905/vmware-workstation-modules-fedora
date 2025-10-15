# VMware Workstation Kernel Modules for Kernel 6.16+

This directory contains modified VMware Workstation kernel modules that have been patched to work with Linux Kernel 6.16 and later versions.

## Overview

VMware Workstation's official kernel modules (`vmmon` and `vmnet`) are not compatible with newer Linux kernels out of the box. This repository contains patched versions that resolve compilation and runtime issues with Kernel 6.16+.

## Contents

- `vmmon-only/` - Modified VMware Virtual Machine Monitor module
- `vmnet-only/` - Modified VMware Virtual Network module

## Compatibility

- **Tested on**: Fedora Linux with Kernel 6.16.11
- **VMware Version**: VMware Workstation 17.6.4
- **Target Kernels**: 6.16+

## Building and Installation

### Prerequisites
```bash
sudo dnf install kernel-devel kernel-headers gcc make
```

### Build Process
```bash
# Clean previous builds
cd vmmon-only && make clean
cd ../vmnet-only && make clean

# Build modules
cd ../vmmon-only && make
cd ../vmnet-only && make
```

### Installation
```bash
# Copy modules to kernel directory
sudo cp vmmon-only/vmmon.ko /lib/modules/$(uname -r)/misc/
sudo cp vmnet-only/vmnet.ko /lib/modules/$(uname -r)/misc/

# Update module dependencies
sudo depmod -a

# Load modules
sudo modprobe vmmon
sudo modprobe vmnet

# Start VMware service
sudo systemctl start vmware
```

## What Was Modified

The modules have been patched to address:
- Kernel API changes in 6.16+
- Compilation errors with newer GCC versions
- Runtime compatibility issues
- Module loading and initialization problems

## Usage

After successful installation, VMware Workstation should work normally with all virtual machine features intact.

## Notes

- These modules need to be rebuilt after each kernel update
- Always backup your VMs before applying kernel module changes
- This is an unofficial modification - use at your own risk

## Troubleshooting

If VMware service fails to start:
1. Check if modules are loaded: `lsmod | grep vm`
2. Check service status: `systemctl status vmware`
3. Rebuild modules if kernel was updated
4. Ensure all dependencies are installed

## Last Updated

Built for Kernel 6.16.11-200.fc42.x86_64 on 2025-10-15
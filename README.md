# DockerClone

A lightweight container runtime implementation in Go, built to understand Docker internals.

## Requirements

- Go 1.21+
- **Linux OS** (required for namespaces and cgroups)
- Root/sudo access (for namespace operations)

### Running on Windows

Since Docker containers rely on Linux kernel features (namespaces, cgroups), you cannot run this natively on Windows. You have two options:

**Option 1: WSL2 (Recommended if you don't want to install a Linux Boot or VM)**
- Install Windows Subsystem for Linux 2
- Develop in Windows, run/test in WSL2
- Best performance on Windows

```powershell
# Install WSL2
wsl --install
```

**Option 2: Linux VM**
- Use VirtualBox, VMware, or Hyper-V
- Install Ubuntu or another Linux distribution
- Slower than WSL2 but works on any system


## Team

Built for CS4080

# Identity Security Active Directory Lab

## Overview:


## Set up:
- Proxmox
- Windows Server 2025
- Windows 11 Pro
- 


## Early Issues:
- Setting up Windows 11 and Server 2025 OS on proxmox vm's required some precise configuring. Both need secure boot so BIOS had to be set to UEFI which also requires the addition of EFI Disk. It is also recommended to use TPM State as well. Host was selected for the CPU cores. The addition of virtio-win.iso was required for install of each OS and for proper network drivers to be installed (The virtio iso holds the necessary drivers for windows to be able to interact and read the hardware of the vm).  

##

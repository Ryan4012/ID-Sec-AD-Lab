# Identity Security Active Directory Lab

## Overview:
DC01(Domain Controller):
- Acts as my primary AD DS, DNS, and DHCP server
- Runs Active Directory Domain Service (AD DS)
- 

CA01(Certificate Authority):
- Acts as a Tier0\Servers member server which hosts AD CS for internal Certificate Authority
- Runs Active Directory Certificate Service (AD CS)

PAW01(Privileged Access Workstation):
- Acts as a Tier0\Devices IT admin workstation
- Runs RSAT (Remote Server Administration Tool)
-

MGMT01(Management):
- Acts as a Tier1\Servers member server which hosts SMB file shares with NTFS permissions, Windows Admin Center, and Group Policy Management
- 

WS01(Workstation):
- Acts as a Tier2\Workstations member to simulate a standard Windows 11 user endpoint
- 

## Set up:
- Proxmox (Hypervisor)
- Windows Server 2025 (OS #1)
- Windows 11 Pro (OS #2)
- Both Windows Server 2025 and Windows 11 downloads required TPM 2.0 and UEFI BIOS (Secure Boot) enabled for each VM. As well as EFI disk and TPM 2.0 disk.
- Each VM also needed virtio drivers which added another iso file to each VM. (virtio-win.iso)
- To limit hardware compatibility issues vCPU's were set to Host instead of default x86_AES


## Early Issues:
- Setting up Windows 11 and Server 2025 OS on proxmox vm's required some precise configuring. Both need secure boot so BIOS had to be set to UEFI which also requires the addition of EFI Disk. It is also recommended to use TPM State as well. Host was selected for the CPU cores. The addition of virtio-win.iso was required for install of each OS and for proper network drivers to be installed (The virtio iso holds the necessary drivers for windows to be able to interact and read the hardware of the vm).
- Initially DC01 and MGMT01 vm's were not able to ping one another and therefore needed a firewall rule to be adjusted.
  - `Enable-NetFirewallRule -DisplayName "File and Printer Sharing (Echo Request - ICMPv4-In)"`
- For the PAW01 vm, booting to W11 Pro started with the standard setup pages. However I wanted to bypass most of those setup screens and create a local account without requiring a email or any online account. Thus using the command to reboot into the setup screens for offline/no internet setup.
  - `OOBE\BYPASSNRO` or `start ms-cxh:localonly`
- 

## Recent Changes:
12/18/26
- Added an Organizational Unit with 3 tiers, each with different groups nested in the tiers
- Moved MGMT01 and PAW01 to there respective tiers and group
- Created and provisioned two new VMs (CA01 and WS01)
- Added CA01 to the domain and Tier0\Servers group

# CodeAlpha_Basic-Network-Sniffer
@CodeAlpha

Kali Linux Installation Guide (Step-by-step)
===========================================

*Date:* 2025-11-08

This file explains how to download, verify, create installation media, and install Kali Linux on a PC. It covers common options (live USB, full install, dual-boot, virtual machine) and post-install tips.

IMPORTANT: Only install Kali on machines you own or have permission to modify. Kali is a penetration-testing distribution — use responsibly and legally.

1) Prerequisites
----------------
- A target PC (64-bit recommended). Check hardware compatibility.
- Minimum: 2 GB RAM (4 GB+ recommended), 20 GB disk space (more for full install).
- Another working computer to create installation media.
- USB flash drive 8 GB or larger (for installation media) OR virtualization software (VirtualBox, VMware, QEMU).
- Internet connection for updates and package downloads.
- (Optional) Checksum tool (sha256sum) and GPG if you want to verify signatures.

2) Download Kali ISO
--------------------
- Official site: https://www.kali.org/get-kali/ (use the Downloads page to choose an image)
- Common options:
  - **Kali Linux Installer (64-bit)** — for full install (graphical/CLI).
  - **Kali Linux Live** — try without installing or persistent USB.
  - **Virtual machine images** — prebuilt for VMware/VirtualBox.
- Choose the architecture (amd64 for most modern PCs).
- Save the `.iso` file to your downloads folder.

3) Verify the download (recommended)
------------------------------------
- On Linux/macOS (terminal):
  1. Download the SHA256SUMS and signature files from the Kali downloads page.
  2. Run:
     ```
     sha256sum kali-<version>-amd64.iso
     ```
     Compare the printed checksum to the official SHA256 value on the website.
  3. (Optional, stronger) Verify the GPG signature following Kali docs:
     - Import Kali signing key and validate the SHA256SUMS signature using `gpg --verify`.
- On Windows, use `CertUtil` or tools like `7-Zip`/`HashCalc` to compute SHA256, or use Gpg4win for GPG verification.

4) Create a bootable USB (two common ways)
-------------------------------------------
Option A — BalenaEtcher (GUI, cross-platform, easy):
1. Download and install BalenaEtcher (https://www.balena.io/etcher/).
2. Select the Kali ISO, choose the USB drive, click 'Flash'.
3. Wait for the process to finish; safely eject the USB.

Option B — `dd` on Linux/macOS (advanced, be careful!)
1. Identify the USB device (e.g., `/dev/sdb`) — **double-check** to avoid overwriting disks:
   ```
   lsblk
   ```
2. Run `dd` (replace `/dev/sdX` with your USB device path; not a partition like /dev/sdX1):
   ```
   sudo dd if=kali-<version>-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync
   sync
   ```
3. Wait until complete and safely eject.

Option C — Rufus on Windows:
1. Download Rufus (https://rufus.ie/).
2. Select ISO, choose partition scheme (MBR for legacy BIOS, GPT for UEFI), click Start.

5) BIOS/UEFI settings
---------------------
- Reboot target PC and enter firmware setup (often F2, Del, F12, Esc).
- Disable Secure Boot if using some non-signed kernels or older installers (Kali usually supports Secure Boot for signed images but some setups require disabling).
- Set USB as first boot device or use the boot menu (F12, Esc, etc.) to boot from USB.
- Enable/disable Legacy/UEFI mode according to your install choice. For modern systems, UEFI+GPT is recommended.

6) Installer choices
--------------------
- **Graphical Installer** — user-friendly, step-by-step GUI.
- **Text-based Installer** — smaller footprint, useful for low-resource systems or advanced partitioning.
- **Live Boot** — run Kali without installation; choose "Live (amd64)" from the USB boot menu.
- If using VirtualBox/VMware, you can use the provided OVA images or boot ISO in a new VM (allocate 2+ CPUs, 4+ GB RAM, and a virtual disk).

7) Installation steps (Graphical installer — typical)
-----------------------------------------------------
1. Boot from USB and choose "Graphical install" or "Install".
2. Select language, location, keyboard layout.
3. Configure network:
   - If connected via Ethernet, installer will attempt DHCP.
   - For Wi-Fi, select network and enter password.
4. Set hostname (e.g., kali) and domain (optional).
5. Create user accounts:
   - Newer Kali versions use a non-root default user at install; follow prompts to create user and password.
6. Set timezone.
7. Partition disks:
   - **Guided – use entire disk** (recommended for a dedicated machine).
   - **Guided – use entire disk and set up LVM** (recommended if you want LVM).
   - **Manual** (for dual-boot or custom partitioning).
   - If dual-booting with Windows, shrink Windows partition first (from Windows Disk Management) and create free space for Kali; then use manual partitioning and be careful with EFI partitions.
8. Configure package manager:
   - Choose network mirror (enable to download updates and additional packages).
   - If asked, configure HTTP proxy if you use one.
9. Install GRUB bootloader:
   - Install to the primary disk's MBR (legacy) or to EFI System Partition for UEFI.
   - Careful with dual-boot: ensure GRUB detects Windows; you can update later with `update-grub`.
10. Finish installation and reboot. Remove USB when prompted.

8) Post-install basic setup
---------------------------
- Log in with the user you created.
- Open a terminal and update packages:
  ```
  sudo apt update
  sudo apt full-upgrade -y
  sudo reboot
  ```
- Optionally install common tools:
  ```
  sudo apt install -y kali-linux-default kali-tools-top10
  ```
  (Avoid installing too many metapackages at once if disk space is limited.)
- Enable non-free repos if needed (edit `/etc/apt/sources.list`) — follow Kali's official guidance.

9) Virtual Machine notes
------------------------
- For VirtualBox:
  - Create a new VM: Type Linux → Debian (64-bit) or "Other Linux".
  - Enable EFI only if you boot the ISO in UEFI mode.
  - Attach ISO as optical drive and boot.
  - Install `virtualbox-guest-additions` (or Guest Additions from the devices menu) for better display/clipboard.
- For VMware:
  - Use Kali VMware images or create a new VM and attach ISO.
  - Install VMware Tools (open-vm-tools) for improved experience.

10) Making a Persistent Live USB (optional)
-------------------------------------------
- Use the Kali Live image and tools like `mkusb` or specialized persistent USB creation tools.
- Many GUI tools (Rufus, balenaEtcher) do not enable persistence automatically — follow Kali docs for persistent storage setup.

11) Troubleshooting tips
------------------------
- No network during install: check drivers (especially Wi-Fi); try Ethernet or use a USB Wi-Fi adapter known to work.
- GRUB not showing Windows: boot into Kali and run:
  ```
  sudo update-grub
  sudo grub-install /dev/sda   # adjust disk as needed
  ```
- Secure Boot issues: disable Secure Boot in UEFI or use signed kernels/images.
- Booting problems on UEFI systems: ensure the EFI partition is present and mounted as `/boot/efi` during install.
- If installer hangs: try the text-based installer or "expert" mode for advanced options.

12) Security & privacy tips
---------------------------
- Change default passwords, enable disk encryption (LUKS) during installation if asked — recommended for laptops.
- Keep system updated: `sudo apt update && sudo apt full-upgrade -y`.
- Limit installing unnecessary network-facing services.
- Store PCAPs and saved credentials securely; they may contain sensitive data.

13) Additional resources
------------------------
- Official Kali docs & installation guides: https://www.kali.org/docs/
- Kali Forums and community: https://forums.kali.org/
- Kali Tools Listing: https://www.kali.org/tools/

14) Quick command cheatsheet
---------------------------
# Update system
sudo apt update && sudo apt full-upgrade -y

# Install common packages
sudo apt install -y curl wget git vim net-tools

# Check disk partitions
lsblk
fdisk -l

# Compute SHA256 checksum
sha256sum kali-<version>-amd64.iso

# Write ISO to USB (example)
sudo dd if=~/Downloads/kali-<version>-amd64.iso of=/dev/sdX bs=4M status=progress oflag=sync

# Mount EFI partition (if needed)
sudo mount /dev/sdX1 /mnt     # example, adjust as required

15) Quick VM install hints (headless / cloud)
---------------------------------------------
- For cloud or headless installs consider automated installers, preseed, or using the Kali cloud images.
- For headless VM installs, enable SSH during install or add an SSH key to the user account.

--- End of File ---

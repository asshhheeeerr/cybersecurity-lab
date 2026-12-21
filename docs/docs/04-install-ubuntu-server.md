04 — Installing Ubuntu Server on Apple Silicon
Introduction

Ubuntu Server is a Linux server operating system used for hosting applications, managing services, and learning server administration.

In this project, Ubuntu Server will act as the second virtual machine.

1. Download Ubuntu Server ARM64

Visit:

https://ubuntu.com/download/server/arm

Download the ARM64 server installation ISO.

2. Create the Ubuntu Virtual Machine
Open UTM.
Click the + button.
Select Virtualize.
Select Linux.
Select the Ubuntu Server ARM64 ISO.
Allocate memory and CPU resources.
Create a virtual disk.
Name the VM Ubuntu-Server.
Save the configuration.

Suggested resources:

RAM: 2 GB or more.
CPU: 2 cores.
Storage: 15 GB or more.
3. Install Ubuntu Server

Start the VM.

Follow the Ubuntu installation wizard:

Select your preferred language.
Configure keyboard settings.
Configure network settings.
Select the storage layout.
Create a username and password.
Configure OpenSSH Server if you want remote administration.
Complete installation.

Reboot after the installation.

If the VM boots into the installer again, eject the installer ISO from the virtual CD/DVD drive and restart the VM.

4. Update Ubuntu Server

Log in and execute:

bash
sudo apt update


Install available updates:

bash
sudo apt upgrade -y
5. Verify Architecture

Run:

bash
uname -m


Expected output:

text
aarch64
6. Check Network Configuration

Run:

bash
ip -br addr


Identify the active network interface and record its assigned IP address.

7. Optional: Check SSH Service

If you enabled OpenSSH during installation:

bash
systemctl status ssh


If SSH was not installed, you can install it:

bash
sudo apt install openssh-server -y
Completion Checklist
Ubuntu Server installed.
Login successful.
ARM64 architecture verified.
System updated.
Network interface identified.
SSH configured if required.

Next: 05 — Network Configuration

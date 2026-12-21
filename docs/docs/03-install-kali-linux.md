03 — Installing Kali Linux on Apple Silicon
Introduction

Kali Linux is a Debian-based Linux distribution used for cybersecurity education, security testing, and networking.

In this lab, Kali will act as one of our virtual machines.

1. Download Kali Linux ARM64

Visit:

https://www.kali.org/get-kali/

Download an appropriate ARM64 installation image for UTM.

Check the official Kali UTM installation guide:

https://www.kali.org/docs/virtualization/install-utm-guest-vm/

2. Create the Kali Virtual Machine
Open UTM.
Click the + button.
Select Virtualize.
Select Other if following the official Kali UTM installation procedure.
Select the downloaded ARM64 installer ISO.
Configure RAM and CPU resources.
Configure virtual disk storage.
Name the VM Kali-Linux.
Save the configuration.
3. Start the Installation

Start the virtual machine and follow the installer.

The official Kali UTM instructions document a console-only installation workaround for affected UTM configurations.

If you encounter a blank display:

Open VM settings.
Follow the Serial device installation workaround in the official Kali UTM guide.
Complete the installation.
Remove the temporary serial device when instructed.
Configure the display according to the official guide.

The exact workaround can depend on the UTM version, so check the current Kali documentation.

4. Complete Initial Setup

After installation:

Log in using your configured account.
Open the terminal.
Update the package lists.
bash
sudo apt update


Upgrade installed packages:

bash
sudo apt full-upgrade -y


Restart if required:

bash
sudo reboot
5. Verify Architecture

Run:

bash
uname -m


Expected output:

text
aarch64
6. Verify Network Interface

Run:

bash
ip -br addr


Identify the active network interface and its IP address.

Record the address for the connectivity testing stage.

Completion Checklist
Kali Linux installed.
System boots successfully.
ARM64 architecture verified.
Initial updates completed.
Network interface identified.

Next: 04 — Install Ubuntu Server

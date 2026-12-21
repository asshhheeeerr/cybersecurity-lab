02 — Installing UTM on macOS
Introduction

UTM is a virtualization application for macOS that allows you to create and run virtual machines.

In this project, UTM will be used to run Kali Linux and Ubuntu Server on an Apple Silicon Mac.

1. Download UTM

Visit:

https://mac.getutm.app/

Download the macOS version and install the application.

Alternatively, if you use Homebrew:

bash
brew install --cask utm
2. Launch UTM
Open UTM from Applications.
Allow any required macOS permissions.
Familiarize yourself with the main interface.
Click the + button to create a virtual machine.
3. Understand the Virtualization Options

UTM provides different ways to run virtual machines.

For this project, use:

Virtualize → Linux

Virtualization uses the host processor architecture and is the preferred approach for ARM64 Linux guests on Apple Silicon.

Avoid selecting Emulate for these ARM64 guests unless you have a specific reason.

4. Network Configuration

UTM offers different networking modes depending on its backend and your macOS version.

For the primary lab:

Use NAT Network on macOS 26 or later when both VMs need internet and VM-to-VM connectivity.
Use Host Only on macOS 26 or later when you want an isolated lab.
For older supported macOS versions, use a QEMU backend with a shared Host Only network if available.

Both VMs must be attached to the same network.

Do not assume that two separate emulated VLANs can communicate.

5. Resource Allocation

Suggested starting configurations:

Resource	Kali Linux	Ubuntu Server
RAM	4 GB	2 GB
CPU cores	2	2
Storage	25 GB	15 GB

These are suggested allocations, not strict requirements. Reduce them if your Mac has limited resources.

6. Save Your Configuration

After configuring a VM:

Review the summary.
Give the machine a recognizable name.
Save the virtual machine.
Confirm that it appears in the UTM library.

Repeat the process for the second VM.

Next:

03 — Install Kali Linux
04 — Install Ubuntu Server

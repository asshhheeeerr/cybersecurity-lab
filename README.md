🍎 MacOS Linux Networking Lab
Connecting Kali Linux & Ubuntu Server with UTM on Apple Silicon

<p align="center">
 <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white" />
 <img src="https://img.shields.io/badge/Virtualization-UTM-blue?style=for-the-badge" />
 <img src="https://img.shields.io/badge/Kali%20Linux-ARM64-557C94?style=for-the-badge&logo=kalilinux" />
 <img src="https://img.shields.io/badge/Ubuntu%20Server-ARM64-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" />
</p>

<p align="center">
 <b>A practical, beginner-friendly guide to Linux virtualization and networking on Apple Silicon Macs.</b>
</p>

📖 About This Project

Welcome to the macOS Linux Networking Lab!

This repository is a step-by-step educational project that demonstrates how to install, configure, and connect two Linux virtual machines on an Apple Silicon Mac using UTM.

The lab consists of two virtual machines:

🐉 Kali Linux: A Linux distribution used for learning networking, security fundamentals, and connectivity testing.
🟠 Ubuntu Server: A lightweight Linux server environment used to learn server administration and network configuration.

The objective is to build a working virtual laboratory where both Linux machines can communicate over a shared virtual network without requiring additional physical computers.

Whether you're learning Linux, virtualization, or networking, this project provides a practical environment to experiment and develop your technical skills.

🎯 What You'll Learn

By completing this project, you will learn how to:

Understand virtualization and ARM64 architecture.
Install UTM on macOS.
Download the correct Linux images for Apple Silicon.
Create a Kali Linux virtual machine.
Install and configure Ubuntu Server.
Understand virtual network modes.
Configure network interfaces and IP addresses.
Connect two Linux virtual machines.
Test communication using ping.
Troubleshoot basic networking problems.
🏗️ Lab Architecture

The following diagram illustrates the environment you will build.

mermaid
flowchart TB
    A["🍎 macOS Host<br/>Apple Silicon M1 / M2 / M3 / M4"]
    B["UTM Virtualization"]
    C["Virtual Network"]
    D["🐉 Kali Linux ARM64"]
    E["🟠 Ubuntu Server ARM64"]

    A --> B
    B --> C
    C --> D
    C --> E

    D <-->|Network Communication| E

    style A fill:#222,color:#fff,stroke:#999
    style B fill:#1758A8,color:#fff
    style C fill:#475569,color:#fff
    style D fill:#557C94,color:#fff
    style E fill:#E95420,color:#fff
Example Network Addressing
Component	Example configuration
Virtual Network	Linux-Lab
Kali Linux	192.168.10.10/24
Ubuntu Server	192.168.10.20/24
Network	192.168.10.0/24

Note: These are example addresses, not guaranteed UTM-assigned addresses. They are intended for a private network where the subnet is available. Follow the networking guide to determine whether to use DHCP or static addressing.

💻 Requirements

Before starting, make sure you have:

Requirement	Details
Host machine	Apple Silicon Mac
Supported chips	M1 / M2 / M3 / M4
Operating system	Compatible macOS version
Virtualization	UTM
VM 01	Kali Linux ARM64
VM 02	Ubuntu Server ARM64
RAM	8 GB minimum recommended; 16 GB preferred
Storage	40 GB or more free space recommended
Internet	Required for downloads and updates
This guide is specifically designed for Apple Silicon Macs. Intel Mac instructions are outside the scope of this project.
📥 Required Downloads

Download operating systems only from their official sources.

Software	Download
UTM	Download UTM
Kali Linux ARM64	Official Kali Downloads
Ubuntu Server ARM64	Official Ubuntu ARM Downloads

Make sure to select ARM64 / AArch64 images instead of x86_64 / AMD64 images.

📚 Installation & Configuration Guide

Follow the documentation in numerical order.

Step	Documentation	Description
01	Prerequisites	Prepare your Mac
02	Install UTM	Set up virtualization
03	Install Kali Linux	Create the Kali VM
04	Install Ubuntu Server	Create the Ubuntu VM
05	Network Configuration	Configure virtual networking
06	Connectivity Testing	Test communication
07	Troubleshooting	Resolve common problems
🌐 Networking Overview

The most important part of this project is establishing communication between Kali Linux and Ubuntu Server.

Both machines must:

Use a compatible virtual network.
Have valid IP addresses.
Be configured within the same subnet for direct IPv4 communication.
Permit the traffic being tested.

Depending on your macOS and UTM version, you can use:

NAT Network: Allows connected virtual machines to communicate and access the internet (macOS 26+ with UTM's Apple Virtualization backend).
Host Only: Allows connected virtual machines to communicate without internet access (macOS 26+ with the Apple backend).
Shared Host Network: An alternative for supported QEMU configurations.

See Network Configuration before assigning addresses.

🧪 Connectivity Testing

Once both machines are configured, identify their actual IP addresses.

On Kali Linux:

bash
ip -br addr


On Ubuntu Server:

bash
ip -br addr


Test connectivity from Kali Linux to Ubuntu Server:

bash
ping -c 4 <UBUNTU_SERVER_IP>


Test the reverse connection from Ubuntu Server:

bash
ping -c 4 <KALI_LINUX_IP>


Replace the placeholders with the actual IP addresses shown by your machines.

A successful test should return replies from the destination machine.

📸 Screenshots & Lab Results

Screenshots will be included to document the actual installation and configuration process.

Folder	Contents
screenshots/utm/	UTM configuration
screenshots/kali-linux/	Kali installation and terminal
screenshots/ubuntu-server/	Ubuntu installation and terminal
screenshots/network-testing/	IP configuration and ping results

All screenshots should be captured from the actual lab environment.

🔧 Troubleshooting

Some common issues you may encounter:

Issue	Possible solution
VM cannot access the network	Check UTM network mode
VMs cannot communicate	Ensure both use the same virtual network
Ping fails	Check IP addresses, subnet and firewall rules
No IP address assigned	Check DHCP or configure a static IP
Installation fails	Verify ARM64 image and VM configuration
VM boots to a blank screen	Check UTM display and installer configuration

For more information, see the Troubleshooting Guide.

🔐 Security & Disclaimer

This project is intended strictly for educational purposes and authorized laboratory environments.

All networking exercises should be performed on virtual machines and networks that you own or have permission to use.

This project is not affiliated with Kali Linux, Ubuntu, Apple, or UTM.

🤝 Contributions

Contributions, suggestions, documentation improvements, and corrections are welcome.

If you find an issue or want to improve this project:

Fork this repository.
Create a new branch.
Make your changes.
Submit a pull request.

See CONTRIBUTING.md for contribution guidelines.

⭐ Support

If you find this project useful, consider giving the repository a star ⭐ on GitHub.

It helps others discover this learning resource!

<p align="center">
 <b>Learn Linux. Understand Networking. Build Your Own Lab.</b>
 <br/>
 Built for the Apple Silicon community.
</p>

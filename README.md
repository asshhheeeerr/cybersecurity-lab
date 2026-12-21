
<h1 align="center">🍎 macOS Linux Networking Lab</h1>

<h3 align="center">Connecting Kali Linux & Ubuntu Server Using UTM on Apple Silicon</h3>

<p align="center">
  <img src="https://img.shields.io/badge/macOS-Apple%20Silicon-000000?style=for-the-badge&logo=apple&logoColor=white" alt="macOS Apple Silicon">
  <img src="https://img.shields.io/badge/Virtualization-UTM-2878C8?style=for-the-badge" alt="UTM">
  <img src="https://img.shields.io/badge/Kali%20Linux-ARM64-557C94?style=for-the-badge&logo=kalilinux" alt="Kali Linux">
  <img src="https://img.shields.io/badge/Ubuntu%20Server-ARM64-E95420?style=for-the-badge&logo=ubuntu&logoColor=white" alt="Ubuntu Server">
  <img src="https://img.shields.io/badge/Level-Beginner-2EA44F?style=for-the-badge" alt="Beginner Friendly">
</p>

<p align="center">
  <b>A hands-on project exploring Linux virtualization, network configuration, and connectivity testing on Apple Silicon Macs.</b>
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#learning-objectives">Learning Objectives</a> •
  <a href="#lab-architecture">Architecture</a> •
  <a href="#installation">Installation</a> •
  <a href="#networking">Networking</a> •
  <a href="#testing">Testing</a> •
  <a href="#references">References</a>
</p>

<hr>

<h2 id="about">📖 About This Project</h2>

<p>Welcome to the <b>macOS Linux Networking Lab!</b></p>

<p>
This repository documents the process of building a small Linux networking laboratory using UTM virtualization software on an Apple Silicon Mac.
</p>

<p>The laboratory consists of two virtual machines:</p>

<ul>
  <li>🐉 <b>Kali Linux ARM64:</b> Used for learning Linux, networking fundamentals, and cybersecurity concepts.</li>
  <li>🟠 <b>Ubuntu Server ARM64:</b> Used for learning Linux server administration and network configuration.</li>
</ul>

<p>
The primary objective is to configure both virtual machines on a compatible virtual network and verify communication between them.
</p>

<p>
No additional physical computers are required. Both operating systems run as virtual machines on the same Mac.
</p>

<hr>

<h2 id="learning-objectives">🎯 Learning Objectives</h2>

<p>By completing this project, you will learn how to:</p>

<ul>
  <li>Understand virtualization and ARM64 architecture.</li>
  <li>Install and configure UTM on macOS.</li>
  <li>Download compatible Linux installation images.</li>
  <li>Create and configure a Kali Linux virtual machine.</li>
  <li>Install and configure Ubuntu Server.</li>
  <li>Understand virtual networking concepts.</li>
  <li>Configure network interfaces and IP addresses.</li>
  <li>Understand IPv4 addressing and subnetting.</li>
  <li>Establish communication between Linux virtual machines.</li>
  <li>Test connectivity using ping.</li>
  <li>Troubleshoot basic networking problems.</li>
</ul>

<hr>

<h2 id="lab-architecture">🏗️ Lab Architecture</h2>

<p>The following diagram represents the intended laboratory architecture. Actual network connectivity must be configured and tested before considering the lab operational.</p>

```mermaid
flowchart TB
    A["🍎 macOS Host - Apple Silicon"]
    B["UTM Virtualization"]
    C["Shared Virtual Network"]
    D["🐉 Kali Linux ARM64"]
    E["🟠 Ubuntu Server ARM64"]

    A --> B
    B --> C
    C --> D
    C --> E
    D <-->|Connectivity Testing| E

    style A fill:#222,color:#fff,stroke:#999
    style B fill:#1758A8,color:#fff
    style C fill:#475569,color:#fff
    style D fill:#557C94,color:#fff
    style E fill:#E95420,color:#fff
```

<h3>📡 Example Network Configuration</h3>

<p>The following addresses are proposed examples for a private IPv4 laboratory network. They are not verified assignments from the actual virtual machines.</p>

| Component | Example Configuration |
|---|---|
| Host Machine | macOS |
| Virtualization | UTM |
| Virtual Network | Lab Network |
| Kali Linux | `192.168.10.10/24` |
| Ubuntu Server | `192.168.10.20/24` |
| Network Subnet | `192.168.10.0/24` |

<blockquote>
<b>Important:</b> Before assigning static IP addresses, verify that the subnet does not conflict with an existing network and that the selected UTM network mode supports communication between both virtual machines.
</blockquote>

<hr>

<h2 id="requirements">💻 System Requirements</h2>

<p>Recommended host configuration:</p>

| Requirement | Configuration |
|---|---|
| Host Machine | Apple Silicon Mac |
| Processor | M1 / M2 / M3 / M4 / M5 |
| Operating System | macOS version compatible with selected UTM backend |
| Virtualization Software | UTM |
| Virtual Machine 01 | Kali Linux ARM64 |
| Virtual Machine 02 | Ubuntu Server ARM64 |
| RAM | 8 GB minimum recommended |
| Preferred RAM | 16 GB or more |
| Free Storage | 40 GB or more |
| Internet | Required for downloads and updates |

<blockquote>
<b>Architecture Compatibility:</b> Use ARM64 / AArch64 images for native virtualization on Apple Silicon. Verify image and UTM compatibility before installation.
</blockquote>

<hr>

<h2 id="downloads">📥 Required Downloads</h2>

<p>Download software and operating system images from their official sources.</p>

| Software | Official Download |
|---|---|
| UTM | [Download UTM](https://mac.getutm.app/) |
| Kali Linux | [Kali Linux Downloads](https://www.kali.org/get-kali/) |
| Ubuntu Server | [Ubuntu Server ARM64](https://ubuntu.com/download/server/arm) |

<p><b>Important:</b> Select ARM64 / AArch64 images rather than AMD64 / x86_64 images when creating native Apple Silicon virtual machines.</p>

<hr>

<h2 id="installation">📚 Installation & Configuration Guide</h2>

<p>Follow the documentation in numerical order.</p>

| Step | Documentation | Description |
|---|---|---|
| 01 | [Prerequisites](docs/01-prerequisites.md) | Prepare your Mac. |
| 02 | [Install UTM](docs/02-install-utm.md) | Install virtualization software. |
| 03 | [Install Kali Linux](docs/03-install-kali-linux.md) | Create the Kali VM. |
| 04 | [Install Ubuntu Server](docs/04-install-ubuntu-server.md) | Create the Ubuntu VM. |
| 05 | [Network Configuration](docs/05-network-configuration.md) | Configure virtual networking. |
| 06 | [Connectivity Testing](docs/06-connectivity-testing.md) | Test communication. |
| 07 | [Troubleshooting](docs/07-troubleshooting.md) | Diagnose common problems. |

<blockquote>
<b>Documentation note:</b> Make sure these filenames and paths exist in your repository. GitHub links are case-sensitive.
</blockquote>

<hr>

<h2 id="networking">🌐 Networking Overview</h2>

<p>The goal is to connect Kali Linux and Ubuntu Server through a compatible virtual network.</p>

<p>For communication to work, both virtual machines must:</p>

<ul>
  <li>Use compatible virtual network adapters.</li>
  <li>Be attached to the same reachable virtual network.</li>
  <li>Have valid IP addresses.</li>
  <li>Use compatible IP subnets for direct IPv4 communication.</li>
  <li>Permit the traffic being tested through their firewalls.</li>
</ul>

<h3>UTM Networking Modes</h3>

| Network Mode | General Purpose |
|---|---|
| Emulated VLAN / Shared Network | Allows virtual machines to communicate through a shared virtual network, depending on configuration. |
| NAT | Provides network access through the host. VM-to-VM communication depends on the selected backend and configuration. |
| Host-only | Provides an isolated network for host and virtual machine communication, where supported. |
| Bridged | Connects a VM to the physical network through a supported host interface. |

<blockquote>
<b>Compatibility:</b> Available networking modes depend on the UTM version, macOS version, virtualization backend, and network configuration. Do not assume that every mode is available in both Apple Virtualization and QEMU.
</blockquote>

<p>See the <a href="docs/05-network-configuration.md">Network Configuration Guide</a> for the actual setup used in this lab.</p>

<hr>

<h2 id="testing">🧪 Connectivity Testing</h2>

<p>After configuring the network, verify the actual IP addresses assigned to both machines.</p>

<h3>Step 01 — Check Kali Linux</h3>

<p>Open the Kali terminal:</p>

```bash
ip -br addr
```

<h3>Step 02 — Check Ubuntu Server</h3>

<p>Open the Ubuntu terminal:</p>

```bash
ip -br addr
```

<h3>Step 03 — Test Kali to Ubuntu</h3>

<p>From Kali Linux, run:</p>

```bash
ping -c 4 <UBUNTU_SERVER_IP>
```

<h3>Step 04 — Test Ubuntu to Kali</h3>

<p>From Ubuntu Server, run:</p>

```bash
ping -c 4 <KALI_LINUX_IP>
```

<p>Replace the placeholders with the actual IP addresses shown by your virtual machines.</p>

<h3>Expected Result</h3>

<p>If both systems can communicate and ICMP traffic is permitted, you should receive replies.</p>

```text
4 packets transmitted, 4 received, 0% packet loss
```

<blockquote>
<b>Testing note:</b> Successful ping tests demonstrate basic IP connectivity. They do not prove that every network service or application is accessible.
</blockquote>

<hr>

<h2 id="screenshots">📸 Screenshots & Lab Evidence</h2>

<p>This section will contain screenshots captured from the actual laboratory environment as the project is completed.</p>

<p>Planned screenshot structure:</p>

```text
screenshots/
│
├── utm/
│   └── virtual-machine-configuration.png
│
├── kali-linux/
│   ├── kali-installation.png
│   └── kali-ip-configuration.png
│
├── ubuntu-server/
│   ├── ubuntu-installation.png
│   └── ubuntu-ip-configuration.png
│
└── network-testing/
    ├── kali-to-ubuntu-ping.png
    └── ubuntu-to-kali-ping.png
```

<p>Final evidence should demonstrate:</p>

<ul>
  <li>Successful installation of both operating systems.</li>
  <li>UTM virtual machine configurations.</li>
  <li>Actual IP addresses on both machines.</li>
  <li>Compatible virtual network configuration.</li>
  <li>Successful two-way connectivity testing.</li>
</ul>

<p><b>Only add screenshots after completing the corresponding steps. Do not present planned results as completed results.</b></p>

<hr>

<h2 id="troubleshooting">🔧 Troubleshooting</h2>

| Problem | Things to Check |
|---|---|
| VM cannot access the internet | Check network adapter and NAT configuration. |
| VMs cannot communicate | Check whether both VMs use the same reachable virtual network. |
| Ping fails | Check IP addresses, subnet masks and firewall rules. |
| No IP address assigned | Check DHCP availability or static configuration. |
| Installation fails | Verify image architecture and VM settings. |
| VM boots to a blank screen | Check display configuration and installation media. |
| SSH connection fails | Check SSH service status and firewall rules. |

<p>See the <a href="docs/07-troubleshooting.md">Troubleshooting Guide</a> for detailed solutions.</p>

<hr>

<h2 id="references">📚 Official References & Resources</h2>

<h3>🖥️ UTM</h3>

<ul>
  <li><a href="https://mac.getutm.app/">UTM Official Website</a></li>
  <li><a href="https://docs.getutm.app/">UTM Documentation</a></li>
  <li><a href="https://docs.getutm.app/settings-apple/devices/network/">UTM Apple Virtualization Networking</a></li>
  <li><a href="https://docs.getutm.app/settings-qemu/devices/network/network/">UTM QEMU Networking</a></li>
</ul>

<h3>🐉 Kali Linux</h3>

<ul>
  <li><a href="https://www.kali.org/">Kali Linux Official Website</a></li>
  <li><a href="https://www.kali.org/get-kali/">Kali Linux Downloads</a></li>
  <li><a href="https://www.kali.org/docs/virtualization/install-utm-guest-vm/">Installing Kali Linux on UTM</a></li>
</ul>

<h3>🟠 Ubuntu Server</h3>

<ul>
  <li><a href="https://ubuntu.com/">Ubuntu Official Website</a></li>
  <li><a href="https://ubuntu.com/download/server/arm">Ubuntu Server ARM64 Downloads</a></li>
  <li><a href="https://ubuntu.com/server/docs/installation/">Ubuntu Server Installation Guide</a></li>
  <li><a href="https://ubuntu.com/server/docs/explanation/networking/">Ubuntu Server Networking</a></li>
  <li><a href="https://netplan.readthedocs.io/en/stable/">Netplan Documentation</a></li>
</ul>

<hr>

<h2 id="security">🔐 Security & Disclaimer</h2>

<p>This project is intended for educational purposes and authorized laboratory environments.</p>

<ul>
  <li>Perform experiments only on systems and networks you own or have permission to use.</li>
  <li>Keep virtual machines updated.</li>
  <li>Do not expose vulnerable laboratory services to untrusted networks.</li>
  <li>Never publish passwords, private keys, or other sensitive information in this repository.</li>
</ul>

<p>This is an independent educational project and is not affiliated with or officially endorsed by Apple, UTM, Kali Linux, or Ubuntu.</p>

<hr>

<h2 id="contributions">🤝 Contributions</h2>

<p>Contributions, suggestions, corrections, and documentation improvements are welcome.</p>

<ol>
  <li>Fork this repository.</li>
  <li>Create a branch for your changes.</li>
  <li>Make your improvements.</li>
  <li>Commit your changes.</li>
  <li>Submit a pull request.</li>
</ol>

<hr>

<h2>⭐ Support This Project</h2>

<ul>
  <li>⭐ Star the repository.</li>
  <li>🍴 Fork it and experiment with your own virtual lab.</li>
  <li>📢 Share it with other Linux and networking learners.</li>
  <li>🤝 Contribute improvements.</li>
</ul>

<hr>

<p align="center">
  <b>Learn Linux. Understand Networking. Build Your Own Lab.</b>
  <br><br>
  Made with ❤️ for the Apple Silicon community.
</p>

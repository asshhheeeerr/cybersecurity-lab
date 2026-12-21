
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
  <b>A practical, beginner-friendly guide to Linux virtualization and networking on Apple Silicon Macs.</b>
</p>

<p align="center">
  <a href="#about">About</a> •
  <a href="#learning-objectives">Learning Objectives</a> •
  <a href="#lab-architecture">Architecture</a> •
  <a href="#installation">Installation</a> •
  <a href="#networking">Networking</a> •
  <a href="#references">References</a>
</p>

<hr>

<h2 id="about">📖 About This Project</h2>

<p>Welcome to the <b>macOS Linux Networking Lab!</b></p>

<p>
This repository is a hands-on educational project that demonstrates how to install, configure, and connect two Linux virtual machines on an <b>Apple Silicon Mac (M1, M2, M3, M4 or M5)</b> using <b>UTM virtualization software</b>.
</p>

<p>The laboratory consists of two virtual machines:</p>

<ul>
  <li>🐉 <b>Kali Linux:</b> A Linux distribution used for learning networking, cybersecurity fundamentals, and connectivity testing.</li>
  <li>🟠 <b>Ubuntu Server:</b> A lightweight Linux server environment used to learn server administration and network configuration.</li>
</ul>

<p>
The main objective is to establish communication between both virtual machines through a shared virtual network.
</p>

<p><b>No additional physical computers are required.</b> Both operating systems run inside your Mac.</p>

<hr>

<h2 id="learning-objectives">🎯 Learning Objectives</h2>

<p>By completing this project, you will learn how to:</p>

<ul>
  <li>Understand virtualization and ARM64 architecture.</li>
  <li>Install and configure UTM on macOS.</li>
  <li>Download the correct Linux images for Apple Silicon.</li>
  <li>Create a Kali Linux virtual machine.</li>
  <li>Install and configure Ubuntu Server.</li>
  <li>Understand different virtual network modes.</li>
  <li>Configure network interfaces and IP addresses.</li>
  <li>Connect multiple Linux virtual machines.</li>
  <li>Test communication using <code>ping</code>.</li>
  <li>Understand basic IP addressing and subnetting.</li>
  <li>Troubleshoot common networking problems.</li>
</ul>

<hr>

<h2 id="lab-architecture">🏗️ Lab Architecture</h2>

<p>The following diagram represents the virtual environment we aim to build.</p>

```mermaid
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
```

<h3>📡 Example Network Configuration</h3>

<table>
  <thead>
    <tr>
      <th align="left">Component</th>
      <th align="left">Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><b>Host Machine</b></td><td>macOS</td></tr>
    <tr><td><b>Virtualization</b></td><td>UTM</td></tr>
    <tr><td><b>Virtual Network</b></td><td>Linux-Lab</td></tr>
    <tr><td><b>Kali Linux</b></td><td><code>192.168.10.10/24</code></td></tr>
    <tr><td><b>Ubuntu Server</b></td><td><code>192.168.10.20/24</code></td></tr>
    <tr><td><b>Network Subnet</b></td><td><code>192.168.10.0/24</code></td></tr>
  </tbody>
</table>

<blockquote>
<b>Note:</b> These IP addresses are examples, not guaranteed UTM-assigned addresses. Verify your actual network configuration and subnet availability before assigning static addresses.
</blockquote>

<hr>

<h2>💻 System Requirements</h2>

<p>Before starting the lab, make sure your Mac meets the following requirements.</p>

<table>
  <thead>
    <tr>
      <th align="left">Requirement</th>
      <th align="left">Recommended Configuration</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><b>Host Machine</b></td><td>Apple Silicon Mac</td></tr>
    <tr><td><b>Supported Processors</b></td><td>M1 / M2 / M3 / M4 /M5</td></tr>
    <tr><td><b>Operating System</b></td><td>Compatible macOS version</td></tr>
    <tr><td><b>Virtualization Software</b></td><td>UTM</td></tr>
    <tr><td><b>Virtual Machine 01</b></td><td>Kali Linux ARM64</td></tr>
    <tr><td><b>Virtual Machine 02</b></td><td>Ubuntu Server ARM64</td></tr>
    <tr><td><b>RAM</b></td><td>8 GB minimum recommended</td></tr>
    <tr><td><b>Preferred RAM</b></td><td>16 GB or more</td></tr>
    <tr><td><b>Free Storage</b></td><td>40 GB or more recommended</td></tr>
    <tr><td><b>Internet Connection</b></td><td>Required for downloads and updates</td></tr>
  </tbody>
</table>

<blockquote>
<b>Architecture Compatibility:</b> This project is specifically designed for Apple Silicon Macs. Use ARM64 / AArch64 operating system images instead of AMD64 / x86_64 images.
</blockquote>

<hr>

<h2>📥 Required Downloads</h2>

<p>Download all required software and operating systems from their official websites.</p>

<table>
  <thead>
    <tr>
      <th align="left">Software</th>
      <th align="left">Official Download</th>
    </tr>
  </thead>
  <tbody>
    <tr>
      <td><b>UTM</b></td>
      <td><a href="https://mac.getutm.app/">Download UTM</a></td>
    </tr>
    <tr>
      <td><b>Kali Linux ARM64</b></td>
      <td><a href="https://www.kali.org/get-kali/">Kali Linux Downloads</a></td>
    </tr>
    <tr>
      <td><b>Ubuntu Server ARM64</b></td>
      <td><a href="https://ubuntu.com/download/server/arm">Ubuntu Server Downloads</a></td>
    </tr>
  </tbody>
</table>

<p><b>Important:</b> Make sure you download the correct ARM64 installation images for Apple Silicon.</p>

<hr>

<h2 id="installation">📚 Installation & Configuration Guide</h2>

<p>This repository is divided into individual documentation files to make the installation process easier to understand.</p>

<p><b>Follow the tutorials in numerical order.</b></p>

<table>
  <thead>
    <tr>
      <th>Step</th>
      <th align="left">Documentation</th>
      <th align="left">Description</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>01</td><td><a href="docs/01-prerequisites.md">Prerequisites</a></td><td>Prepare your Mac.</td></tr>
    <tr><td>02</td><td><a href="docs/02-install-utm.md">Install UTM</a></td><td>Set up virtualization.</td></tr>
    <tr><td>03</td><td><a href="docs/03-install-kali-linux.md">Install Kali Linux</a></td><td>Create the Kali VM.</td></tr>
    <tr><td>04</td><td><a href="docs/04-install-ubuntu-server.md">Install Ubuntu Server</a></td><td>Create the Ubuntu VM.</td></tr>
    <tr><td>05</td><td><a href="docs/05-network-configuration.md">Network Configuration</a></td><td>Configure virtual networking.</td></tr>
    <tr><td>06</td><td><a href="docs/06-connectivity-testing.md">Connectivity Testing</a></td><td>Test communication.</td></tr>
    <tr><td>07</td><td><a href="docs/07-troubleshooting.md">Troubleshooting</a></td><td>Resolve common problems.</td></tr>
  </tbody>
</table>

<hr>

<h2 id="networking">🌐 Networking Overview</h2>

<p>The main objective of this project is to establish communication between Kali Linux and Ubuntu Server.</p>

<p><b>Both virtual machines must:</b></p>

<ul>
  <li>Be connected to the same compatible virtual network.</li>
  <li>Have correctly configured network interfaces.</li>
  <li>Have valid IP addresses.</li>
  <li>Use compatible IP subnets for direct IPv4 communication.</li>
  <li>Permit the network traffic being tested.</li>
</ul>

<h3>Available UTM Network Modes</h3>

<table>
  <thead>
    <tr>
      <th align="left">Network Mode</th>
      <th align="left">Purpose</th>
    </tr>
  </thead>
  <tbody>
    <tr><td><b>NAT Network</b></td><td>Allows connected VMs to communicate and access the internet.</td></tr>
    <tr><td><b>Host Only</b></td><td>Allows connected VMs to communicate without internet access.</td></tr>
    <tr><td><b>Shared Host Network</b></td><td>An alternative networking configuration through supported QEMU setups.</td></tr>
  </tbody>
</table>

<blockquote>
<b>Compatibility Information:</b>
<ul>
  <li>UTM's Apple Virtualization NAT Network and Host Only modes require macOS 26 or later.</li>
  <li>Older supported macOS versions may use the QEMU backend.</li>
  <li>Both virtual machines must use the same shared network configuration.</li>
</ul>
</blockquote>

<p>For detailed instructions, see <a href="docs/05-network-configuration.md"><b>Network Configuration</b></a>.</p>

<hr>

<h2>🧪 Connectivity Testing</h2>

<p>After configuring both virtual machines, verify whether they can communicate.</p>

<h3>Step 01 — Check the Kali Linux IP Address</h3>

<p>Open the Kali Linux terminal and execute:</p>

```bash
ip -br addr
```

<h3>Step 02 — Check the Ubuntu Server IP Address</h3>

<p>Open the Ubuntu Server terminal and execute:</p>

```bash
ip -br addr
```

<h3>Step 03 — Test Kali Linux to Ubuntu Server</h3>

<p>From Kali Linux, run:</p>

```bash
ping -c 4 <UBUNTU_SERVER_IP>
```

<h3>Step 04 — Test Ubuntu Server to Kali Linux</h3>

<p>From Ubuntu Server, run:</p>

```bash
ping -c 4 <KALI_LINUX_IP>
```

<p><b>Replace the placeholders with the actual IP addresses assigned to your virtual machines.</b></p>

<h3>Expected Result</h3>

<p>If the network is configured correctly and ICMP traffic is permitted, both machines should receive replies from each other.</p>

<p><b>Example of successful connectivity:</b></p>

```text
4 packets transmitted, 4 received, 0% packet loss
```

<p><b>A successful ping demonstrates basic network connectivity between the two Linux virtual machines.</b></p>

<p>For additional instructions, see <a href="docs/06-connectivity-testing.md">Connectivity Testing</a>.</p>

<hr>

<h2>📸 Screenshots & Lab Results</h2>

<p>Screenshots will document the actual installation and configuration process.</p>

<pre><code>screenshots/
│
├── utm/
│   └── virtual-machine-configuration.png
│
├── kali-linux/
│   └── kali-installation.png
│
├── ubuntu-server/
│   └── ubuntu-installation.png
│
└── network-testing/
    ├── kali-ip-configuration.png
    ├── ubuntu-ip-configuration.png
    └── connectivity-test.png</code></pre>

<p><b>All screenshots should be captured from the actual virtual machines used in this project.</b></p>

<p>The final lab results should demonstrate:</p>

<ul>
  <li>Successful Kali Linux installation.</li>
  <li>Successful Ubuntu Server installation.</li>
  <li>Correct virtual network configuration.</li>
  <li>Valid IP addresses on both machines.</li>
  <li>Successful two-way connectivity testing.</li>
</ul>

<hr>

<h2>🔧 Troubleshooting</h2>

<p>Below are some common problems you may encounter during the lab.</p>

<table>
  <thead>
    <tr>
      <th align="left">Problem</th>
      <th align="left">Possible Solution</th>
    </tr>
  </thead>
  <tbody>
    <tr><td>VM cannot access the network</td><td>Verify the UTM network mode and adapter settings.</td></tr>
    <tr><td>VMs cannot communicate</td><td>Confirm both machines use the same virtual network.</td></tr>
    <tr><td>Ping fails</td><td>Check IP addresses, subnet configuration, and firewall rules.</td></tr>
    <tr><td>No IP address assigned</td><td>Verify DHCP availability or configure static addressing.</td></tr>
    <tr><td>Installation fails</td><td>Verify the ARM64 image and VM configuration.</td></tr>
    <tr><td>VM boots to a blank screen</td><td>Review UTM display and Kali installation instructions.</td></tr>
    <tr><td>SSH connection fails</td><td>Check the SSH service and server firewall configuration.</td></tr>
  </tbody>
</table>

<p>For more detailed solutions, visit the <a href="docs/07-troubleshooting.md"><b>Troubleshooting Guide</b></a>.</p>

<hr>

<h2 id="references">📚 Official References & Resources</h2>

<p>This project uses official documentation from the developers of the software used in this lab.</p>

<h3>🖥️ UTM — Virtualization</h3>

<ul>
  <li><a href="https://mac.getutm.app/">UTM Official Website</a></li>
  <li><a href="https://docs.getutm.app/">UTM Official Documentation</a></li>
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
  <li><a href="https://ubuntu.com/server/docs/explanation/networking/">Ubuntu Server Networking Documentation</a></li>
  <li><a href="https://netplan.readthedocs.io/en/stable/">Netplan Documentation</a></li>
</ul>

<blockquote>
<b>Note:</b> Always consult official documentation for the latest installation procedures, compatibility requirements, and configuration changes.
</blockquote>

<hr>

<h2>🔐 Security & Disclaimer</h2>

<p>This project is intended strictly for educational purposes and authorized laboratory environments.</p>

<p>All networking exercises should be performed on virtual machines and networks that you own or have permission to use.</p>

<p>Kali Linux is included for learning networking and cybersecurity fundamentals in a controlled environment.</p>

<p>This repository is an independent educational project and is not affiliated with or officially endorsed by Apple, UTM, Kali Linux, or Ubuntu.</p>

<hr>

<h2>🤝 Contributions</h2>

<p>Contributions, suggestions, documentation improvements, and corrections are welcome!</p>

<p><b>If you would like to contribute:</b></p>

<ol>
  <li>Fork this repository.</li>
  <li>Create a new branch for your changes.</li>
  <li>Make your improvements.</li>
  <li>Commit your changes.</li>
  <li>Submit a pull request.</li>
</ol>

<p>See <a href="CONTRIBUTING.md"><b>CONTRIBUTING.md</b></a> for additional guidelines.</p>

<hr>

<h2>⭐ Support This Project</h2>

<p>If you find this repository helpful:</p>

<ul>
  <li>⭐ <b>Star the repository.</b></li>
  <li>🍴 <b>Fork it and experiment with your own virtual lab.</b></li>
  <li>📢 <b>Share it with other Linux and networking learners.</b></li>
  <li>🤝 <b>Contribute improvements and documentation.</b></li>
</ul>

<hr>

<p align="center">
  <b>Learn Linux. Understand Networking. Build Your Own Lab.</b>
  <br><br>
  Made with ❤️ for the Apple Silicon community.
</p>

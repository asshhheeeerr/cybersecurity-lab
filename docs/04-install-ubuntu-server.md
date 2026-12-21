
# 04 — Installing Ubuntu Server on UTM

## 🎯 Objective

This guide explains how to create and install an Ubuntu Server ARM64 virtual machine using UTM on an Apple Silicon Mac.

Ubuntu Server will act as the second machine in our Linux networking laboratory.

## 📥 1. Download Ubuntu Server

1. Visit https://ubuntu.com/download/server/arm
2. Locate the Ubuntu Server ARM64 download.
3. Download the installation ISO.
4. Save it in your Linux lab folder.

Important: Choose ARM64 / AArch64 rather than AMD64 / x86_64.

## 🖥️ 2. Create a New Virtual Machine

1. Open UTM.
2. Click the + button.
3. Select Virtualize.
4. Select Linux.
5. Choose to boot from an ISO image.
6. Browse and select your Ubuntu Server ARM64 ISO.
7. Continue to hardware configuration.

The exact interface may vary depending on your UTM version.

## ⚙️ 3. Configure Virtual Machine Resources

Suggested starting configuration:

| Component | Suggested Allocation |
|---|---|
| Architecture | ARM64 / AArch64 |
| CPU Cores | 2 |
| RAM | 2048–4096 MB |
| Storage | 20 GB |
| Boot Image | Ubuntu Server ARM64 ISO |

Adjust these resources according to your Mac's available memory and storage.

## 💾 4. Configure Storage

1. Create a virtual drive.
2. Allocate sufficient storage.
3. Save the virtual machine configuration.

## 🌐 5. Configure Networking

For initial installation, use a supported network configuration that provides internet access if required.

The final shared network configuration will be covered separately:

[05 — Network Configuration](05-network-configuration.md)

Both virtual machines will need to use a compatible and reachable network configuration.

## 🚀 6. Install Ubuntu Server

1. Start the Ubuntu Server virtual machine.
2. Wait for the installer to load.
3. Select your language.
4. Configure your keyboard layout.
5. Select the Ubuntu Server installation option.
6. Configure the network using the available installer options.
7. Configure storage and review the proposed disk layout.
8. Set your hostname.
9. Create your username and password.
10. Review the installation summary.
11. Start the installation.
12. Wait for the installation to finish.
13. Reboot when prompted.

Follow the installation prompts carefully.

## 🔑 7. First Login

After installation:

1. Start the Ubuntu Server virtual machine.
2. Log in using the account you created.
3. Check the operating system information:

```bash
uname -m
```

Expected architecture:

```text
aarch64
```

Check the Ubuntu release:

```bash
lsb_release -a
```

## 🔄 8. Update Ubuntu Server

If internet connectivity is available, execute:

```bash
sudo apt update
```

Then:

```bash
sudo apt upgrade
```

Review package changes before confirming the upgrade.

## 📡 9. Check Network Interfaces

Run:

```bash
ip -br addr
```

This displays the available network interfaces and their assigned IP addresses.

Record the actual IP address for later connectivity testing.

Do not assume the example IP addresses in the main README are already assigned.

## 📸 10. Screenshot Evidence

Capture screenshots from your actual virtual machine.

Suggested folder:

```text
screenshots/
└── ubuntu-server/
    ├── ubuntu-vm-configuration.png
    ├── ubuntu-installation.png
    └── ubuntu-terminal.png
```

## ✅ 11. Installation Checklist

- [ ] Ubuntu Server ARM64 ISO downloaded.
- [ ] UTM virtual machine created.
- [ ] CPU and RAM configured.
- [ ] Virtual storage created.
- [ ] Ubuntu Server installation completed.
- [ ] First login successful.
- [ ] ARM64 architecture verified.
- [ ] Network interface checked.
- [ ] Screenshot evidence captured.

## ➡️ Next Step

Continue to:

[05 — Network Configuration](05-network-configuration.md)

---

**Project:** macOS Linux Networking Lab


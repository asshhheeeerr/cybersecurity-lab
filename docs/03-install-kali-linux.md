
# 03 — Installing Kali Linux on UTM

## 🎯 Objective

This guide explains how to create and install a Kali Linux ARM64 virtual machine using UTM on an Apple Silicon Mac.

## 📥 1. Download Kali Linux

1. Visit https://www.kali.org/get-kali/
2. Find the ARM64 installation images.
3. Select an appropriate ARM64 installer image.
4. Download the image.
5. Keep the downloaded file in your Linux lab folder.

Important: Select ARM64 / AArch64, not AMD64 / x86_64.

## 🖥️ 2. Create a New Virtual Machine

1. Open UTM.
2. Click the + button.
3. Select Virtualize.
4. Select Linux.
5. Choose the option to boot from an ISO image.
6. Browse and select your downloaded Kali ARM64 ISO.
7. Continue to the hardware configuration.

The exact options may vary with your UTM version.

## ⚙️ 3. Configure Virtual Machine Resources

Suggested starting configuration:

| Component | Suggested Allocation |
|---|---|
| Architecture | ARM64 / AArch64 |
| CPU Cores | 2 |
| RAM | 4096 MB |
| Storage | 30 GB |
| Boot Image | Kali Linux ARM64 ISO |

These are starting recommendations, not mandatory requirements. Adjust them according to your Mac's available resources.

## 💾 4. Configure Storage

1. Create a virtual drive when prompted.
2. Allocate sufficient storage.
3. Use the default supported drive configuration unless you have a specific requirement.
4. Save the virtual machine.

## 🌐 5. Configure Networking

For the initial installation, use a supported UTM network configuration that provides internet access if required.

You can configure the final shared laboratory network later in:

[05 — Network Configuration](05-network-configuration.md)

Do not assume that the default adapter configuration provides the final VM-to-VM network.

## 🚀 6. Install Kali Linux

1. Select the Kali virtual machine in UTM.
2. Click Play.
3. Wait for the installer to load.
4. Select Graphical Install if available.
5. Choose your language.
6. Select your location and keyboard layout.
7. Configure your hostname and user account.
8. Follow the partitioning instructions.
9. Review the installation summary.
10. Start the installation.
11. Wait for installation to finish.
12. Restart the virtual machine when prompted.

Follow the installer prompts carefully.

## 🔑 7. First Login

After installation:

1. Start the Kali virtual machine.
2. Log in using the account created during installation.
3. Open the terminal.

Run:

```bash
uname -m
```

Expected architecture:

```text
aarch64
```

This confirms the guest is running an ARM64 architecture kernel.

## 🔄 8. Update Kali Linux

If internet access is configured, open the terminal and run:

```bash
sudo apt update
```

Review the output and resolve any repository or connectivity errors before proceeding.

## 📸 9. Screenshot Evidence

Capture screenshots of your actual installation.

Suggested folder:

```text
screenshots/
└── kali-linux/
    ├── kali-vm-configuration.png
    ├── kali-installation.png
    └── kali-terminal.png
```

## ✅ 10. Installation Checklist

- [ ] Kali ARM64 image downloaded.
- [ ] UTM virtual machine created.
- [ ] CPU and RAM configured.
- [ ] Virtual storage created.
- [ ] Kali Linux installation completed.
- [ ] First login successful.
- [ ] ARM64 architecture verified.
- [ ] Screenshot evidence captured.

## ➡️ Next Step

Continue to:

[04 — Install Ubuntu Server](04-install-ubuntu-server.md)

---

**Project:** macOS Linux Networking Lab


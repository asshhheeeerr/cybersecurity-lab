
# 02 — Installing UTM on macOS

## 🎯 Objective

This guide explains how to download, install, and prepare UTM for running Kali Linux and Ubuntu Server virtual machines on an Apple Silicon Mac.

## 🖥️ 1. What is UTM?

UTM is a virtualization application for macOS that allows users to run different operating systems inside virtual machines.

It supports Apple's Virtualization framework and QEMU.

Official website: https://mac.getutm.app/

Documentation: https://docs.getutm.app/

## 📥 2. Download UTM

1. Open https://mac.getutm.app/
2. Select the download option.
3. Download the macOS version.
4. Wait for the download to finish.

You can also obtain UTM through the Mac App Store.

## 🛠️ 3. Install UTM

1. Locate the downloaded UTM installer.
2. Open the downloaded file.
3. Follow the installation instructions.
4. Move UTM into the Applications folder if required.
5. Open UTM from Applications.

If macOS asks for confirmation, verify that you downloaded UTM from its official source before allowing it to open.

## 🚀 4. Launch UTM

After installation:

1. Open UTM.
2. Wait for the application to load.
3. Familiarize yourself with the main interface.
4. Locate the option to create a new virtual machine.

Do not create the Linux virtual machines yet. That will be covered in the next guides.

## ⚙️ 5. Understand the Virtualization Options

UTM supports two main virtualization approaches.

### Apple Virtualization

- Uses Apple's native virtualization framework.
- Supports compatible guest operating systems.
- Provides native virtualization on Apple Silicon.

### QEMU

- Provides emulation and virtualization options.
- Supports additional machine configurations.
- Can be useful when a guest configuration is not supported by Apple's Virtualization framework.

For this laboratory, use ARM64 guest operating systems and select a compatible virtualization configuration.

## 📸 6. Screenshot Evidence

Save a screenshot of the actual UTM application after installation.

Suggested location:

```text
screenshots/
└── utm/
    └── utm-installed.png
```

Only add the screenshot after capturing it from your own Mac.

## ✅ 7. Installation Checklist

- [ ] UTM downloaded from the official website or Mac App Store.
- [ ] UTM successfully installed.
- [ ] UTM opens without errors.
- [ ] UTM main interface is visible.
- [ ] Screenshot captured.

## ➡️ Next Step

Continue to:

[03 — Install Kali Linux](03-install-kali-linux.md)

---

**Project:** macOS Linux Networking Lab


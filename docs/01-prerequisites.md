
# 01 — Prerequisites

## 🎯 Objective

Before creating the Linux virtual machines, prepare your Apple Silicon Mac and download the required software.

This guide covers the requirements for building the macOS Linux Networking Lab.

## 💻 1. Host System Requirements

You will need:

| Component | Requirement |
|---|---|
| Computer | Apple Silicon Mac |
| Processor | M1, M2, M3, M4 or compatible newer Apple Silicon |
| Operating System | Compatible macOS version |
| RAM | 8 GB minimum recommended |
| Preferred RAM | 16 GB or more |
| Free Storage | 40 GB or more recommended |
| Internet | Required for downloads and updates |

Actual resource requirements depend on the number of running VMs and their allocated resources.

## 📥 2. Required Software

Download the following software from official websites.

### UTM

UTM is the virtualization application used to run Linux virtual machines on macOS.

Download: https://mac.getutm.app/

### Kali Linux ARM64

Kali Linux will be used for Linux and cybersecurity learning.

Download: https://www.kali.org/get-kali/

Choose an ARM64-compatible image.

### Ubuntu Server ARM64

Ubuntu Server will be used for server administration and networking exercises.

Download: https://ubuntu.com/download/server/arm

Choose an ARM64-compatible image.

## 🏗️ 3. Architecture Compatibility

Apple Silicon Macs use ARM64 architecture.

Before downloading operating systems, verify that the selected installation images support ARM64 / AArch64.

Avoid downloading AMD64 / x86_64 images for this native ARM64 lab.

## 💾 4. Storage Preparation

Create a folder on your Mac to organize the downloaded files.

Suggested structure:

```text
Linux-Networking-Lab/
│
├── Downloads/
│   ├── kali-linux/
│   └── ubuntu-server/
│
└── Screenshots/
    ├── utm/
    ├── kali-linux/
    ├── ubuntu-server/
    └── network-testing/
```

Make sure sufficient free storage is available before creating virtual machines.

## 🔐 5. Security Preparation

- Download software only from official websites.
- Verify downloaded images using official checksums where available.
- Never share passwords or private keys.
- Keep your host operating system updated.
- Use an isolated laboratory network for experiments.

## ✅ 6. Prerequisites Checklist

Before proceeding, verify that:

- [ ] You have an Apple Silicon Mac.
- [ ] UTM has been downloaded.
- [ ] Kali Linux ARM64 image has been downloaded.
- [ ] Ubuntu Server ARM64 image has been downloaded.
- [ ] You have sufficient free storage.
- [ ] You have an internet connection.

## ➡️ Next Step

Once these requirements are satisfied, continue to:

[02 — Install UTM](02-install-utm.md)

---

**Project:** macOS Linux Networking Lab


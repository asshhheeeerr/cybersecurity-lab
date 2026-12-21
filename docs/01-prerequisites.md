01 — Prerequisites
Introduction

Before creating the virtual machines, prepare your Apple Silicon Mac and download the required software.

This project uses ARM64 virtual machines because Apple Silicon processors use the ARM architecture.

1. Check Your Mac Architecture

Click:

Apple Menu → About This Mac

Verify that your processor is an Apple M1, M2, M3, or M4 chip.

You can also check through Terminal:

bash
uname -m


Expected output:

text
arm64


If your output is x86_64, this tutorial is not intended for your machine.

2. Check Available Resources

Open Terminal and execute:

bash
system_profiler SPHardwareDataType


Check your available storage:

bash
df -h /


Recommended host resources:

8 GB RAM minimum.
16 GB RAM preferred.
At least 40 GB of free storage.

The actual resources required depend on your workload and the number of running VMs.

3. Download Required Software

Download the following:

UTM: https://mac.getutm.app/
Kali Linux: https://www.kali.org/get-kali/
Ubuntu Server ARM64: https://ubuntu.com/download/server/arm

Select ARM64 or AArch64 images.

Do not select AMD64 or x86_64 images for this ARM64 virtualization lab.

4. Prepare Your Downloads

Create a folder on your Mac:

bash
mkdir -p ~/Virtual-Lab/ISO


Move the downloaded installation images into this directory.

Your directory should look similar to:

text
Virtual-Lab/
└── ISO/
    ├── kali-linux-arm64.iso
    └── ubuntu-server-arm64.iso


The filenames above are examples. Keep the actual downloaded filenames.

5. Final Checklist
Apple Silicon Mac verified.
ARM64 architecture confirmed.
UTM downloaded.
Kali Linux ARM64 image downloaded.
Ubuntu Server ARM64 image downloaded.
Sufficient memory and storage available.

You are now ready to install UTM and create your virtual machines.

Next: 02 — Install UTM

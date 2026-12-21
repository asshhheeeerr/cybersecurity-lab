
# 07 — Troubleshooting Guide

## 🎯 Objective

This guide explains how to identify and troubleshoot common problems when running Kali Linux and Ubuntu Server virtual machines using UTM.

## 1. UTM Virtual Machine Will Not Start

### Possible Causes

- Incorrect virtual machine configuration.
- Insufficient available RAM.
- Corrupted installation image.
- Unsupported virtualization configuration.
- Insufficient storage.

### Things to Check

1. Verify that your Mac has sufficient available memory.
2. Check the VM's CPU and RAM allocation.
3. Confirm that the operating system image is ARM64-compatible.
4. Check available storage.
5. Review any error message displayed by UTM.

## 2. Linux Installation Fails

### Possible Causes

- Incorrect ISO architecture.
- Incomplete download.
- Corrupted installation image.
- Incorrect virtual machine configuration.

### Things to Check

1. Verify that the ISO is ARM64 / AArch64.
2. Download the image again from the official source if necessary.
3. Verify its checksum against the official published checksum.
4. Check the UTM virtual machine configuration.
5. Restart the installation if required.

## 3. Virtual Machine Has No IP Address

### Check the Network Interface

Run:

```bash
ip -br addr
```

Check whether the network interface is present and active.

### Check Network Configuration

Run:

```bash
ip link
```

If the interface is down, investigate why before changing its state.

### Possible Causes

- Network adapter disabled in UTM.
- DHCP unavailable.
- Incorrect network configuration.
- Network service problems.

## 4. Kali Linux Cannot Communicate with Ubuntu

### Things to Check

1. Verify that both VMs are running.
2. Check their UTM network adapter configurations.
3. Confirm that both VMs are connected to the same reachable virtual network.
4. Compare their IP addresses and subnet masks.
5. Check the routing tables.
6. Review firewall rules.

Useful command:

```bash
ip route
```

## 5. Ping Is Not Working

### Possible Causes

- Incorrect destination IP address.
- Network configuration mismatch.
- Firewall restrictions.
- ICMP traffic blocked.
- Missing network routes.

### Things to Check

Verify the destination address:

```bash
ip -br addr
```

Check routes:

```bash
ip route
```

Test again using the actual destination IP:

```bash
ping -c 4 <DESTINATION_IP>
```

Remember that a failed ping alone does not prove that every form of network communication is unavailable.

## 6. Internet Is Not Working Inside a VM

### Possible Causes

- Incorrect UTM network mode.
- DHCP failure.
- DNS configuration problem.
- Host internet connectivity issue.

### Things to Check

Check the IP configuration:

```bash
ip -br addr
```

Check routing:

```bash
ip route
```

Check DNS configuration:

```bash
resolvectl status
```

Check whether an external IP address is reachable:

```bash
ping -c 4 1.1.1.1
```

If an external IP responds but domain names do not resolve, investigate DNS configuration.

## 7. SSH Connection Is Not Working

### On Ubuntu Server

Check SSH service status:

```bash
sudo systemctl status ssh
```

If the SSH server package is not installed and SSH is required, install it:

```bash
sudo apt install openssh-server
```

Enable and start the service:

```bash
sudo systemctl enable --now ssh
```

Check whether SSH is listening:

```bash
sudo ss -tlnp
```

Only enable SSH when needed and use appropriate authentication and firewall settings.

## 8. Low Virtual Machine Performance

### Possible Causes

- Insufficient host RAM.
- Too many allocated CPU cores.
- Limited available storage.
- Multiple resource-intensive applications running.

### Things to Check

1. Review VM resource allocation.
2. Close unnecessary applications on macOS.
3. Check available host storage.
4. Avoid allocating more RAM than your Mac can comfortably provide.

## 9. General Troubleshooting Checklist

- [ ] UTM opens correctly.
- [ ] Both virtual machines start.
- [ ] Both operating systems boot successfully.
- [ ] Both network adapters are enabled.
- [ ] Both machines have valid IP addresses.
- [ ] Both machines use a compatible virtual network.
- [ ] Network routes have been checked.
- [ ] Firewall settings have been reviewed.
- [ ] Connectivity tests have been performed.

## 10. Reporting a Problem

When documenting a problem, include:

- Operating system and version.
- UTM version.
- Virtualization backend.
- Network mode.
- Relevant error message.
- Commands executed.
- Actual command output.
- Steps taken to investigate the issue.

Never publish passwords, private keys, or sensitive information.

## 📸 Screenshot Evidence

Suggested screenshot structure:

```text
screenshots/
└── troubleshooting/
    ├── vm-error.png
    ├── network-interface-check.png
    └── troubleshooting-results.png
```

Only include screenshots of actual issues and solutions encountered during your lab work.

## 🏁 Conclusion

Troubleshooting is an important part of learning Linux administration and networking.

By understanding virtual machine configuration, IP addressing, routing, DNS, and firewall behavior, you can systematically investigate problems in your laboratory.

---

**Project:** macOS Linux Networking Lab


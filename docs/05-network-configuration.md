
# 05 — Network Configuration

## 🎯 Objective

Configure Kali Linux and Ubuntu Server to communicate through a compatible virtual network using UTM.

This guide covers network adapter configuration, IP address verification, and basic network troubleshooting.

## 🌐 1. Understand UTM Networking

UTM supports different networking modes depending on the virtualization backend.

### Apple Virtualization

| Mode | Purpose |
|---|---|
| Shared Network | Shares a network with the host. Suitable for basic connectivity. |
| NAT Network | Allows VMs in the same UTM app to communicate and access the internet. Requires macOS 26 or later. |
| Host Only | Allows VMs in the same UTM app to communicate without internet access. Requires macOS 26 or later. |
| Bridged | Connects the VM to a physical network interface. Intended for advanced configurations. |

### QEMU

| Mode | Purpose |
|---|---|
| Emulated VLAN | Creates a separate virtual network for a VM. Different VMs normally have separate VLANs. |
| Shared Network | Shares the host network through NAT. |
| Host Only | Provides an isolated network configuration. |
| Bridged | Connects the VM to a physical network interface. |

**Important:** Do not select Emulated VLAN independently on both VMs and assume they will communicate. Each VM normally gets its own virtual network.

For official details:

- [UTM Apple Virtualization Networking](https://docs.getutm.app/settings-apple/devices/network/)
- [UTM QEMU Networking](https://docs.getutm.app/settings-qemu/devices/network/network/)

## 🖥️ 2. Check Both Virtual Machines

Before changing network settings:

1. Open UTM.
2. Shut down Kali Linux.
3. Shut down Ubuntu Server.
4. Locate both virtual machines in the UTM library.
5. Check which virtualization backend each VM uses.

Keep a note of whether each VM uses Apple Virtualization or QEMU.

## ⚙️ 3. Configure the Network Adapters

Both machines must be connected to a network that allows communication between them.

### If Both VMs Use Apple Virtualization

For a basic shared network:

1. Select the Kali VM.
2. Open its settings.
3. Open Network.
4. Check that a network device is enabled.
5. Select Shared Network.
6. Save the settings.
7. Repeat the same configuration for Ubuntu Server.

On macOS 26 or later, NAT Network is another option designed to connect VMs within the same UTM application.

Host Only is an alternative when internet access is not required.

### If Both VMs Use QEMU

1. Select the Kali VM.
2. Open its settings.
3. Open Network.
4. Choose a shared networking configuration.
5. Save the settings.
6. Repeat the configuration for Ubuntu Server.

Do not use separate Emulated VLAN configurations if your objective is direct communication between these VMs.

If using Host Only, ensure both VMs are assigned to the same host network.

### Important

The exact options depend on your UTM version and macOS version.

Do not mix networking configurations without understanding how the selected backend handles virtual networks.

## 🚀 4. Start Both Virtual Machines

1. Save the settings for both VMs.
2. Start Kali Linux.
3. Start Ubuntu Server.
4. Log in to both operating systems.
5. Open a terminal in each machine.

## 📡 5. Check Kali Linux Network Configuration

In Kali Linux, run:

```bash
ip -br addr
```

To display routing information:

```bash
ip route
```

Record the actual IPv4 address assigned to the network interface.

## 📡 6. Check Ubuntu Server Network Configuration

In Ubuntu Server, run:

```bash
ip -br addr
```

Then:

```bash
ip route
```

Record its actual IPv4 address.

## 🔍 7. Compare the IP Addresses

Check the following:

- Both machines have an active network interface.
- Both machines have valid IPv4 addresses.
- Both machines are connected to the intended virtual network.
- Their IP addresses and subnet masks allow communication.

For example, these are possible addresses on a private lab subnet:

| Machine | Example IP Address |
|---|---|
| Kali Linux | `192.168.10.10/24` |
| Ubuntu Server | `192.168.10.20/24` |

These are examples only. Your actual addresses may be different.

Do not assign these static addresses until the network subnet and DHCP configuration have been checked.

## 🧪 8. Prepare for Connectivity Testing

Once both machines have valid addresses, continue to:

[06 — Connectivity Testing](06-connectivity-testing.md)

That guide will cover testing communication in both directions.

## 🛠️ 9. Troubleshooting

| Problem | What to Check |
|---|---|
| No IP address | Check network adapter and DHCP availability. |
| Different subnets | Verify the selected network and IP configuration. |
| VMs cannot communicate | Check that both VMs share the same reachable network. |
| Internet unavailable | Check whether the selected network mode provides internet access. |
| Ping fails | Check firewall rules, routes, addresses and subnet masks. |
| Network adapter missing | Check UTM VM hardware settings. |

## 📸 10. Screenshot Evidence

Capture actual screenshots of:

- Kali network adapter settings in UTM.
- Ubuntu network adapter settings in UTM.
- Kali terminal showing its IP address.
- Ubuntu terminal showing its IP address.

Suggested folder:

```text
screenshots/
└── network-testing/
    ├── kali-network-settings.png
    ├── ubuntu-network-settings.png
    ├── kali-ip-configuration.png
    └── ubuntu-ip-configuration.png
```

Only include screenshots after completing the corresponding configuration.

## ✅ 11. Network Configuration Checklist

- [ ] Both virtual machines use compatible networking backends.
- [ ] Both network adapters are enabled.
- [ ] Both VMs use the same reachable virtual network.
- [ ] Kali has a valid IP address.
- [ ] Ubuntu has a valid IP address.
- [ ] Network configuration has been recorded.
- [ ] Screenshots have been captured.

## ➡️ Next Step

Continue to:

[06 — Connectivity Testing](06-connectivity-testing.md)

---

**Project:** macOS Linux Networking Lab


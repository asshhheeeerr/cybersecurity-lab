
# 06 — Connectivity Testing

## 🎯 Objective

This guide demonstrates how to test network connectivity between Kali Linux and Ubuntu Server running as virtual machines in UTM on an Apple Silicon Mac.

The objective is to verify communication between both Linux machines using IP addressing and the `ping` utility.

## 📋 1. Prerequisites

Before performing connectivity tests, ensure that:

- Kali Linux is installed and running.
- Ubuntu Server is installed and running.
- Both virtual machines are connected to the intended virtual network.
- Both machines have valid IP addresses.
- Network adapters are enabled.

Refer to:

[05 — Network Configuration](05-network-configuration.md)

## 🐉 2. Check Kali Linux IP Address

Open the Kali Linux terminal and execute:

```bash
ip -br addr
```

Example output:

```text
lo       UNKNOWN   127.0.0.1/8
enp0s1   UP        192.168.10.10/24
```

Record the actual IPv4 address assigned to the active network interface.

The address above is an example only.

## 🟠 3. Check Ubuntu Server IP Address

Open the Ubuntu Server terminal and execute:

```bash
ip -br addr
```

Example output:

```text
lo       UNKNOWN   127.0.0.1/8
enp0s1   UP        192.168.10.20/24
```

Record the actual IPv4 address assigned to Ubuntu Server.

The address above is an example only.

## 🔍 4. Check Network Routes

On Kali Linux:

```bash
ip route
```

On Ubuntu Server:

```bash
ip route
```

These commands display the routing information used by each machine.

## 📡 5. Test Kali Linux to Ubuntu Server

From the Kali Linux terminal, execute:

```bash
ping -c 4 <UBUNTU_SERVER_IP>
```

Replace the placeholder with the actual Ubuntu Server IP address.

Example:

```bash
ping -c 4 192.168.10.20
```

### Expected Result

A successful ping test may display:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This indicates that all four ICMP echo requests received replies.

## 📡 6. Test Ubuntu Server to Kali Linux

From the Ubuntu Server terminal, execute:

```bash
ping -c 4 <KALI_LINUX_IP>
```

Replace the placeholder with the actual Kali Linux IP address.

Example:

```bash
ping -c 4 192.168.10.10
```

### Expected Result

A successful ping test may display:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This indicates successful communication in the opposite direction.

## 📊 7. Actual Lab Results

Both virtual machines were successfully tested for basic network connectivity.

| Test | Result |
|---|---|
| Kali Linux installation | Successful |
| Ubuntu Server installation | Successful |
| Kali Linux IP configuration | Verified |
| Ubuntu Server IP configuration | Verified |
| Kali to Ubuntu communication | Successful |
| Ubuntu to Kali communication | Successful |
| Two-way connectivity | Successful |

### Connectivity Test Summary

The laboratory successfully demonstrated basic network communication between Kali Linux and Ubuntu Server.

The following tests were completed:

- Kali Linux successfully communicated with Ubuntu Server.
- Ubuntu Server successfully communicated with Kali Linux.
- Both machines received replies during ping testing.
- Two-way network connectivity was verified.

## 📸 8. Screenshots and Evidence

Screenshots should be captured from the actual virtual machines to demonstrate the completed tests.

Suggested directory structure:

```text
screenshots/
└── network-testing/
    ├── kali-ip-configuration.png
    ├── ubuntu-ip-configuration.png
    ├── kali-to-ubuntu-ping.png
    └── ubuntu-to-kali-ping.png
```

Each screenshot should demonstrate the corresponding command and its actual output.

Only include screenshots captured from your own laboratory environment.

## 🛠️ 9. Troubleshooting

| Problem | Possible Solution |
|---|---|
| No IP address | Check network adapter and DHCP configuration. |
| Destination unreachable | Review network routes and subnet configuration. |
| Request timeout | Check connectivity and firewall settings. |
| One-way communication | Review network and firewall settings on both machines. |
| Incorrect IP address | Verify the active network interface. |

Useful diagnostic commands:

```bash
ip -br addr
```

```bash
ip route
```

```bash
ping -c 4 <DESTINATION_IP>
```

A failed ping does not necessarily mean all network communication is unavailable. ICMP traffic may be restricted independently.

## 🏁 10. Conclusion

The connectivity testing stage demonstrated successful two-way communication between Kali Linux and Ubuntu Server.

Both virtual machines were able to exchange ICMP echo requests and receive replies.

This practical exercise helped demonstrate:

- Linux network interface identification.
- IPv4 addressing.
- Basic network routing.
- ICMP connectivity testing.
- Virtual machine networking.
- Basic network troubleshooting.

The successful tests provide evidence of basic network connectivity within the virtual laboratory.

## ➡️ Next Step

Continue to:

[07 — Troubleshooting](07-troubleshooting.md)

---

**Project:** macOS Linux Networking Lab

**Environment:** UTM on Apple Silicon

**Virtual Machines:** Kali Linux ARM64 and Ubuntu Server ARM64


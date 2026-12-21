
# 06 — Connectivity Testing

## 🎯 Objective

This guide explains how to test network connectivity between Kali Linux and Ubuntu Server running as virtual machines in UTM.

The goal is to verify basic communication using IP addresses and the ping utility.

## 📋 1. Prerequisites

Before starting, make sure:

- Kali Linux is installed.
- Ubuntu Server is installed.
- Both virtual machines are running.
- Both VMs are connected to the same reachable virtual network.
- Both machines have valid IP addresses.

Refer to:

[05 — Network Configuration](05-network-configuration.md)

## 🐉 2. Find the Kali Linux IP Address

Open the Kali Linux terminal.

Execute:

```bash
ip -br addr
```

Example output:

```text
lo       UNKNOWN   127.0.0.1/8
enp0s1   UP        192.168.10.10/24
```

Record the actual IPv4 address of your active network interface.

The address above is only an example.

## 🟠 3. Find the Ubuntu Server IP Address

Open the Ubuntu Server terminal.

Execute:

```bash
ip -br addr
```

Example output:

```text
lo       UNKNOWN   127.0.0.1/8
enp0s1   UP        192.168.10.20/24
```

Record the actual IPv4 address.

The address above is only an example.

## 🔍 4. Check Network Routes

On Kali Linux:

```bash
ip route
```

On Ubuntu Server:

```bash
ip route
```

Review the routing information to understand how each machine reaches other networks.

## 📡 5. Test Kali Linux to Ubuntu Server

From the Kali Linux terminal, execute:

```bash
ping -c 4 <UBUNTU_SERVER_IP>
```

Replace the placeholder with Ubuntu Server's actual IP address.

Example:

```bash
ping -c 4 192.168.10.20
```

## 📡 6. Test Ubuntu Server to Kali Linux

From the Ubuntu Server terminal, execute:

```bash
ping -c 4 <KALI_LINUX_IP>
```

Replace the placeholder with Kali Linux's actual IP address.

Example:

```bash
ping -c 4 192.168.10.10
```

## ✅ 7. Understand the Results

A successful test may display:

```text
4 packets transmitted, 4 received, 0% packet loss
```

This indicates that all four ICMP echo requests received replies.

A failed test may display:

```text
4 packets transmitted, 0 received, 100% packet loss
```

This means no replies were received. It does not automatically mean the machines are disconnected.

Possible causes include:

- Incorrect IP addresses.
- Different or incompatible network configurations.
- Incorrect subnet configuration.
- Firewall restrictions.
- ICMP traffic being blocked.
- Missing or incorrect routes.

## 🛠️ 8. Basic Troubleshooting

| Problem | What to Check |
|---|---|
| No IP address | Check the network adapter and DHCP configuration. |
| Destination unreachable | Check network routes and subnet configuration. |
| Request timeout | Check connectivity and firewall settings. |
| One-way communication | Check both machines' firewall and network settings. |
| Ping works only sometimes | Investigate network stability and VM configuration. |

## 📊 9. Record Your Actual Results

Use this table after performing the tests.

| Test | Result |
|---|---|
| Kali IP address | Not recorded yet |
| Ubuntu IP address | Not recorded yet |
| Kali to Ubuntu | Not tested yet |
| Ubuntu to Kali | Not tested yet |

Update this table with your actual observations.

## 📸 10. Screenshot Evidence

Capture screenshots of the actual test results.

Suggested folder:

```text
screenshots/
└── network-testing/
    ├── kali-ip-address.png
    ├── ubuntu-ip-address.png
    ├── kali-to-ubuntu-ping.png
    └── ubuntu-to-kali-ping.png
```

Do not add example output as proof of successful testing.

## 🏁 11. Completion Criteria

The connectivity testing stage is complete when:

- [ ] Both machines have recorded IP addresses.
- [ ] Network configuration has been checked.
- [ ] Kali-to-Ubuntu connectivity has been tested.
- [ ] Ubuntu-to-Kali connectivity has been tested.
- [ ] Actual results have been documented.
- [ ] Screenshots have been captured.

## ➡️ Next Step

Continue to:

[07 — Troubleshooting](07-troubleshooting.md)

---

**Project:** macOS Linux Networking Lab

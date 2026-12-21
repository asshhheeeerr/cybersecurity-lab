05 — Configuring the Virtual Network
Introduction

In this chapter, we will configure networking between Kali Linux and Ubuntu Server.

The objective is to allow both virtual machines to communicate through the same virtual network.

1. Understand the Network Topology

Our lab contains:

Machine	Role
macOS	Physical host
Kali Linux	Linux client
Ubuntu Server	Linux server

Both Linux machines will connect to a common UTM virtual network.

2. Choose a Network Mode
Option A — NAT Network

Recommended when using UTM's Apple Virtualization backend on macOS 26 or later.

Benefits:

Allows connected VMs to communicate.
Allows VMs to access the internet through macOS.
Keeps the VMs behind network address translation.
Option B — Host Only

Recommended for an isolated lab.

Benefits:

Allows connected VMs to communicate.
Does not provide internet access.
Keeps the lab separate from external networks.
Compatibility Note

UTM's Apple Virtualization NAT Network and Host Only options require macOS 26 or later.

For older macOS versions, use the QEMU backend and configure a shared Host Only network where supported.

Consult the UTM networking documentation before selecting the backend:

https://docs.getutm.app/settings-apple/devices/network/

https://docs.getutm.app/settings-qemu/devices/network/network/

3. Configure Kali Linux Networking
Shut down Kali Linux.
Open its UTM settings.
Navigate to Devices → Network.
Select the network mode you intend to use.
Save the settings.
4. Configure Ubuntu Server Networking

Repeat the same procedure for Ubuntu Server.

Important: Both VMs must use the same shared network configuration.

For a NAT Network or Host Only network, select the same network entry in both VM configurations.

Do not use separate network instances.

5. Start Both Virtual Machines

Start Ubuntu Server and Kali Linux.

Open a terminal in each machine.

Check the interfaces:

bash
ip -br addr


For a more detailed view:

bash
ip addr show


Identify the active network interface.

6. Verify IP Address Assignment

If the network provides DHCP, both VMs should receive an IP address automatically.

Example:

text
Kali Linux:     192.168.10.10
Ubuntu Server:  192.168.10.20


These are illustrative values only.

Your actual addresses may differ depending on the UTM network.

7. Understand the Subnet

For example:

text
Kali Linux:     192.168.10.10/24
Ubuntu Server:  192.168.10.20/24


Both addresses belong to:

text
192.168.10.0/24


This means both machines are on the same IPv4 subnet.

8. Static IP Configuration (Optional)

If you use a network without DHCP, you may need to configure static addresses.

Before doing this:

Identify the actual network interface.
Determine the network subnet.
Determine which IP addresses are available.
Confirm that the addresses do not conflict with other devices.
Configure both machines using their respective network configuration tools.

Ubuntu Server generally uses Netplan for persistent network configuration.

Kali Linux can use NetworkManager or another installed networking service.

Do not copy the example addresses blindly. Choose addresses appropriate for your actual virtual network.

9. Final Verification

Run the following on both machines:

bash
ip -br addr


Confirm:

Both machines have an active network interface.
Both machines have valid IPv4 addresses.
Both machines use the intended virtual network.
Both machines can reach each other.

Next: 06 — Connectivity Testing

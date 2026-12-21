07 — Troubleshooting

This guide covers common issues when running Kali Linux and Ubuntu Server on UTM with Apple Silicon.

1. Virtual Machine Has No Network Connection

Possible causes:

Network adapter is disabled.
Incorrect UTM network mode.
DHCP is unavailable.
Network interface is not active.

Check:

bash
ip -br addr


Verify that the virtual network adapter is enabled in UTM.

2. Kali Linux Cannot Reach Ubuntu Server

Possible causes:

Both machines are attached to different virtual networks.
IP addresses belong to different subnets.
Firewall blocks ICMP traffic.
One machine has an incorrect network configuration.

Check the addresses:

bash
ip addr


Confirm that both machines are attached to the same UTM network.

3. No IP Address Assigned

Check the interface:

bash
ip -br addr


If the interface does not have an IPv4 address, investigate DHCP availability and the selected UTM network mode.

Host Only configurations may require manual IP configuration depending on the backend and network setup.

4. Ping Fails

Check the destination address:

bash
ip route


Test the network interface and verify the firewall configuration on both guests.

Remember that ICMP traffic can be blocked even when other network services are available.

5. Ubuntu Server Does Not Accept SSH Connections

Check whether SSH is installed:

bash
sudo apt install openssh-server


Check the service:

bash
sudo systemctl status ssh


Check whether the service is listening:

bash
sudo ss -lntp
6. Kali Linux Boots to a Blank Screen

Some Kali and UTM configurations may require a different display or temporary serial-console installation procedure.

Follow the official instructions:

https://www.kali.org/docs/virtualization/install-utm-guest-vm/

7. Virtual Machine Installation Fails

Verify:

Correct ARM64 installer image.
Correct virtualization mode.
Sufficient memory.
Sufficient virtual disk space.
Valid downloaded installation image.
8. Useful Diagnostic Commands
Command	Purpose
uname -m	Check architecture
ip -br addr	Display network interfaces
ip route	Display routing table
ping	Test ICMP connectivity
ss -lntp	Display listening TCP sockets
systemctl status ssh	Check SSH service
sudo apt update	Refresh Ubuntu/Kali package lists
Final Note

When troubleshooting, change one configuration at a time and test again.

This makes it easier to identify the actual cause of a problem.

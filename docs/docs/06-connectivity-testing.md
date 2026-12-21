06 — Testing Connectivity Between Kali Linux and Ubuntu Server
Introduction

Now that both virtual machines are configured, we can test whether they can communicate.

We will use basic Linux networking utilities.

1. Identify the IP Addresses

On Kali Linux:

bash
ip -br addr


On Ubuntu Server:

bash
ip -br addr


Record the active IPv4 addresses.

For this example:

text
Kali Linux:     192.168.10.10
Ubuntu Server:  192.168.10.20


Use your actual IP addresses when running the tests.

2. Test Kali Linux → Ubuntu Server

Open the Kali terminal:

bash
ping -c 4 <UBUNTU_SERVER_IP>


Example:

bash
ping -c 4 192.168.10.20


Expected successful output will contain replies from the Ubuntu Server address.

3. Test Ubuntu Server → Kali Linux

Open the Ubuntu terminal:

bash
ping -c 4 <KALI_LINUX_IP>


Example:

bash
ping -c 4 192.168.10.10


If both tests succeed, basic two-way network communication is working.

4. Understand the Results

A successful ping demonstrates that ICMP traffic can travel between the machines.

If the command reports:

text
0% packet loss


All four test packets received replies.

If packets are lost, investigate:

Network mode.
IP address configuration.
Subnet configuration.
Network interface status.
Firewall rules.

A failed ping does not necessarily mean all network communication is unavailable. ICMP may be blocked by a firewall.

5. Optional: Check SSH Connectivity

If OpenSSH Server is installed and running on Ubuntu Server, test SSH from Kali:

bash
ssh <USERNAME>@<UBUNTU_SERVER_IP>


Example:

bash
ssh labuser@192.168.10.20


Replace the username and IP address with your actual configuration.

You may be asked to verify the server's host key and enter your Ubuntu account password.

Only connect to machines you own or are authorized to administer.

6. Lab Completion Checklist
Both virtual machines start successfully.
Both machines have valid IP addresses.
Both machines use the same virtual network.
Kali can ping Ubuntu Server.
Ubuntu Server can ping Kali.
SSH connectivity tested, if configured.
Expected Outcome

At the end of this lab, you should have two functioning ARM64 Linux virtual machines communicating through a common UTM virtual network.

Congratulations! You have completed the macOS Linux Networking Lab.

Next: 07 — Troubleshooting

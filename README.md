Virtual Machine Lab: Installation & Networking

!Virtualization !OS !Level

📌 About This Project

This repository is a beginner-friendly, hands-on guide to understanding virtualization, installing Virtual Machines (VMs), configuring their network settings, and establishing communication between multiple virtual machines.

The purpose of this project is to provide practical knowledge of virtualization and basic networking through a step-by-step laboratory environment.

🎯 Learning Objectives

By completing this lab, you will learn:

What virtualization and virtual machines are.
How to install Oracle VirtualBox.
How to create and configure virtual machines.
How to install Ubuntu on a virtual machine.
How virtual networking works.
How to connect multiple virtual machines.
How to configure IP addresses.
How to test connectivity between virtual machines.
How to troubleshoot common networking issues.
🛠️ Requirements
A computer running Windows, Linux, or macOS.
Oracle VirtualBox.
Ubuntu ISO image.
At least 8 GB RAM recommended.
Sufficient free disk space.
📚 Lab Structure
Module	Description
01	Introduction to Virtualization
02	Installing VirtualBox
03	Creating a Virtual Machine
04	Installing Ubuntu
05	Configuring VM Networking
06	Connecting Multiple VMs
07	Testing Network Connectivity
08	Troubleshooting
🌐 Network Lab

In this project, we will create two virtual machines and connect them through an isolated virtual network.

Network Configuration
Machine	IP Address
Ubuntu-VM-01	192.168.10.10
Ubuntu-VM-02	192.168.10.20

Both machines will communicate through the same virtual network.

🧪 Practical Testing

After configuring the network, we will test communication between the virtual machines using:

bash
ping 192.168.10.20
📖 Documentation

Follow the tutorials in the docs/ directory in numerical order.

Each tutorial will include explanations, configuration steps, screenshots, and practical commands.

⚠️ Disclaimer

This project is intended for educational purposes. All networking exercises should be performed inside your own virtual lab environment.

🤝 Contributions

Suggestions, improvements, and contributions are welcome!

📜 License

This project is licensed under the MIT License.

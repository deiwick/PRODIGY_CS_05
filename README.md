**🐍 Basic Packet Sniffer**
A lightweight Python tool for capturing and analyzing network packets in real time.
This project demonstrates how raw socket programming can be used to inspect traffic at a low level, making it a great starting point for learning about networking, cybersecurity, and protocol analysis.

**✨ Features**
- Captures packets using Python’s socket library.

- Displays source and destination IP addresses.

- Shows protocol information (TCP/UDP/ICMP).

- Simple, minimal codebase for easy learning.

- Extensible for deeper packet inspection (headers, payloads, etc.).

**📦 Requirements**
Python 3.x

Administrator/root privileges (required for raw sockets)


**🚀 Usage**
Run the sniffer with:

-bash-
-sudo python sniffer.py-

**Example output:**

Code
Packet: Src=192.168.1.10, Dst=192.168.1.20, Protocol=TCP
Packet: Src=8.8.8.8, Dst=192.168.1.10, Protocol=ICMP

**⚠️ Disclaimer**
This tool is intended for educational purposes only.
Do not use it on networks without proper authorization.

**📚 Future Improvements**
- Add packet filtering (e.g., capture only TCP or UDP).

- Parse and display packet headers in detail.

- Save captured traffic to .pcap format for Wireshark analysis.

- Build a simple visualization dashboard.

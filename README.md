# Python Network Sniffer

This is a lightweight network packet sniffer built in Python that captures, unpacks, and analyzes raw network traffic. This tool processes IPv4 packets, decoding specific protocol layers including TCP segments, UDP datagrams, and ICMP packets to display their structural contents and data payloads in a readable format.

## Windows Architecture Implementation Details
Raw socket implementations vary significantly across operating systems. This project was specifically adapted to run seamlessly on Windows environments:
* **Interface Binding:** Unlike Linux environments which utilize AF_PACKET to hook into the data link layer, Windows requires the AF_INET family combined with raw socket streams (SOCK_RAW, IPPROTO_IP) bound to the host machine's specific local IP interface.
* **Promiscuous Mode:** The script leverages the Windows kernel SIO_RCVALL control code via input-output controls (socket.ioctl) to force the local network interface card into promiscuous mode, allowing it to capture all incoming and outgoing packets.
* **Layer Handling:** Windows raw sockets pass packet streams beginning directly at the Network Layer (Layer 3), automatically abstracting away the 14-byte Ethernet frame header. The data payload is routed directly into the IPv4 parsing logic.

## Key Features
* Dynamic extraction of IPv4 header details (Version, Header Length, Time-to-Live, Source/Target IPs).
* Bitwise unpacking of TCP flags (URG, ACK, PSH, RST, SYN, FIN) and sequence mapping.
* Breakdown of UDP sizes and port assignments.
* Parsing of basic ICMP types and error check parameters.
* Textwrap payload formatting to display raw data structures neatly in the terminal window.

## Installation and Prerequisites

### 1. Administrative Privileges
Because raw socket manipulation interacts directly with core operating system drivers, I launched the development environment (PyCharm, VS Code, or Command Prompt) as an Administrator. Failure to do so will result in a socket permission error.

### 2. Dependencies
This script relies entirely on Python standard libraries (socket, struct, textwrap), meaning no external third-party packages need to be installed.

## How to Run the Script

1. Open your project terminal as an Administrator.
2. Execute the script using Python:
   ```bash
   python "network sniffer.py"
3. To terminate the execution, Ctrl + c is used.

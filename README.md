# Network-Port-Scanner
This is a simple Python network port scanner that scans a target IP address and checks which ports are open. The tool uses Python's socket library to attempt TCP connections to ports in the range 1–1024.

This project demonstrates basic concepts of:

- Network programming
- Socket connections
- Port scanning techniques

Features

- Scan ports 1–1024
- Detect open ports
- Uses TCP socket connections
- Simple command-line interface

Technologies Used

- Python
- Socket Library

How It Works

1. The user enters a target IP address or domain.
2. The program scans ports 1 to 1024.
3. It attempts to connect to each port.
4. If the connection is successful, the port is reported as open.

Usage

Run the script:

    python port_scanner.py

Enter the target IP address:

    Enter target IP: scanme.nmap.org

Example output:

    Port 22 is open
    Port 80 is open
    Port 443 is open

Disclaimer

    This project is for educational purposes only.
    Do not scan networks without permission.

Author

    Albion Hoxha
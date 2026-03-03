# Tello-Drone-Network-Control
Network-based control and analysis of Ryze Tello drone using Python, Wireshark, and Nmap.
## Overview
This project demonstrates network-based remote control and analysis of the Ryze Tello drone using Python, Wireshark, and Nmap.

## Objectives
- Analyze network communication
- Perform UDP port scanning
- Control drone using official SDK
- Understand single-controller limitations

## Tools Used
- Python
- Wireshark
- Nmap
- Windows Command Prompt

## Network Details
- Drone IP: 192.168.10.1
- Protocol: UDP
- Command Port: 8889
- State Port: 8890
- Video Port: 11111

## Features Implemented
- Ping connectivity verification
- UDP port scanning using Nmap
- SDK-based takeoff and landing
- Multi-controller behavior analysis

## Sample Python Control Code

```python
import socket
import time

tello = socket.socket(socket.AF_INET, socket.SOCK_DGRAM)
tello.bind(('', 9000))

tello.sendto(b'command', ('192.168.10.1', 8889))
print(tello.recv(1024))

tello.sendto(b'takeoff', ('192.168.10.1', 8889))
print(tello.recv(1024))

time.sleep(3)

tello.sendto(b'land', ('192.168.10.1', 8889))
print(tello.recv(1024))

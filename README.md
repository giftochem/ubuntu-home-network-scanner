# ubuntu-home-network-scanner
Python CLI tool to scan home networks and detect devices (including Android phones) using Nmap — built for Ubuntu

# Ubuntu Home Network Scanner

Simple Python CLI tool that uses Nmap to discover devices on your home WiFi, including Android phones.

**Tested on:**
- Ubuntu 24.04 (daily driver)
- Termux on Android phone

**Features**
- Scans local network (
- Identifies device vendor (shows Android phones clearly)
- Lists open ports
- Saves results to JSON + text report

**Requirements**
```bash
sudo apt install nmap python3
pip install python-nmap

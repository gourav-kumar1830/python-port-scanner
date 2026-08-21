# 🔎 Python Port Scanner

A beginner-friendly **TCP port scanner built with Python** to understand network reconnaissance, TCP connections, sockets, and the concept of identifying exposed services on a target host.

> ⚠️ **Ethical Use:** Use this tool only against systems you own or have explicit permission to test. Unauthorized scanning can be illegal or against organizational policies.

## 🎯 What I Learned

This project helped me practice:

- Python socket programming
- TCP connection concepts
- IP addresses and network ports
- Basic network reconnaissance
- Exception/timeout handling
- Writing a simple cybersecurity automation tool

## ✨ Features

- Scans TCP ports **1–1024**
- Accepts a target IP address from the user
- Detects reachable/open TCP ports
- Uses Python's built-in `socket` module
- Uses a short connection timeout to keep the scan practical
- Displays open ports and a completion message

## 🛠️ Technologies

- **Python 3**
- **socket** — built-in Python networking library
- TCP/IP fundamentals

## 📁 Project Structure

```text
python-port-scanner/
├── port_scanner.py
└── README.md

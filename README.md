# 🔎 Python Port Scanner

A beginner-friendly **TCP port scanner built with Python** to understand network reconnaissance, TCP connections, sockets, and the concept of identifying exposed services on a target host.

> ⚠️ **Ethical Use:** Use this tool only against systems you own or have explicit permission to test. Unauthorized scanning can be illegal or against organizational policies.

## 🎯 What I Learned

This project helped me practice:

- Python socket programming
- TCP connection concepts
- IP addresses and network ports
- Basic network reconnaissance
- Exception and timeout handling
- Building a simple cybersecurity automation tool

## ✨ Features

- Scans TCP ports **1–1024**
- Accepts a target IP address from the user
- Detects reachable/open TCP ports
- Uses Python's built-in `socket` module
- Uses a connection timeout
- Displays discovered open ports

## 🛠️ Technologies

- **Python 3**
- **Socket Programming**
- **TCP/IP Fundamentals**

## 📁 Project Structure

```text
python-port-scanner/
├── port_scanner.py
├── README.md
└── screenshots/
    └── scanner-output.png
```

## 🚀 Getting Started

### 1. Clone the Repository

```bash
git clone https://github.com/gourav-kumar1830/python-port-scanner.git
cd python-port-scanner
```

### 2. Run the Scanner

**On Linux/Kali:**

```bash
python3 port_scanner.py
```

**On Windows:**

```bash
python port_scanner.py
```

### 3. Enter a Target IP

The program will ask:

```text
Enter target IP:
```

Enter the IP address of a system you own or are authorized to test.

### Example

```text
Enter target IP: 192.168.56.20

Scanning 192.168.56.20...

Port 22 is OPEN
Port 80 is OPEN
Port 445 is OPEN

Scan completed.
```

## 📸 Example Output

![Port Scanner Output](screenshots/scanner-output.png)

## 🔬 How It Works

The program:

1. Takes a target IP address from the user.
2. Loops through TCP ports 1–1024.
3. Creates a TCP socket for each port.
4. Attempts to establish a TCP connection using `connect_ex()`.
5. Reports the port when the connection succeeds.
6. Closes the socket and continues scanning.

## 📚 What I Plan to Improve

This is an early cybersecurity learning project.

Future improvements may include:

- Custom port ranges
- Command-line arguments
- Better error handling
- Service/version detection
- Controlled concurrent scanning
- Saving scan results to a file
- More informative output

## 📌 Learning Context

Built as part of my journey toward an **entry-level SOC / Cybersecurity Analyst** role and to strengthen my understanding of networking and Python for security automation.

## ⚠️ Responsible Use

This tool is intended for **educational purposes and authorized security testing only**.

Do not scan systems or networks without permission.

## 👨‍💻 Author

**Gourav Kumar**

- GitHub: [@gourav-kumar1830](https://github.com/gourav-kumar1830)
- LinkedIn: [Gaurav Kumar](https://www.linkedin.com/in/gaurav-bca/)

# Network Port Scanner - Minimal GUI

A simple Python-based port scanner with a Tkinter GUI.  
This project allows users to scan a target host for open TCP ports within a specified range.

---

## Features
- Scan a target IP or hostname for open ports.
- Common services mapped to well-known ports (FTP, SSH, HTTP, HTTPS, etc.).
- Real-time progress updates with a progress bar.
- Results displayed in a scrollable text area.
- Save results to a `.txt` file.
- Clear results and reset the scanner state.
- Stop button to cancel scans mid-way.

---

## Requirements
- Python 3.7 or higher
- Tkinter (included by default in most Python distributions)
  - On Ubuntu/Debian: `sudo apt install python3-tk`

No external libraries are required.

---

## Detected Services

The following ports are automatically labelled:

| Port | Service   |
|------|-----------|
| 21   | FTP       |
| 22   | SSH       |
| 23   | Telnet    |
| 25   | SMTP      |
| 53   | DNS       |
| 80   | HTTP      |
| 110  | POP3      |
| 143  | IMAP      |
| 443  | HTTPS     |
| 3306 | MySQL     |
| 3389 | RDP       |
| 5900 | VNC       |
| 8080 | HTTP-Alt  |

Ports not in the list are reported as `Unknown`.

## Project Structure

```
nmap_portscan_gui/
├── portscanergui.py   # Main application (scanner + GUI)
└── README.md
```



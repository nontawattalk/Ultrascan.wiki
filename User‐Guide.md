# UltraScan User Guide

## Overview

UltraScan is a high‑performance port scanner that combines blazing speed with adaptive learning. It can scan all 65,535 TCP ports in under 20 seconds and automatically adjusts its timeout and thread settings based on network conditions. UltraScan is written in Python and requires only the standard library.

## Features

- **Ultra‑High Performance**: Scans entire port ranges quickly using multithreading and efficient chunk processing.
- **Adaptive Intelligence**: Learns from network response patterns and optimizes threads and timeouts on the fly.
- **Real‑Time Progress**: Displays live statistics, estimated time remaining and number of open ports.
- **Multiple Export Formats**: Supports JSON and Nmap‑compatible output.
- **Flexible Configuration**: Fully configurable port ranges, thread counts, timeouts and chunk sizes.

## Installation

### Requirements

- Python 3.7 or higher (no external dependencies).

### Install from Source

```bash
git clone https://github.com/nontawattalk/Ultrascan.git
cd Ultrascan
chmod +x ultra_scanner.py
```

### Quick Install Script

```bash
curl -sSL https://raw.githubusercontent.com/nontawattalk/Ultrascan/main/install_script.sh | bash
```

### Docker Installation

```bash
docker build -t ultrascan .
docker run -it ultrascan scanme.nmap.org
```

## Quick Start

```bash
# Basic scan – top 1000 ports
python3 ultra_scanner.py scanme.nmap.org

# Scan all ports in ultra‑fast mode
python3 ultra_scanner.py target.com -p 1-65535 -t 2000 --timeout 0.05

# Stealth scan and export to JSON
python3 ultra_scanner.py 192.168.1.1 -p 1-65535 -t 500 --timeout 0.2 --export json
```

## Usage Examples

### Basic Scanning

```bash
# Scan default ports (1-1000)
./ultra_scanner.py example.com

# Scan a specific port range
./ultra_scanner.py 192.168.1.100 -p 1-10000

# Scan specific ports
./ultra_scanner.py target.com -p 22,80,443,8080
```

### Advanced Scanning

```bash
# Maximum speed scan
./ultra_scanner.py target.com -p 1-65535 -t 3000 --timeout 0.03

# Stealth scan (more reliable)
./ultra_scanner.py target.com -p 1-65535 -t 200 --timeout 0.5

# Network‑friendly scan
./ultra_scanner.py target.com -p 1-65535 -t 100 --timeout 0.8 --chunk-size 500
```

### Export Options

```bash
# Export to JSON
./ultra_scanner.py target.com -p 1-65535 --export json

# Export to Nmap format
./ultra_scanner.py target.com -p 1-65535 --export nmap

# Silent scan with export
./ultra_scanner.py target.com -p 1-65535 --no-progress --export json
```

## Command‑Line Options

```
Usage: ultra_scanner.py [OPTIONS] target

Options:
  -p, --ports        Port range (e.g., 1-1000, 1-65535) or list of ports
  -t, --threads      Number of threads (default: 1000)
      --timeout      Socket timeout in seconds (default: 0.1)
      --chunk-size   Port chunk size for thread batching (default: 1000)
      --export       Export results format (json or nmap)
      --no-progress  Disable progress display
  -h, --help         Show help message
```

## Sample Output

```plaintext
============================================================
SCAN COMPLETE - Ultra-Fast Port Scanner
============================================================
Target: scanme.nmap.org
Ports scanned: 65535
Open ports found: 6
Scan time: 20.18 seconds
Rate: 3248 ports/second
Threads used: 1000
Adaptive timeout: 0.067s

Open ports:
   22    80   443  9929 22222 31337
```

## Responsible Use

UltraScan should be used responsibly and with proper authorization. Only scan networks and systems you own or have permission to test. Unauthorized scanning may violate local laws and service agreements.

## Support and Contributing

If you encounter issues or have feature requests, please open an issue on the [GitHub repository](https://github.com/nontawattalk/Ultrascan). Contributions are welcome—fork the repo, create a feature branch, commit your changes, and open a pull request.

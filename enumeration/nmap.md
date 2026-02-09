# Nmap Cheat Sheet

## Basic Scans

```bash
# Quick scan (top 1000 ports)
nmap 10.10.10.10

# Full port scan
nmap -p- 10.10.10.10

# Service version detection
nmap -sV 10.10.10.10

# OS detection
nmap -O 10.10.10.10

# Aggressive scan (OS, version, scripts, traceroute)
nmap -A 10.10.10.10

# Fast scan (top 100 ports)
nmap -F 10.10.10.10
```

## Port Specification

```bash
# Single port
nmap -p 80 10.10.10.10

# Port range
nmap -p 1-1000 10.10.10.10

# Multiple ports
nmap -p 22,80,443,8080 10.10.10.10

# All ports
nmap -p- 10.10.10.10

# Top ports
nmap --top-ports 100 10.10.10.10
```

## Scan Types

```bash
# TCP SYN scan (default, requires root)
nmap -sS 10.10.10.10

# TCP connect scan (no root needed)
nmap -sT 10.10.10.10

# UDP scan
nmap -sU 10.10.10.10

# TCP + UDP
nmap -sS -sU 10.10.10.10

# ACK scan (firewall detection)
nmap -sA 10.10.10.10

# Ping scan (host discovery only)
nmap -sn 10.10.10.0/24
```

## Script Scans (NSE)

```bash
# Default scripts
nmap -sC 10.10.10.10

# Specific script
nmap --script=http-enum 10.10.10.10

# Script category
nmap --script=vuln 10.10.10.10

# Multiple scripts
nmap --script=http-enum,http-headers 10.10.10.10

# All scripts in category
nmap --script "vuln and safe" 10.10.10.10
```

### Useful Scripts

```bash
# SMB enumeration
nmap --script=smb-enum-shares,smb-enum-users 10.10.10.10

# HTTP enumeration
nmap --script=http-enum,http-title,http-methods 10.10.10.10

# Vulnerability scanning
nmap --script=vuln 10.10.10.10

# FTP anonymous check
nmap --script=ftp-anon 10.10.10.10

# SSL/TLS
nmap --script=ssl-enum-ciphers,ssl-cert 10.10.10.10

# DNS enumeration
nmap --script=dns-brute 10.10.10.10
```

## Speed & Performance

```bash
# Timing templates (0=paranoid, 5=insane)
nmap -T4 10.10.10.10

# Min rate (packets per second)
nmap --min-rate 1000 10.10.10.10

# Max retries
nmap --max-retries 1 10.10.10.10

# Host timeout
nmap --host-timeout 30m 10.10.10.10
```

## Output Formats

```bash
# Normal output
nmap -oN scan.txt 10.10.10.10

# XML output
nmap -oX scan.xml 10.10.10.10

# Grepable output
nmap -oG scan.grep 10.10.10.10

# All formats
nmap -oA scan 10.10.10.10
```

## Evasion Techniques

```bash
# Fragment packets
nmap -f 10.10.10.10

# Decoys
nmap -D RND:10 10.10.10.10

# Source port
nmap --source-port 53 10.10.10.10

# Random host order
nmap --randomize-hosts 10.10.10.0/24

# Spoof MAC address
nmap --spoof-mac 0 10.10.10.10
```

## Common Combinations

```bash
# Initial reconnaissance
nmap -sC -sV -oA initial 10.10.10.10

# Full TCP scan
nmap -p- -sV -sC -oA full 10.10.10.10

# Quick vulnerability scan
nmap -sV --script=vuln -oA vulns 10.10.10.10

# Stealth scan
nmap -sS -T2 -f --data-length 50 10.10.10.10

# Host discovery (subnet)
nmap -sn -PE -PP -PM 10.10.10.0/24
```

## IPv6 Scanning

```bash
# Basic IPv6 scan
nmap -6 fe80::1

# IPv6 with scripts
nmap -6 -sV -sC fe80::1
```

---

*Last updated: 2026-02-09*

# Cyber Security Internship – Task 1

## Scan Your Local Network for Open Ports

### About the Task

In this task, I used Nmap to scan my local Wi-Fi network and find active devices and their open ports. The main purpose was to understand how devices communicate over a network and identify possible security risks.

### Tools Used
- Nmap
- Zenmap
- Windows 11

### My Network Details

- IPv4 Address: 192.168.29.116
- Subnet Mask: 255.255.255.0
- Default Gateway: 192.168.29.1
- Network Range: 192.168.29.0/24

### Command Used

```bash
nmap -sS -oN scan_results.txt 192.168.29.0/24
```

### Scan Results

The scan checked 256 IP addresses and found 3 active devices.

| IP Address | Device | Open Ports |
|---|---|---|
| 192.168.29.1 | Router | 53, 80, 443, 1900, 7443, 8080, 8443 |
| 192.168.29.47 | Xiaomi Device | No open ports found |
| 192.168.29.116 | My Windows PC | 135, 139, 445, 7070, 9999 |

### Security Risks Observed

During the scan, I noticed some ports that could create security risks if they are not properly configured.

- Router ports may expose administration services.
- UPnP may allow unwanted port forwarding.
- SMB and NetBIOS may expose file-sharing services.
- The services running on ports 7070 and 9999 need further checking.

### What I Learned

- How to find my local IP address.
- How to scan a network using Nmap.
- How to identify active devices and open ports.
- How to understand the services running on different ports.
- How open ports can create security risks.

### Conclusion

This task gave me practical experience with network scanning using Nmap. I learned how to identify devices on my local network, check their open ports and understand some basic network security risks. It also helped me understand the importance of firewalls and securing unnecessary network services.

### Files Included

- `task 1.pdf` – Task completion report.
- `scan_results.txt` – Nmap scan output.
- `screenshots/` – Screenshots taken during the task.

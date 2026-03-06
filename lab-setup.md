# Lab Setup

## Environment
The lab was built using VMware Workstation with two virtual machines.

### Machines
Kali Linux – Packet capture and analysis
Windows 10 – Client machine

### Network Configuration
Both machines are connected using a Host-Only network.

| Machine | IP Address |
|-------|------------|
| Kali Linux | 192.168.163.128 |
| Windows 10 | 192.168.163.129 |

---

## Step 1: Verify Network Connectivity

Ping test from Kali Linux:
# Lab Setup

## Environment
The lab was built using VMware Workstation with two virtual machines.

### Machines
Kali Linux – Packet capture and analysis
Windows 10 – Client machine

### Network Configuration
Both machines are connected using a Host-Only network.

| Machine | IP Address |
|-------|------------|
| Kali Linux | 192.168.163.128 |
| Windows 10 | 192.168.163.129 |

---

## Step 1: Verify Network Connectivity

Ping test from Kali Linux:
ping 192.168.163.129


Successful ping responses confirm that both machines are communicating within the virtual network.

---

## Step 2: Capture Network Traffic

Wireshark was started on the **eth0 interface** in Kali Linux to capture packets from the network.

---

## Step 3: Analyze Protocols

The following protocols were analyzed:

### ICMP
Used to verify connectivity using ping requests and replies.

### ARP
Used to resolve IP addresses to MAC addresses in the local network.

### DNS
Captured DNS queries when accessing domain names.

### TCP
Observed TCP 3-way handshake process during connections.

# Network Traffic Analysis Lab

## Project Overview
This project demonstrates a virtual network lab built using VMware.  
The lab consists of **Kali Linux** and **Windows 10** virtual machines connected through a host-only network.  

Using **Wireshark**, network packets were captured and analyzed to understand how devices communicate in a network.

---

## Tools Used
- VMware Workstation
- Kali Linux
- Windows 10
- Wireshark
- TCP/IP Networking

---

## Lab Architecture

Windows 10 (Client Machine)
        |
   Host-Only Network
        |
Kali Linux (Packet Analysis Machine)

Both machines communicate inside the same virtual network.

---

## IP Configuration

| Machine | IP Address |
|--------|------------|
| Kali Linux | 192.168.163.128 |
| Windows 10 | 192.168.163.129 |

---

## Network Connectivity Test

Connectivity between the machines was verified using the **ping command**.

Example:

```
ping 192.168.163.129
```

This confirmed successful communication between Kali Linux and Windows.

---

## Packet Analysis using Wireshark

Network packets were captured on the **eth0 interface** in Kali Linux.

The following protocols were analyzed:

### ICMP
Used to test connectivity between two machines using ping requests and replies.

### ARP
Address Resolution Protocol was used to map the IP address to the MAC address of the destination machine.

### DNS
Domain Name System queries were captured when accessing domain names such as google.com.

### TCP
TCP packets were analyzed to observe the **3-way handshake process** (SYN → SYN-ACK → ACK).

---

## Learning Outcomes

Through this project I learned:

- How virtual networks work in VMware
- How devices communicate using TCP/IP
- How ICMP, ARP, DNS and TCP protocols function
- How to capture and analyze network packets using Wireshark
- Basic network troubleshooting techniques

---

## Conclusion

This lab helped in understanding real-time network communication and packet flow between systems.  
Wireshark was used to analyze the packets and observe how different protocols work in a network environment.

---

## Author

Vamsi Krishna  
Email: vamsikrishna2046@gmail.com

## Packet Capture Screenshots

### DNS Query Capture
This screenshot shows DNS queries captured in Wireshark when resolving domain names.

![DNS Capture](dns_capture.png)

---

### ARP Packet Capture
This screenshot shows ARP packets where devices resolve IP addresses to MAC addresses in the local network.

![ARP Capture](arp_capture.png)

---

### ICMP Packet Capture
This screenshot shows ICMP echo request and reply packets generated during a ping test between Kali Linux and Windows.

![ICMP Capture](icmp_capture.png)

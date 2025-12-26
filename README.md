# Comparative Security Analysis of Telnet and SSH Using Network Traffic Capture

## Project Overview
This project demonstrates the security weaknesses of Telnet and the security
advantages of SSH by analysing real-time network traffic. Using Wireshark,
network packets are captured to show how Telnet transmits sensitive data in
plain text, whereas SSH encrypts all communication.

The project provides practical evidence of why Telnet is considered insecure
and why SSH is the industry-standard secure remote access protocol.

## Objectives
- To configure and demonstrate Telnet service on a Kali Linux system
- To capture Telnet traffic using Wireshark
- To analyse plain-text transmission of usernames, passwords, and commands
- To configure and demonstrate SSH service on the same system
- To capture and analyse encrypted SSH traffic
- To perform a comparative security analysis of Telnet and SSH
- To simulate a real-world network sniffing attack scenario

## Lab Environment

### Server Machine
- Operating System: Kali Linux
- Services:
  - Telnet (in.telnetd)
  - OpenSSH (sshd)

### Client / Attacker Machine
- Host Machine (Windows / Linux)
- Tools Used:
  - Telnet Client
  - SSH Client
  - Wireshark

## Methodology
1. Telnet service was configured and activated on the Kali Linux system
2. Network traffic was captured during Telnet login and command execution
3. Packet analysis confirmed that credentials and commands were visible in
   plain text
4. SSH service was configured and activated on the same system
5. SSH traffic was captured using Wireshark
6. Packet analysis showed encrypted and unreadable payload data
7. A comparative analysis was performed to highlight security differences

## Observations and Results
- Telnet transmits usernames, passwords, and commands in plain text
- Telnet traffic can be easily sniffed by an attacker
- SSH encrypts all communication, preventing data disclosure
- SSH packets do not reveal sensitive information even when captured

## Project Significance
This project clearly demonstrates:
- Why Telnet is insecure and deprecated
- How network sniffing attacks compromise unencrypted protocols
- The importance of encryption in secure communication
- Why SSH is preferred for secure remote system administration

## Conclusion
The experiment proves that Telnet is highly vulnerable to network sniffing
attacks, while SSH provides strong security through encryption. This analysis
highlights the critical role of secure protocols in modern network security.

## Author
Ayush Tiwari  
B.Tech Cybersecurity Student  
Rungta College of Engineering & Technology

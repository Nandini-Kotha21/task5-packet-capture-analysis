# Task 5 – Packet Capture and Protocol Analysis using Wireshark

## Objective
To capture live network traffic using Wireshark, apply protocol filters, and analyze HTTP, DNS, and TCP packets.

## Tools Used
- **Wireshark** (Packet Analyzer)
- **Npcap** (Network Packet Capture Driver)

## Steps Performed
1. Opened Wireshark and selected the active **Wi-Fi** network interface.
2. Started packet capture.
3. Generated network traffic by:
   - Visiting websites 
   - Running some commands in Command Prompt.
4. Captured for about **1 minute** and then stopped capture.
5. Applied protocol filters:
   - **HTTP** – to view web traffic packets.
   - **DNS** – to view domain name resolution requests.
   - **TCP** – to view Transmission Control Protocol packets.
6. Took screenshots of each filtered result.


## Protocol Filters Used
| Protocol | Filter Syntax | Purpose |
|----------|--------------|---------|
| HTTP     | `http`       | Show only HTTP traffic |
| DNS      | `dns`        | Show only DNS queries and responses |
| TCP      | `tcp`        | Show only TCP connections |


## Packet Capture File
The full packet capture from this task is saved as **task5_capture.pcap** and uploaded to this repository for reference.

## Key Learnings
- Learned to identify different types of packets in Wireshark.
- Understood how HTTP, DNS, and TCP traffic appears in packet capture.
- Practiced using Wireshark’s filtering system to isolate specific protocols.


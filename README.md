# Simple Packet Sniffer (Scapy)

##  Description
This is a simple Python packet sniffer built using the Scapy library. 
It captures live network packets and displays:

- Source IP address
- Destination IP address
- Protocol number
- Source and Destination Ports (TCP/UDP)
- Raw Payload data (if available)

 This tool is for educational purposes only.



## Features
- Captures live network traffic
- Detects IP layer
- Identifies TCP and UDP protocols
- Displays payload data
- Does not store packets in memory



## Requirements
- Python 3.x
- Root/Administrator privileges
- Scapy library



## Installation

1. Clone the repository:
**bash**
git clone https://github.com/yourusername/packet-sniffer.git
cd packet-sniffer

2. create and activate virtual enviroment
**bash**
python3 -m venv venv 
source venv/bin/activate


3. Install dependencies:
**bash**
pip install -r requirements.txt

4. usage
**bash**
sudo python3 sniffer.py


## Author
Tewodros Gedefaw

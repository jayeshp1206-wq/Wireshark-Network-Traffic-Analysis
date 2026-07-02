## 📌 Project Overview
A hands-on network security analysis focused on capturing, filtering, and dissecting live network traffic. The goal of this project was to establish a protocol baseline and analyze packet structures, handshakes, and application-layer payloads using Wireshark.

## ⚙️ Core Methodologies & Analysis
**1. Protocol Hierarchy & Traffic Baselining**
Before analyzing specific streams, I generated a statistical breakdown of the packet capture to understand the overall network profile.

<img width="1902" height="977" alt="protocol heir" src="https://github.com/user-attachments/assets/7172af12-2855-4e1d-a115-394f7a441063" />


Analysis: The network scan revealed that 100% of the recorded IPv4 traffic relied on the Transmission Control Protocol (TCP), with Hypertext Transfer Protocol (HTTP) making up 29.5% of the total bandwidth. This baseline helps isolate unexpected protocols or anomalies during normal operations.

**2. Live HTTP Traffic Isolation & Filtering**
Using targeted display filters, I isolated unencrypted web traffic to inspect specific client-server interactions.
<img width="1908" height="1030" alt="http 1" src="https://github.com/user-attachments/assets/878d1b27-7876-439c-9099-799c38b96b5f" />

Analysis: Utilizing the http filter, I captured active GET requests. The trace captures an explicit download of a Kali Linux utility (telnet .deb package) from tethys.kali.org, alongside routine captive portal network checks (prod.detectportal). The details pane confirms deep inspection capabilities down to the MAC, IPv6, and TCP transport layers.

**3. DEEP DIVE : TCP/HTTP Stream Reconstruction**
To analyze the exact data passing between the host and the server, I reconstructed the full session transcript for stream index 114.

<img width="1905" height="1007" alt="http stream" src="https://github.com/user-attachments/assets/1c7a6c86-29ce-44ee-84a8-bfda1c230981" />
<img width="1920" height="1020" alt="tcp stream" src="https://github.com/user-attachments/assets/b5c4e42f-a33c-4fa0-aa8f-a59a384cf020" />


Analysis: By following the TCP stream, I reassembled the raw application-layer conversation.

The Request: Shows a Linux client running Firefox (Mozilla/5.0) issuing an unencrypted HTTP GET request for a connectivity test file.

The Response: Reveals an nginx web server successfully acknowledging the request with an HTTP/1.1 200 OK status code and delivering the plain text payload ("success").

## 🧰 TOOLS AND SKILLS DEMONSTRATED 
Network Analysis: Wireshark (Packet Capture, Frame Dissection)

Traffic Filtering: Display filters (http, tcp.stream eq 114)

Core Protocols: TCP, HTTP/1.1, IPv4, IPv6, Ethernet

Analytical Skills: Protocol statistics, session reconstruction, header decoding

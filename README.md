Packet Tracer: Connecting to a Web Server
This repository contains the documentation and procedural steps for a Cisco Packet Tracer lab exercise focused on verifying network connectivity and accessing a remote web server using IP addressing.

🎯 Objectives
The primary goal of this activity is to observe how data packets are transmitted across a network environment using IP addresses. Specifically, students will:

Verify end-to-end connectivity between a source host and a destination server.

Understand the role of the ping utility in network troubleshooting.

Access a hosted web service via an IP address in a simulated web browser environment.

🛠️ Procedures
Part 1: Verifying Connectivity
To ensure the path between the source host (PC0) and the web server is active, follow these steps:

Access Terminal: Select PC0 > Desktop Tab > Command Prompt.

Execute Ping: Enter the following command to test the connection:

Bash
ping 172.33.100.50
Analyze Results: A successful connection will return replies from the server.

Note: The first packet may time out as the network performs ARP (Address Resolution Protocol) discovery.

Expected Output:

Plaintext
Pinging 172.33.100.50 with 32 bytes of data:
Reply from 172.33.100.50: bytes=32 time=0ms TTL=127
...
Packets: Sent = 4, Received = 4, Lost = 0 (0% loss)
Part 2: Web Client Access
Once connectivity is confirmed, proceed to access the web server application:

Open Browser: Navigate back to the Desktop Tab on PC0 and select Web Browser.

Request Resource: Enter 172.33.100.50 into the URL bar and click Go.

Verification: The web browser should successfully render the page hosted on the target server.

📋 Requirements
Software: Cisco Packet Tracer (Latest version recommended).

Environment: A pre-configured .pkt file with the server IP 172.33.100.50 active.

💡 Troubleshooting Tips
Timeouts: If all pings time out, verify that the physical links in the topology are green (active) and that the server's IP configuration is correct.

ARP Issues: If the first ping fails but subsequent ones succeed, this is normal behavior as the devices resolve MAC addresses.
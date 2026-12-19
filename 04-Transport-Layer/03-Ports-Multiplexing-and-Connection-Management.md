
# 🔌 Ports, Multiplexing and Connection Management

## 1. What is a Port Number?

Imagine your laptop is a large apartment building.

- IP Address = Address of the building.
- Port Number = Particular room or service inside the building.

Your laptop can run multiple applications simultaneously, such as Chrome, WhatsApp and an online game.

But how does the operating system know which application should receive incoming network data?

It uses **Port Numbers**.

A port number is a logical number used by the Transport Layer to identify the sending and receiving applications or services.

📌 IP Address identifies the device, while the Port Number helps identify the application or service.

### Example

Suppose your laptop has this IP address:

`192.168.1.10`

Different services can use different port numbers:

| Service | Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| FTP Control | 21 |
| SSH | 22 |
| DNS | 53 |

```text
             💻 YOUR LAPTOP
             IP: 192.168.1.10
                    |
       +------------+------------+
       |            |            |
    Port 80      Port 443     Port 22
       |            |            |
      HTTP         HTTPS        SSH
```

---

## 2. Port Number Range

A port number is a **16-bit value**.

Therefore, the possible range is:

`0 to 65535`

Port numbers are divided into three categories.

| Category | Range | Purpose |
|---|---|---|
| Well-Known Ports | 0–1023 | Common standard services |
| Registered Ports | 1024–49151 | Registered applications and services |
| Dynamic / Private Ports | 49152–65535 | Often used for temporary client-side connections |

### Examples

| Port | Protocol / Service |
|---:|---|
| 20 | FTP Data |
| 21 | FTP Control |
| 22 | SSH |
| 23 | Telnet |
| 25 | SMTP |
| 53 | DNS |
| 67, 68 | DHCP |
| 80 | HTTP |
| 110 | POP3 |
| 123 | NTP |
| 143 | IMAP |
| 443 | HTTPS |

📌 A service can use TCP or UDP, and some services use both. Always consider the transport protocol along with the port number.

---

## 3. What is a Socket?

A **Socket** is an endpoint used for communication between applications over a network.

It combines addressing information that helps identify a communication endpoint.

A network communication endpoint is commonly identified using:

- IP Address
- Port Number
- Transport Protocol

### Example

Suppose Chrome communicates with a web server.

```text
CLIENT SOCKET
IP: 192.168.1.10
Port: 51000
Protocol: TCP

        ↕ COMMUNICATION

SERVER SOCKET
IP: 93.184.216.34
Port: 443
Protocol: TCP
```

The client uses a temporary port, while the server listens on its service port.

📌 A TCP connection is uniquely identified by a combination of:

1. Source IP Address
2. Source Port
3. Destination IP Address
4. Destination Port

The transport protocol also distinguishes TCP from UDP communication.

---

## 4. What is Multiplexing?

Multiplexing means collecting data from multiple applications and passing it through the Transport Layer for transmission.

Imagine your laptop running:

- 🌐 Chrome
- 💬 WhatsApp
- 🎮 Online Game

All three applications want to send data over the network.

The Transport Layer accepts data from these applications, adds the required transport information and passes it to the Network Layer.

```mermaid
flowchart TD
    A["🌐 Chrome"] --> D["🚚 Transport Layer"]
    B["💬 WhatsApp"] --> D
    C["🎮 Online Game"] --> D

    D --> E["📦 Transport Data"]
    E --> F["🌍 Network Layer"]

    classDef app fill:#15803d,color:#fff,stroke:#166534
    classDef transport fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8

    class A,B,C app
    class D,E transport
    class F network
```

📌 Multiplexing = Multiple applications → Transport Layer → Network Layer.

---

## 5. What is Demultiplexing?

Demultiplexing is the opposite of multiplexing.

When data arrives at the destination, the Transport Layer examines the transport header and uses port information to deliver it to the appropriate application.

### Example

Your laptop receives data for:

- Port 443 → HTTPS application
- Port 53 → DNS service
- Another port → Another application

The operating system uses this information to deliver the data correctly.

```mermaid
flowchart TD
    A["🌍 Network Layer"] --> B["🚚 Transport Layer"]

    B --> C["Port 443"]
    B --> D["Port 53"]
    B --> E["Other Port"]

    C --> F["🌐 HTTPS Application"]
    D --> G["🔎 DNS Service"]
    E --> H["📱 Other Application"]

    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef transport fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef app fill:#15803d,color:#fff,stroke:#166534

    class A network
    class B,C,D,E transport
    class F,G,H app
```

📌 Demultiplexing = Transport Layer → Correct receiving application.

---

## 6. Multiplexing vs Demultiplexing

| Multiplexing | Demultiplexing |
|---|---|
| Happens at the sending side | Happens at the receiving side |
| Collects data from applications | Delivers data to applications |
| Multiple inputs | Multiple outputs |
| Passes data to Network Layer | Receives data from Network Layer |

### Easy Memory Trick

- **Multiplexing:** Many → One.
- **Demultiplexing:** One → Many.

---

## 7. How TCP Connections Are Identified

A TCP connection is identified using a combination called a **Four-Tuple**.

It contains:

1. Source IP Address
2. Source Port
3. Destination IP Address
4. Destination Port

### Example

Suppose two users connect to the same web server.

| Connection | Source IP | Source Port | Destination IP | Destination Port |
|---|---|---:|---|---:|
| 1 | 192.168.1.10 | 51000 | 93.184.216.34 | 443 |
| 2 | 192.168.1.20 | 52000 | 93.184.216.34 | 443 |

Both users communicate with the same server, but their connections are distinguishable.

```mermaid
flowchart TD
    A["💻 Client 1<br/>192.168.1.10:51000"] --> C["🌐 Web Server<br/>93.184.216.34:443"]
    B["💻 Client 2<br/>192.168.1.20:52000"] --> C

    classDef client fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef server fill:#15803d,color:#fff,stroke:#166534

    class A,B client
    class C server
```

📌 This is how a server can handle multiple TCP connections using the same service port.

---

## 8. TCP Connection Management

TCP connection management has three major stages:

1. Connection Establishment
2. Data Transfer
3. Connection Termination

```mermaid
flowchart TD
    A["🤝 Connection Establishment"] --> B["📦 Data Transfer"]
    B --> C["👋 Connection Termination"]

    classDef stage fill:#9333ea,color:#fff,stroke:#7e22ce

    class A,B,C stage
```

### A. Connection Establishment

TCP uses the Three-Way Handshake:

```text
Client                 Server
   |                      |
   |------ SYN ---------->|
   |                      |
   |<---- SYN + ACK ------|
   |                      |
   |------- ACK --------->|
   |                      |
   |  Connection Ready    |
```

### B. Data Transfer

After establishing the connection:

- Data is divided into TCP segments.
- Sequence numbers track the byte positions.
- ACKs acknowledge received data.
- Retransmission helps recover missing data.
- Flow and congestion control regulate transmission.

### C. Connection Termination

TCP commonly uses a Four-Way Handshake to close both directions of communication.

```text
Client                 Server
   |                      |
   |------- FIN --------->|
   |                      |
   |<------ ACK ----------|
   |                      |
   |<------ FIN ----------|
   |                      |
   |------- ACK --------->|
   |                      |
   |  Connection Closed   |
```

📌 TCP manages connection setup and closure so both sides can coordinate communication.

---

## 9. Complete Example: Opening a Website

Let's understand how all these concepts work together.

Suppose you open:

`https://example.com`

### Step-by-Step Working

1. Chrome requests communication with the website server.
2. DNS helps Chrome discover the server's IP address.
3. Chrome uses TCP port 443 for an HTTPS connection in traditional HTTP/1.1 or HTTP/2.
4. The client selects a temporary source port, for example 51000.
5. TCP establishes a connection using the Three-Way Handshake.
6. Data is exchanged between the client and server.
7. The operating system uses port and connection information to deliver data to the correct application.
8. When communication is complete, TCP can close the connection.

### Complete Communication Diagram

```mermaid
flowchart TD
    A["👤 User Opens Website"] --> B["🌐 Chrome"]
    B --> C["🔎 DNS Lookup"]
    C --> D["📍 Server IP Address"]
    D --> E["🔌 Destination Port 443"]
    E --> F["🤝 TCP Connection"]
    F --> G["📦 Data Exchange"]
    G --> H["📄 Website Displayed"]

    classDef user fill:#15803d,color:#fff,stroke:#166534
    classDef process fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8

    class A,H user
    class B,C,D,E,F,G process
```

*Note: This example describes traditional HTTPS over TCP. HTTP/3 uses QUIC over UDP.*

---

## 🧠 Quick Revision

| Concept | Meaning |
|---|---|
| Port Number | Identifies an application or service endpoint |
| Socket | Communication endpoint |
| Multiplexing | Collecting data from multiple applications |
| Demultiplexing | Delivering received data to the correct application |
| Four-Tuple | Identifies a TCP connection |
| Three-Way Handshake | Establishes a TCP connection |
| Four-Way Handshake | Common TCP connection termination process |

### Remember This Story

🏢 **IP Address:** Finds the correct building.

🚪 **Port Number:** Identifies the correct room or service.

🔌 **Socket:** Represents a communication endpoint.

📦 **Multiplexing:** Collects data from multiple applications.

📬 **Demultiplexing:** Delivers data to the correct application.

🤝 **TCP Connection Management:** Establishes, maintains and closes a connection.

**Transport Layer = Process-to-Process Communication.**

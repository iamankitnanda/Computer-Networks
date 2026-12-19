
# 🔗 TCP (Transmission Control Protocol) and Its Working

## 1. What is TCP?

**TCP stands for Transmission Control Protocol.**

It is a Transport Layer protocol that provides reliable, connection-oriented communication between applications over a network.

Imagine sending an important document to someone.

You would want to ensure that:

- Every page reaches the receiver.
- Pages arrive in the correct order.
- Missing pages are sent again.
- The receiver confirms successful delivery.

TCP works in a similar way.

📌 TCP ensures reliable and ordered delivery of data between applications.

### Important Characteristics

- Connection-oriented protocol.
- Reliable data transmission.
- Maintains data order.
- Uses acknowledgements (ACK).
- Uses retransmission when required.
- Provides flow control.
- Provides congestion control.
- Uses port numbers for application identification.

---

## 2. How Does TCP Work?

TCP communication generally happens in three major stages:

```mermaid
flowchart TD
    A["1️⃣ Connection Establishment"] --> B["2️⃣ Data Transmission"]
    B --> C["3️⃣ Connection Termination"]

    classDef stage fill:#2563eb,color:#fff,stroke:#1d4ed8
    class A,B,C stage
```

Let's understand each stage.

---

## 3. TCP Three-Way Handshake 🤝

Before exchanging data, TCP establishes a connection between the sender and receiver.

This process is called the **Three-Way Handshake**.

It uses three messages:

1. SYN
2. SYN-ACK
3. ACK

### Step-by-Step Working

Suppose:

- Client = Your Laptop
- Server = Website Server

**Step 1: SYN**

The client sends a SYN (Synchronize) message to the server.

It basically says:

"Hey server! I want to establish a connection."

**Step 2: SYN-ACK**

The server responds with SYN-ACK.

It basically says:

"Yes! I received your request, and I am ready to connect."

**Step 3: ACK**

The client sends an ACK (Acknowledgement).

It basically says:

"Great! I received your response. Let's communicate."

Now the TCP connection is established.

### Three-Way Handshake Diagram

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🌐 Server

    C->>S: 1. SYN
    S->>C: 2. SYN + ACK
    C->>S: 3. ACK

    Note over C,S: ✅ TCP Connection Established
    C->>S: Data Transmission Begins
```

📌 **Why three steps?**

Both sides need to confirm that they can send and receive connection-establishment messages.

TCP also exchanges initial sequence numbers during this process.

---

## 4. TCP Sequence Numbers

Imagine sending a 1000-byte file.

TCP divides the data into smaller segments.

But how will the receiver know which data comes first?

TCP uses **Sequence Numbers**.

A sequence number identifies the position of data bytes in the TCP stream.

### Example

Suppose the sender transmits 3000 bytes in three segments:

| Segment | Data Bytes | Sequence Number |
|---|---|---:|
| 1 | 1000 bytes | 1001 |
| 2 | 1000 bytes | 2001 |
| 3 | 1000 bytes | 3001 |

The receiver can use these sequence numbers to identify the correct order of the received data.

```mermaid
flowchart TD
    A["📦 Segment 1<br/>SEQ = 1001"] --> D["🔧 Receiver"]
    B["📦 Segment 2<br/>SEQ = 2001"] --> D
    C["📦 Segment 3<br/>SEQ = 3001"] --> D

    D --> E["📄 Correct Ordered Data"]

    classDef packet fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef receiver fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef result fill:#15803d,color:#fff,stroke:#166534

    class A,B,C packet
    class D receiver
    class E result
```

*Note: This is a simplified example assuming the first data byte has sequence number 1001.*

---

## 5. TCP Acknowledgement (ACK)

An acknowledgement is a message sent by the receiver to confirm that data has been received.

Imagine:

- Sender sends data.
- Receiver receives it.
- Receiver sends an ACK.
- Sender knows which data has been acknowledged.

### Example

Suppose the receiver has successfully received bytes 1001 to 2000.

It can send:

**ACK = 2001**

This means:

"I have received everything up to byte 2000. I am expecting byte 2001 next."

```mermaid
sequenceDiagram
    participant A as 💻 Sender
    participant B as 🌐 Receiver

    A->>B: Data (SEQ = 1001, 1000 bytes)
    B->>A: ACK = 2001

    Note over A,B: Receiver confirms the next expected byte
```

📌 TCP generally uses cumulative acknowledgements, meaning an ACK confirms receipt of all preceding bytes in the stream.

---

## 6. TCP Retransmission

What happens if a segment gets lost during transmission?

TCP detects that the expected acknowledgement has not arrived and may retransmit the missing data.

Two common situations are:

### A. Retransmission Timeout

If the sender does not receive an expected ACK within a calculated time, it may retransmit the data.

### B. Fast Retransmission

If the sender receives multiple duplicate ACKs indicating that data is missing, it may retransmit the suspected missing segment without waiting for the timeout.

```mermaid
sequenceDiagram
    participant A as 💻 Sender
    participant B as 🌐 Receiver

    A->>B: Segment 1
    A-xB: Segment 2 (Lost)
    A->>B: Segment 3
    B->>A: Duplicate ACK
    B->>A: Duplicate ACK
    B->>A: Duplicate ACK
    A->>B: Retransmission of missing data

    Note over A,B: Missing data is sent again
```

📌 Retransmission helps TCP provide reliable data delivery.

---

## 7. TCP Flow Control

Flow Control prevents a fast sender from overwhelming a slow receiver.

TCP uses a mechanism called the **Sliding Window**.

The receiver advertises how much data it can currently accept using its receive window (RWND).

### Simple Example

Imagine:

- Sender can transmit 100 units of data.
- Receiver can currently accept only 30 units.

The sender adjusts its transmission according to the receiver's advertised window.

```mermaid
flowchart TD
    A["🚀 Fast Sender"] --> B["TCP Sliding Window"]
    B --> C["📥 Receiver Buffer"]
    C --> D["Receiver Advertises Available Space"]
    D --> B

    classDef sender fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef control fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef receiver fill:#15803d,color:#fff,stroke:#166534

    class A sender
    class B control
    class C,D receiver
```

📌 Flow Control protects the receiver from receiving more data than it can handle.

---

## 8. TCP Congestion Control

Flow Control protects the receiver.

But what protects the network from too much traffic?

That's where **Congestion Control** comes in.

Congestion happens when too much data enters the network, causing delays and packet loss.

TCP adjusts its sending rate according to network conditions.

Two important concepts are:

- **CWND (Congestion Window):** Controls how much unacknowledged data TCP can have in the network.
- **RWND (Receive Window):** Represents how much additional data the receiver can accept.

The sender's usable sending window is generally limited by the smaller of these two values.

```mermaid
flowchart TD
    A["TCP Sender"] --> B["Sending Limit"]
    C["RWND<br/>Receiver Capacity"] --> B
    D["CWND<br/>Network Capacity Estimate"] --> B
    B --> E["Controlled Data Transmission"]

    classDef source fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef control fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef result fill:#15803d,color:#fff,stroke:#166534

    class A,C,D source
    class B control
    class E result
```

TCP congestion-control algorithms use techniques such as:

- Slow Start
- Congestion Avoidance
- Fast Recovery

These techniques help TCP respond to changing network conditions.

---

## 9. TCP Connection Termination (Four-Way Handshake)

After communication is complete, TCP closes the connection.

A common graceful TCP connection termination uses four messages:

1. FIN
2. ACK
3. FIN
4. ACK

### Step-by-Step Working

**Step 1: FIN**

The client sends FIN to indicate that it has finished sending data.

**Step 2: ACK**

The server acknowledges the client's FIN.

**Step 3: FIN**

When the server is ready to close its sending side, it sends its own FIN.

**Step 4: ACK**

The client acknowledges the server's FIN.

The connection is then closed after the required TCP state transitions.

### Diagram

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🌐 Server

    C->>S: 1. FIN
    S->>C: 2. ACK
    S->>C: 3. FIN
    C->>S: 4. ACK

    Note over C,S: Connection gracefully closed
```

📌 TCP connection termination can take four steps because each direction of communication is closed independently.

---

## 10. TCP Header

TCP adds a header to application data before passing it to the Network Layer.

The header contains important information needed for communication.

### Important TCP Header Fields

| Field | Purpose |
|---|---|
| Source Port | Identifies the sending application |
| Destination Port | Identifies the receiving application |
| Sequence Number | Identifies the position of data bytes |
| Acknowledgement Number | Indicates the next expected byte |
| Header Length | Specifies the TCP header size |
| Flags | Controls connection and communication |
| Window Size | Advertises the receiver's available capacity |
| Checksum | Helps detect errors in the TCP segment |
| Urgent Pointer | Supports urgent-data indication when used |

### Important TCP Flags

| Flag | Meaning |
|---|---|
| SYN | Establishes a connection |
| ACK | Acknowledgement field is valid |
| FIN | Gracefully closes a connection |
| RST | Resets a connection |
| PSH | Requests prompt delivery of buffered data to the application |
| URG | Indicates urgent data |

📌 A basic TCP header is 20 bytes. Options can make it larger, up to 60 bytes.

---

## 11. Where is TCP Used?

TCP is commonly used when reliable, ordered data delivery is important.

Examples:

| Application | Common Use |
|---|---|
| Web browsing | HTTP/1.1 and HTTP/2 |
| Email | SMTP, IMAP, POP3 |
| File Transfer | FTP |
| Remote Login | SSH |

*Note: HTTP/3 uses QUIC over UDP rather than TCP.*

---

## 🧠 Quick Revision

- **TCP:** Transmission Control Protocol.
- **Layer:** Transport Layer (Layer 4).
- **Type:** Connection-oriented.
- **Reliability:** Provides reliable and ordered byte-stream delivery.
- **Handshake:** SYN → SYN-ACK → ACK.
- **Termination:** Commonly FIN → ACK → FIN → ACK.
- **Sequence Number:** Tracks the position of bytes.
- **ACK:** Confirms received data and indicates the next expected byte.
- **Retransmission:** Sends missing data again.
- **Flow Control:** Protects the receiver.
- **Congestion Control:** Helps prevent network overload.
- **Header:** Minimum 20 bytes.

### Remember the TCP Story

🤝 First, TCP establishes a connection.

📦 Then, it transfers data reliably.

🔍 It tracks data using sequence numbers and acknowledgements.

🔁 If required, it retransmits missing data.

👋 Finally, it closes the connection.

**TCP = Reliable + Ordered + Connection-Oriented Communication.**

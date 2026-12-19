
# 🚚 Transport Layer and Its Functions

## 1. What is the Transport Layer?

The **Transport Layer** is the 4th layer of the OSI Model.

Its main responsibility is to provide **process-to-process communication** between applications running on different devices.

Think of it like this:

Imagine you order a parcel.

- Network Layer ensures the parcel reaches the correct building.
- Transport Layer ensures it reaches the correct room or person inside that building.

Similarly:

- **Network Layer:** Delivers data to the correct device.
- **Transport Layer:** Delivers data to the correct application on that device.

📌 In simple words, the Network Layer handles device-to-device delivery, while the Transport Layer handles application-to-application delivery.

---

## 2. Where Does the Transport Layer Work?

Consider your laptop running three applications:

- 🌐 Chrome
- 🎮 An online game
- 💬 WhatsApp

All three applications may use the internet simultaneously.

But how does incoming data reach the correct application?

The Transport Layer solves this problem using **Port Numbers**.

```mermaid
flowchart TD
    A["🌐 Internet"] --> B["💻 Your Laptop"]
    B --> C["🚚 Transport Layer"]
    C --> D["🌐 Chrome"]
    C --> E["🎮 Online Game"]
    C --> F["💬 WhatsApp"]

    classDef internet fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef transport fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef app fill:#15803d,color:#fff,stroke:#166534

    class A,B internet
    class C transport
    class D,E,F app
```

The Transport Layer identifies which application should receive the incoming data.

---

## 3. Main Functions of the Transport Layer

### 1️⃣ Segmentation and Reassembly

Imagine sending a large file of 100 MB over the internet.

Sending the entire file as one huge piece would be inconvenient.

So, the Transport Layer divides the data into smaller pieces called **segments** (in TCP).

At the receiving end, these pieces can be reassembled into the original data.

```mermaid
flowchart TD
    A["📄 Large Data"] --> B["🚚 Segmentation"]
    B --> C["Segment 1"]
    B --> D["Segment 2"]
    B --> E["Segment 3"]

    C --> F["🌐 Network"]
    D --> F
    E --> F

    F --> G["🔧 Reassembly"]
    G --> H["📄 Original Data"]

    classDef data fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef process fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef result fill:#15803d,color:#fff,stroke:#166534

    class A,C,D,E,F data
    class B,G process
    class H result
```

**Remember:** TCP commonly uses the term *segment*, while UDP uses *datagram*.

### 2️⃣ Port Addressing

An IP address identifies a device, but it does not identify the particular application running on that device.

For this purpose, the Transport Layer uses **Port Numbers**.

Example:

| Application / Service | Common Port |
|---|---:|
| HTTP | 80 |
| HTTPS | 443 |
| FTP | 21 |
| DNS | 53 |

A port number helps the operating system deliver received data to the appropriate application or service.

📌 Port numbers are 16-bit values, ranging from 0 to 65535.

### 3️⃣ Multiplexing

Multiplexing means collecting data from multiple applications and sending it through the network using the Transport Layer.

Imagine Chrome, WhatsApp and a game all sending data at the same time.

The Transport Layer handles data from these different applications and passes it to the Network Layer.

```mermaid
flowchart TD
    A["🌐 Chrome"] --> D["🚚 Transport Layer"]
    B["💬 WhatsApp"] --> D
    C["🎮 Online Game"] --> D

    D --> E["📦 Network Layer"]
    E --> F["🌍 Internet"]

    classDef app fill:#15803d,color:#fff,stroke:#166534
    classDef layer fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8

    class A,B,C app
    class D layer
    class E,F network
```

### 4️⃣ Demultiplexing

Demultiplexing is the opposite of multiplexing.

When data arrives at the destination, the Transport Layer checks the port information and delivers it to the correct application.

Example:

- Chrome receives its data.
- WhatsApp receives its data.
- The game receives its data.

```mermaid
flowchart TD
    A["🌍 Internet"] --> B["🚚 Transport Layer"]
    B --> C["🌐 Chrome"]
    B --> D["💬 WhatsApp"]
    B --> E["🎮 Online Game"]

    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef layer fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef app fill:#15803d,color:#fff,stroke:#166534

    class A network
    class B layer
    class C,D,E app
```

### 5️⃣ Connection Control

The Transport Layer can provide two types of communication services:

**A. Connection-Oriented Communication**

- A connection is established before data transfer.
- Data is transferred through that connection.
- The connection is closed after communication.

Example: TCP.

**B. Connectionless Communication**

- No connection setup is required before sending data.
- Data can be sent independently.
- Delivery and ordering are not guaranteed by the protocol.

Example: UDP.

### 6️⃣ Flow Control

Flow Control manages the speed of data transmission so that the receiver is not overwhelmed by incoming data.

Imagine:

- Sender can transmit 100 pieces of data per second.
- Receiver can process only 30 pieces per second.

Without flow control, the receiver may struggle to handle the incoming data.

TCP uses flow-control mechanisms to manage this difference.

### 7️⃣ Error Control and Reliable Delivery

Data can sometimes be lost, duplicated or received in the wrong order.

TCP provides reliability using mechanisms such as:

- Sequence Numbers
- Acknowledgements (ACK)
- Retransmission
- Error detection

These mechanisms help TCP deliver data reliably and in order.

📌 Important: Not every Transport Layer protocol provides reliable delivery. UDP does not provide built-in retransmission or ordering guarantees.

### 8️⃣ Congestion Control

Congestion occurs when too much data enters a network and the network cannot handle it efficiently.

TCP uses congestion-control mechanisms to adjust its sending rate according to network conditions.

📌 Flow Control protects the receiver, whereas Congestion Control helps prevent overloading the network.

---

## 4. Two Important Transport Layer Protocols

The Transport Layer mainly uses two important protocols:

| TCP | UDP |
|---|---|
| Transmission Control Protocol | User Datagram Protocol |
| Connection-oriented | Connectionless |
| Reliable delivery | No built-in delivery guarantee |
| Maintains data order | No built-in ordering guarantee |
| Has flow and congestion control | No built-in flow or congestion control |

We will study both protocols separately in the next files.

---

## 5. Transport Layer vs Network Layer

This is one of the most important differences to understand.

| Network Layer | Transport Layer |
|---|---|
| OSI Layer 3 | OSI Layer 4 |
| Provides host-to-host delivery | Provides process-to-process delivery |
| Uses IP addresses | Uses port numbers |
| Handles routing and forwarding | Handles segmentation and transport services |
| Main protocol: IP | Main protocols: TCP and UDP |

### Visual Understanding

```mermaid
flowchart TD
    A["💻 Sender Device"] --> B["🚚 Transport Layer"]
    B --> C["🌐 Network Layer"]
    C --> D["🌍 Internet"]
    D --> E["🌐 Network Layer"]
    E --> F["🚚 Transport Layer"]
    F --> G["💻 Receiver Application"]

    classDef transport fill:#9333ea,color:#fff,stroke:#7e22ce
    classDef network fill:#2563eb,color:#fff,stroke:#1d4ed8
    classDef device fill:#15803d,color:#fff,stroke:#166534

    class A,G device
    class B,F transport
    class C,D,E network
```

---

## 6. Complete Transport Layer Working

Let's understand everything through one simple example.

You open Chrome and visit a website.

1. Chrome generates application data.
2. The Transport Layer receives the data.
3. It uses TCP or another suitable transport protocol.
4. Port numbers identify the communicating applications.
5. Data is divided into smaller units when required.
6. The Network Layer adds IP addressing information.
7. Data travels through the internet.
8. At the destination, the Transport Layer processes the received data.
9. The data is delivered to the correct application.

---

## 🧠 Quick Revision

- **Layer:** 4th layer of the OSI Model.
- **Main responsibility:** Process-to-process communication.
- **Addressing:** Port Numbers.
- **TCP data unit:** Segment.
- **UDP data unit:** Datagram.
- **Main protocols:** TCP and UDP.
- **Important functions:** Segmentation, reassembly, multiplexing, demultiplexing, connection control, flow control and error control (depending on protocol).

### Remember This Concept

**Network Layer = Which device?**

**Transport Layer = Which application?**

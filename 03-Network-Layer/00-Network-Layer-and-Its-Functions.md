
# 🌐 Network Layer and Its Functions

## 1. 🚀 Introduction to Network Layer

The **Network Layer** is the 3rd layer (Layer 3) of the OSI Model.

Its main responsibility is to deliver data packets from a source device to a destination device across different networks.

### 🏙️ Understand Through a Story

Imagine you want to send a parcel from **Rairangpur to Delhi**.

Your parcel may travel through:

1. Rairangpur delivery centre
2. Bhubaneswar transport hub
3. Kolkata transport hub
4. Delhi delivery centre
5. Final destination

The parcel passes through multiple locations before reaching its destination.

Computer networks work in a similar way.

```mermaid
flowchart LR
    A["💻 Source<br/>Rairangpur"] --> B["📡 Router 1<br/>Local Network"]
    B --> C["🌐 Router 2<br/>Bhubaneswar"]
    C --> D["🌐 Router 3<br/>Kolkata"]
    D --> E["🌐 Router 4<br/>Delhi"]
    E --> F["🖥️ Destination"]

    classDef device fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef router fill:#14532d,color:#fff,stroke:#4ade80
    class A,F device
    class B,C,D,E router
```

Here:

- Source = Device sending data.
- Destination = Device receiving data.
- Routers = Devices that forward packets between networks.
- Network Layer = Helps packets reach the correct destination network.

**Remember:** Data Link Layer handles delivery over a local link, while Network Layer handles delivery across interconnected networks.

---

## 2. 📦 What is a Packet?

At the Network Layer, data is handled in the form of **Packets**.

When data comes from the Transport Layer, the Network Layer adds its own header containing information such as:

- Source IP Address
- Destination IP Address
- Other control information

This process is called **Encapsulation**.

```text
        Network Layer
              |
              v
    ┌───────────────────────┐
    │     IP Header         │
    ├───────────────────────┤
    │     Data              │
    └───────────────────────┘
              |
              v
         IP Packet
```

A packet contains the information required for network-level delivery.

---

## 3. 🎯 Main Functions of Network Layer

Let's understand its important responsibilities.

### A. Logical Addressing (IP Addressing)

Every device communicating over an IP network uses an IP address.

An IP address helps identify the source and destination at the network level.

Example:

```text
Source IP:      192.168.1.10
Destination IP: 8.8.8.8
```

Think of an IP address like a postal address that helps identify where a parcel should go.

The Network Layer uses IP addresses to support communication between different networks.

### B. Routing

Routing means selecting a suitable path for packets to travel from source to destination.

Example:

A packet travelling from India to the USA may pass through several routers and networks.

```mermaid
flowchart TD
    A["💻 Source"] --> B["Router A"]
    B --> C["Router B"]
    B --> D["Router C"]
    C --> E["Router D"]
    D --> E
    E --> F["🖥️ Destination"]

    classDef source fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef router fill:#854d0e,color:#fff,stroke:#facc15
    classDef dest fill:#14532d,color:#fff,stroke:#4ade80

    class A source
    class F dest
    class B,C,D,E router
```

Different routes may be available. Routing mechanisms help determine which path to use.

### C. Packet Forwarding

Routing and forwarding are related but different.

- **Routing:** Determines which path should be used.
- **Forwarding:** Moves a packet from a router's incoming interface to the appropriate outgoing interface.

Example:

A router receives a packet and checks its destination IP address.

It then checks its routing table and forwards the packet towards the next destination.

### D. Internetworking

Internetworking means connecting multiple independent networks so that devices can communicate with one another.

Example:

- College Wi-Fi network
- Office network
- Home network

Routers connect these networks and allow communication between them.

### E. Fragmentation

Sometimes a packet is too large for the next network link to carry.

The packet may need to be divided into smaller pieces. This is called **Fragmentation**.

These smaller pieces can be reassembled at the destination when the protocol and situation require it.

Note: IPv4 routers can fragment packets when permitted. IPv6 routers do not fragment packets; the source device handles fragmentation.

---

## 4. 🧠 Important Device – Router

A **Router** is a networking device that connects different networks and forwards packets between them.

Example:

Your home Wi-Fi router connects your home network to your Internet Service Provider's network.

### How Does a Router Work?

1. Receives an IP packet.
2. Reads the destination IP address.
3. Checks its routing table.
4. Selects the next hop or outgoing interface.
5. Forwards the packet.

```mermaid
flowchart TD
    A["📦 Incoming Packet"] --> B["Read Destination IP"]
    B --> C["Check Routing Table"]
    C --> D["Select Next Hop"]
    D --> E["Forward Packet"]

    classDef start fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef process fill:#854d0e,color:#fff,stroke:#facc15
    classDef end fill:#14532d,color:#fff,stroke:#4ade80

    class A start
    class B,C,D process
    class E end
```

### Router vs Switch

| Feature | Switch | Router |
|---|---|---|
| OSI Layer | Layer 2 | Layer 3 |
| Main Address | MAC Address | IP Address |
| Main Purpose | Connects devices in a LAN | Connects different networks |
| Forwarding | Frames | Packets |

Note: Some modern switches also perform Layer 3 routing.

---

## 5. 🔄 Network Layer in the OSI Model

Let's understand how the Network Layer works with other layers.

```mermaid
flowchart TD
    A["Application Layer<br/>User Data"] --> B["Transport Layer<br/>Segments"]
    B --> C["Network Layer<br/>Packets"]
    C --> D["Data Link Layer<br/>Frames"]
    D --> E["Physical Layer<br/>Bits"]

    classDef app fill:#7c2d12,color:#fff,stroke:#fb923c
    classDef transport fill:#7e22ce,color:#fff,stroke:#c084fc
    classDef network fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef link fill:#14532d,color:#fff,stroke:#4ade80
    classDef physical fill:#854d0e,color:#fff,stroke:#facc15

    class A app
    class B transport
    class C network
    class D link
    class E physical
```

Each layer has a different responsibility:

| Layer | Data Unit | Main Responsibility |
|---|---|---|
| Transport | Segment | End-to-end transport |
| Network | Packet | Communication across networks |
| Data Link | Frame | Delivery over a local link |
| Physical | Bits | Transmission of raw bits |

---

## 6. 🌍 Real-Life Example: Opening a Website

Suppose you open `www.google.com`.

What happens at the Network Layer?

1. Your device prepares an IP packet.
2. The packet contains the destination IP address of the server.
3. Your router receives the packet.
4. The router checks its routing table.
5. It forwards the packet towards the next network.
6. Multiple routers may forward it along the way.
7. The packet eventually reaches the destination network.

```mermaid
flowchart LR
    A["💻 Your Device"] --> B["🏠 Home Router"]
    B --> C["🌐 ISP Router"]
    C --> D["🌍 Internet Routers"]
    D --> E["🖥️ Google Server"]

    classDef user fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef network fill:#854d0e,color:#fff,stroke:#facc15
    classDef server fill:#14532d,color:#fff,stroke:#4ade80

    class A user
    class B,C,D network
    class E server
```

This is how the Network Layer helps data travel across multiple networks.

---

## 7. 📌 Important Terms

| Term | Meaning |
|---|---|
| IP Address | Logical address used for network communication |
| Packet | Network Layer data unit |
| Router | Device that forwards packets between networks |
| Routing | Selecting a path for packets |
| Forwarding | Sending packets towards the next hop |
| Internetworking | Connecting multiple networks |
| Fragmentation | Dividing a packet into smaller pieces |

---

## 🎯 Final Understanding

Think of the Network Layer as the **navigation system of the Internet**.

- IP Addressing → Identifies source and destination.
- Routing → Finds a suitable path.
- Forwarding → Moves packets to the next hop.
- Internetworking → Connects different networks.
- Fragmentation → Handles packets that are too large for a link.

**One simple line to remember:**

The Network Layer is responsible for logical addressing and delivering packets across interconnected networks.

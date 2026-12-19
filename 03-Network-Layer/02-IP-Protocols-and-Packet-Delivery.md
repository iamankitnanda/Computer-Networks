
# 📦 IP Protocols and Packet Delivery

## 1. 🌐 What is the Internet Protocol (IP)?

The **Internet Protocol (IP)** is a Network Layer protocol responsible for addressing and forwarding packets from a source to a destination across interconnected networks.

Think of IP as a postal delivery system.

- IP Address → Destination address.
- IP Packet → Parcel.
- Router → Delivery centre.
- Routing → Choosing a path.

IP provides a best-effort delivery service. This means it does not guarantee that every packet will arrive, arrive only once, or arrive in the original order.

### How IP Packet Delivery Works

```mermaid
flowchart LR
    A["💻 Source Device"] --> B["🏠 Router"]
    B --> C["🌐 Internet Router"]
    C --> D["🌍 Destination Router"]
    D --> E["🖥️ Destination Device"]

    classDef device fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef router fill:#14532d,color:#fff,stroke:#4ade80

    class A,E device
    class B,C,D router
```

Each router examines the destination IP address and forwards the packet towards the next hop.

---

# 2. 📋 IPv4 Packet Structure

An IPv4 packet contains two main parts:

1. Header
2. Data (Payload)

The header contains information required for packet delivery.

### IPv4 Header Format

```text
  0                   15                  31
  +-------------------+-------------------+
  | Version |   IHL   | DSCP/ECN          |
  +-------------------+-------------------+
  | Total Length                          |
  +---------------------------------------+
  | Identification | Flags | Fragment Off.|
  +---------------------------------------+
  | TTL             | Protocol | Checksum |
  +---------------------------------------+
  | Source IP Address                     |
  +---------------------------------------+
  | Destination IP Address                |
  +---------------------------------------+
  | Options (if any) + Padding            |
  +---------------------------------------+
  | Data / Payload                        |
  +---------------------------------------+
```

### Important IPv4 Header Fields

| Field | Purpose |
|---|---|
| Version | Identifies IP version (IPv4 = 4) |
| IHL | Specifies IPv4 header length |
| Total Length | Total size of the IP packet |
| Identification | Helps identify fragments of a packet |
| Flags | Controls fragmentation behaviour |
| Fragment Offset | Identifies fragment position |
| TTL | Limits packet lifetime |
| Protocol | Identifies the next-layer protocol |
| Header Checksum | Checks IPv4 header integrity |
| Source IP | Address of sender |
| Destination IP | Address of receiver |

### Important Fields Explained

**A. TTL (Time To Live)**

TTL prevents packets from travelling endlessly in routing loops.

Every router that forwards an IPv4 packet decreases its TTL by at least 1.

```text
Packet reaches Router 1
TTL = 64

Packet reaches Router 2
TTL = 63

Packet reaches Router 3
TTL = 62
```

When TTL reaches zero, the packet is discarded.

**B. Protocol Field**

This field identifies which protocol should receive the packet's payload.

Examples:

| Protocol Number | Protocol |
|---|---|
| 1 | ICMP |
| 6 | TCP |
| 17 | UDP |

**C. Source and Destination IP**

These fields identify where the packet came from and where it is going.

---

# 3. 📡 ARP (Address Resolution Protocol)

Imagine your laptop wants to send data to another device on the same local network.

You know the destination's IP address, but Ethernet communication also needs the destination MAC address.

How does your laptop find it?

The answer is **ARP**.

ARP stands for Address Resolution Protocol.

It is used in IPv4 networks to discover the MAC address associated with an IPv4 address on the local network.

### How ARP Works

Suppose:

```text
Your Laptop:
IP  = 192.168.1.10
MAC = AA:AA:AA:AA:AA:AA

Destination:
IP  = 192.168.1.20
MAC = Unknown
```

Your laptop broadcasts an ARP Request:

"Who has 192.168.1.20? Tell 192.168.1.10."

The destination device replies with its MAC address.

### ARP Working Diagram

```mermaid
sequenceDiagram
    participant A as Laptop A
    participant B as Laptop B
    A->>B: ARP Request (Broadcast)
    Note over B: Checks its own IP
    B-->>A: ARP Reply (My MAC is BB:BB...)
    Note over A: Stores IP-to-MAC mapping
    A->>B: Sends Ethernet Frame
```

### ARP Request vs ARP Reply

| ARP Request | ARP Reply |
|---|---|
| Usually broadcast | Usually unicast |
| Asks for a MAC address | Provides the MAC address |
| Sent by the device needing the mapping | Sent by the device owning the IP |

### Important Points

- ARP is used with IPv4.
- ARP resolves an IPv4 address into a MAC address.
- ARP requests are generally broadcast on the local network.
- Devices maintain an ARP cache to store recently learned mappings.

**Note:** IPv6 does not use ARP. It uses Neighbor Discovery Protocol (NDP).

---

# 4. 🏷️ DHCP (Dynamic Host Configuration Protocol)

Imagine joining your college Wi-Fi.

You connect your laptop, but you don't manually enter:

- IP Address
- Subnet Mask
- Default Gateway
- DNS Server

Still, the Internet works!

How?

The answer is **DHCP**.

DHCP automatically provides network configuration to devices.

### What Does DHCP Provide?

| Configuration | Purpose |
|---|---|
| IP Address | Identifies the device on the network |
| Subnet Mask / Prefix | Identifies the local network |
| Default Gateway | Provides a route outside the local network |
| DNS Server | Helps resolve domain names into IP addresses |

### DHCP Working – DORA Process

DHCP commonly uses four steps known as DORA.

1. Discover
2. Offer
3. Request
4. Acknowledge

### Story Example

Your laptop enters a Wi-Fi network and asks:

"Is there a DHCP server available?"

The DHCP server responds:

"Yes! You can use this IP address."

Your laptop requests that address, and the server confirms the allocation.

```mermaid
sequenceDiagram
    participant C as Client Laptop
    participant S as DHCP Server

    C->>S: 1. DHCP Discover
    S-->>C: 2. DHCP Offer
    C->>S: 3. DHCP Request
    S-->>C: 4. DHCP ACK
    Note over C: Client configures its network
```

### DORA Explained

| Step | Message | Meaning |
|---|---|---|
| 1 | Discover | Client searches for a DHCP server |
| 2 | Offer | Server offers network configuration |
| 3 | Request | Client requests the offered configuration |
| 4 | Acknowledge | Server confirms the lease |

### Important Points

- DHCP uses UDP.
- Server port = 67.
- Client port = 68.
- IP addresses are generally assigned for a limited lease period.
- DHCP can also provide other network settings.

---

# 5. 📩 ICMP (Internet Control Message Protocol)

Imagine you send a packet to a destination, but the destination cannot be reached.

How will the network inform you?

This is where **ICMP** is useful.

ICMP is used for network error reporting and diagnostic messages.

It works alongside IP.

### Common Uses of ICMP

1. Reporting that a destination is unreachable.
2. Reporting that a packet's TTL has expired.
3. Supporting network diagnostics.
4. Helping tools such as Ping and Traceroute.

### A. Ping

Ping checks whether a destination is reachable and measures round-trip time.

It uses ICMP Echo Request and Echo Reply messages.

```mermaid
sequenceDiagram
    participant A as Your Laptop
    participant B as Destination

    A->>B: ICMP Echo Request
    B-->>A: ICMP Echo Reply
    Note over A: Calculates Round-Trip Time
```

Example command:

```bash
ping google.com
```

If replies arrive, it indicates that the destination responded to the ping.

However, no reply does not always mean the destination is offline. Firewalls or network policies may block ICMP.

### B. Traceroute

Traceroute helps discover the routers (hops) along a packet's path towards a destination.

It commonly uses packets with gradually increasing TTL or Hop Limit values.

```text
Your Laptop
    |
    v
Hop 1 - Router A
    |
    v
Hop 2 - Router B
    |
    v
Hop 3 - Router C
    |
    v
Destination
```

Example commands:

Windows:

```bash
tracert google.com
```

Linux:

```bash
traceroute google.com
```

Traceroute helps identify where delays or routing problems may occur.

---

# 6. ✂️ IP Fragmentation

Imagine sending a large parcel through a transport system.

One transport vehicle may have a size limit. If the parcel is too large, it may need to be divided into smaller packages.

IP networks face a similar problem.

Different network links may support different maximum packet sizes.

This limit is called **MTU (Maximum Transmission Unit)**.

### What is MTU?

MTU is the maximum size of a network-layer packet that can be carried in one link-layer frame.

For standard Ethernet, the commonly used IP MTU is 1500 bytes.

### What is Fragmentation?

Fragmentation means dividing an IP packet into smaller fragments so that they can travel across a link with a smaller MTU.

```text
          Original Packet
        ┌─────────────────┐
        │ Header + Data   │
        └─────────────────┘
                 |
                 v
            Fragmentation
                 |
        +--------+--------+
        |        |        |
        v        v        v
      Part 1   Part 2   Part 3
        |        |        |
        +--------+--------+
                 |
                 v
          Reassembly at
          Destination
```

### IPv4 Fragmentation Fields

IPv4 uses three important header fields:

- Identification
- Flags
- Fragment Offset

These help the destination identify and arrange fragments.

### IPv4 vs IPv6 Fragmentation

| Feature | IPv4 | IPv6 |
|---|---|---|
| Router Fragmentation | Possible when permitted | Not performed by routers |
| Source Fragmentation | Supported | Supported using Fragment Extension Header |
| Reassembly | Destination | Destination |

In IPv6, routers send a Packet Too Big message when a packet exceeds the outgoing link's MTU. The source can then adjust the packet size.

---

# 7. 🔄 How These Protocols Work Together

Let's understand a complete example.

You connect your laptop to college Wi-Fi and open a website.

Several protocols work together:

```mermaid
flowchart TD
    A["💻 Connect Laptop to Wi-Fi"] --> B["DHCP"]
    B --> C["Receives IP Configuration"]
    C --> D["Need to Send an IP Packet"]
    D --> E["ARP"]
    E --> F["Finds Local Gateway MAC"]
    F --> G["IP Packet Forwarded"]
    G --> H["Routers Deliver Packet"]
    H --> I["ICMP Can Report Errors"]
    I --> J["🌍 Destination Network"]

    classDef start fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef protocol fill:#854d0e,color:#fff,stroke:#facc15
    classDef end fill:#14532d,color:#fff,stroke:#4ade80

    class A,J start
    class B,E,G,H,I protocol
    class C,D,F end
```

**Remember:** These protocols have different jobs. They cooperate, but they are not all performing the same function.

---

# 8. 📚 Quick Comparison of Important Protocols

| Protocol | Main Purpose |
|---|---|
| IP | Logical addressing and packet delivery |
| ARP | Resolves IPv4 addresses into MAC addresses |
| DHCP | Automatically provides IP configuration |
| ICMP | Error reporting and diagnostics |
| NDP | IPv6 neighbour discovery and related functions |

### Important Port / Protocol Details

| Protocol | Transport / Protocol | Port |
|---|---|---|
| DHCP Server | UDP | 67 |
| DHCP Client | UDP | 68 |
| ICMP | IP Protocol | No TCP/UDP port |
| ARP | Separate link-layer protocol | No TCP/UDP port |

---

# 🎯 Final Understanding

Think of network communication as a complete delivery process:

- **IP** → Provides addressing and packet delivery.
- **ARP** → Finds the local device's MAC address in IPv4.
- **DHCP** → Automatically configures devices.
- **ICMP** → Reports errors and helps diagnose networks.
- **MTU** → Defines the packet size limit of a link.
- **Fragmentation** → Divides oversized packets when required.

**One simple line to remember:**

IP delivers packets across networks, while supporting protocols such as ARP, DHCP and ICMP help devices communicate and diagnose network problems.

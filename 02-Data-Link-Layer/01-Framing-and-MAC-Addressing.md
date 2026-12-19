
# 📦 Framing and MAC Addressing

## 1. What is Framing?

Imagine you want to send 10 books to your friend.

Instead of sending all books as one unorganized collection, you pack them into separate boxes, label each box and send them.

Computer networks work similarly.

**Framing** is the process of dividing a continuous stream of bits into smaller organized units called **Frames**.

It is performed by the Data Link Layer.

Each frame contains control information along with the actual data.

### 🌍 Why Do We Need Framing?

The Physical Layer transmits bits as a continuous stream.

The receiver needs a way to identify:
- Where a frame starts.
- Where a frame ends.
- Who sent the frame.
- Who should receive it.
- Whether the frame contains transmission errors.

Framing helps organize this information.

### Structure of a Frame

A typical frame contains three main parts:

```mermaid id="f3rj8a"
flowchart LR
    A["Header"] --> B["Payload"] --> C["Trailer"]

    classDef head fill:#2874A6,color:#fff
    classDef payload fill:#148F77,color:#fff
    classDef trailer fill:#D35400,color:#fff

    class A head
    class B payload
    class C trailer
```

| Part | Purpose |
|---|---|
| Header | Contains control information such as addresses. |
| Payload | Contains the actual data being transmitted. |
| Trailer | May contain error-detection information. |

**Example:** In Ethernet, the header contains source and destination MAC addresses, while the Frame Check Sequence (FCS) in the trailer helps detect errors.

---

## 2. Types of Framing

How does a receiver identify the beginning and ending of a frame?

Different framing techniques solve this problem.

### 2.1 Character / Byte Count

In this method, a field in the frame header specifies the length of the frame.

The receiver reads the count and knows how many bytes belong to that frame.

```text
+-------------+------------------+
| Byte Count  |       Data       |
+-------------+------------------+
|      5      |   A B C D E      |
+-------------+------------------+
```

**Problem:** If the count field becomes corrupted, the receiver may lose track of frame boundaries.

### 2.2 Byte Stuffing

In this method, special bytes are used to mark the beginning and end of a frame.

But what if the same special byte appears inside the actual data?

A special escape byte is inserted before it. This is called **Byte Stuffing**.

```text
Original Data:
A  B  FLAG  C  D

After Byte Stuffing:
FLAG  A  B  ESC FLAG  C  D  FLAG
```

The receiver removes the extra escape byte during processing.

### 2.3 Bit Stuffing

Bit stuffing is similar to byte stuffing, but it operates on individual bits.

In protocols such as HDLC, a frame flag is represented by:

`01111110`

To prevent this pattern from accidentally appearing inside the data, the sender inserts a `0` after every sequence of five consecutive `1`s.

**Example:**

```text
Original Data:
01111110

After Bit Stuffing:
011111010
```

The receiver removes the inserted zero after detecting five consecutive ones in the appropriate data field.

### Comparison

| Method | Basic Idea |
|---|---|
| Byte Count | Specifies the frame length. |
| Byte Stuffing | Inserts escape bytes before special bytes in data. |
| Bit Stuffing | Inserts a 0 after five consecutive 1s. |

---

# 3. MAC Address (Media Access Control Address)

## What is a MAC Address?

A **MAC Address** is a link-layer address used to identify a network interface on a local network.

It is commonly represented using 48 bits (6 bytes).

Example:

`00:1A:2B:3C:4D:5E`

It is generally assigned to a network interface by its manufacturer, although software can sometimes override the address.

### MAC Address Structure

A traditional 48-bit MAC address has two main parts:

- First 24 bits: Organizationally Unique Identifier (OUI).
- Last 24 bits: Interface-specific identifier assigned under that OUI.

```text
Example: 00:1A:2B:3C:4D:5E

+-------------------+-------------------+
| First 24 Bits     | Last 24 Bits      |
| OUI               | Interface Part    |
+-------------------+-------------------+
| 00:1A:2B          | 3C:4D:5E          |
+-------------------+-------------------+
```

**Note:** This describes the traditional globally administered 48-bit MAC address format. Locally administered addresses can be assigned differently.

## Types of MAC Address

### 1. Unicast MAC Address

Identifies one specific destination network interface.

A frame sent to a unicast address is intended for one interface.

### 2. Multicast MAC Address

Identifies a group of network interfaces.

A frame can be delivered to multiple members of that group.

### 3. Broadcast MAC Address

Used to send a frame to all devices on the local Ethernet broadcast domain.

The broadcast MAC address is:

`FF:FF:FF:FF:FF:FF`

```mermaid id="k0m8ft"
flowchart TD
    A["MAC Address Types"] --> B["Unicast"]
    A --> C["Multicast"]
    A --> D["Broadcast"]

    B --> E["One Interface"]
    C --> F["Selected Group"]
    D --> G["All Devices in Broadcast Domain"]

    classDef main fill:#6C3483,color:#fff
    classDef type fill:#2874A6,color:#fff
    classDef target fill:#148F77,color:#fff

    class A main
    class B,C,D type
    class E,F,G target
```

---

# 4. MAC Address vs IP Address

Both addresses help devices communicate, but they perform different jobs.

Imagine sending a parcel from Odisha to Delhi.

- IP Address = Helps identify the destination across networks.
- MAC Address = Helps deliver a frame over the current local link.

| Feature | MAC Address | IP Address |
|---|---|---|
| Type | Link-layer address | Network-layer address |
| Layer | Layer 2 | Layer 3 |
| Purpose | Local link delivery | Communication across networks |
| Example | `00:1A:2B:3C:4D:5E` | `192.168.1.10` |
| Addressing | Commonly 48-bit Ethernet MAC | IPv4: 32-bit, IPv6: 128-bit |

**Important:** A packet may travel through multiple networks. At each routed link, the link-layer frame is replaced with a new frame containing the appropriate local source and destination addresses.

---

# 5. Ethernet

## What is Ethernet?

**Ethernet** is a widely used wired networking technology for Local Area Networks (LANs).

It defines how devices format and transmit frames over Ethernet networks.

Ethernet is standardized by IEEE 802.3.

### Main Features

- Uses MAC addresses.
- Transmits data using frames.
- Supports different transmission speeds.
- Commonly uses twisted-pair and fiber-optic cables.
- Widely used in homes, offices and data centers.

## Ethernet Frame Structure

An Ethernet frame contains several fields that help deliver and process data.

```text
+----------+-----+--------+--------+---------+-----+
|Preamble  | SFD | Dest   | Source | Type/   |Data |
|          |     | MAC    | MAC    | Length  |     |
+----------+-----+--------+--------+---------+-----+
|              Frame Check Sequence (FCS)           |
+---------------------------------------------------+
```

### Explanation of Fields

| Field | Purpose |
|---|---|
| Preamble | Helps the receiver synchronize with the incoming frame. |
| SFD | Marks the beginning of the frame. |
| Destination MAC | Identifies the intended destination. |
| Source MAC | Identifies the sender. |
| Type/Length | Identifies the upper-layer protocol or payload length, depending on the format. |
| Data | Carries the payload. |
| FCS | Helps detect transmission errors using CRC. |

**Important:** A standard Ethernet frame's MAC frame length is generally 64–1518 bytes, excluding the preamble and SFD. VLAN-tagged frames have additional length.

---

# 6. How Does an Ethernet Switch Work?

Imagine your computer lab has five computers connected to one switch.

When Computer A sends a frame to Computer C, the switch needs to know which port leads to Computer C.

It uses a **MAC Address Table**.

### How the Switch Learns MAC Addresses

1. Computer A sends a frame.
2. The switch reads the source MAC address.
3. It records the source MAC and the port on which the frame arrived.
4. When it receives a frame for a known destination, it forwards it through the associated port.

If the destination MAC is unknown, the switch generally floods the frame through other eligible ports in the same VLAN, except the incoming port.

### Example

```mermaid id="j9g4sv"
flowchart TD
    A["💻 Computer A"] --> S["🔀 Ethernet Switch"]
    S --> B["💻 Computer B"]
    S --> C["💻 Computer C"]
    S --> D["💻 Computer D"]

    A -. "Frame for Computer C" .-> S
    S -->|"Forward to learned port"| C

    classDef pc fill:#2471A3,color:#fff
    classDef sw fill:#148F77,color:#fff

    class A,B,C,D pc
    class S sw
```

### MAC Address Table Example

| MAC Address | Switch Port |
|---|---|
| AA:AA:AA:AA:AA:AA | Port 1 |
| BB:BB:BB:BB:BB:BB | Port 2 |
| CC:CC:CC:CC:CC:CC | Port 3 |

The switch uses this table to forward frames efficiently.

**Remember:** A switch learns source MAC addresses and uses its MAC table to forward frames.

---

# 7. Important Concepts

### Collision Domain

A collision domain is a network segment where simultaneous transmissions can interfere with each other.

In traditional shared Ethernet using hubs, connected devices share a collision domain.

A modern switch creates separate collision domains for its individual ports.

### Broadcast Domain

A broadcast domain is a logical network area in which a Layer 2 broadcast frame can be received by devices.

Routers normally separate broadcast domains.

VLANs can also divide a switched network into separate broadcast domains.

---

# 🧠 Final Concept Map

```mermaid id="v2ps5d"
flowchart TD
    A["📦 Framing and MAC Addressing"] --> B["Framing"]
    A --> C["MAC Address"]
    A --> D["Ethernet"]
    A --> E["Switching"]

    B --> F["Header + Payload + Trailer"]
    B --> G["Byte and Bit Stuffing"]

    C --> H["Unicast"]
    C --> I["Multicast"]
    C --> J["Broadcast"]

    D --> K["Ethernet Frame"]
    E --> L["MAC Address Table"]
    E --> M["Frame Forwarding"]

    classDef main fill:#6C3483,color:#fff
    classDef topic fill:#2471A3,color:#fff
    classDef detail fill:#148F77,color:#fff

    class A main
    class B,C,D,E topic
    class F,G,H,I,J,K,L,M detail
```

### ⭐ Remember

- Framing = Dividing data into organized frames.
- MAC Address = Identifies a network interface on a local link.
- Ethernet = Common wired LAN technology.
- FCS = Used for frame error detection.
- Switch = Learns MAC addresses and forwards frames.
- Unicast = One destination.
- Multicast = Selected group.
- Broadcast = All devices in the broadcast domain.


# 🌐 Networking Models

## 1. What is a Networking Model?

Imagine you want to send a parcel from Odisha to Delhi.

The parcel passes through different stages:
1. Packing the item.
2. Writing the receiver's address.
3. Transporting it through different locations.
4. Delivering it to the receiver.

Computer networks work in a similar way.

When data travels from one computer to another, several tasks must be performed. Instead of handling everything together, networking divides these tasks into different **layers**.

A Networking Model is a structured framework that explains how data is transmitted and received between devices through different layers.

### 🎯 Why Do We Need Networking Models?

Without a networking model, designing and maintaining communication between different devices would become complicated.

Networking models help us:

- 🧩 Divide complex communication into smaller tasks.
- 🌍 Allow devices from different manufacturers to communicate.
- 🔧 Make network troubleshooting easier.
- 📦 Standardize how data is transmitted.
- 🔄 Understand how data moves from one device to another.

---

# 2. Types of Networking Models

There are two major networking models:

```mermaid
flowchart TD
    A["🌐 Networking Models"] --> B["OSI Model"]
    A --> C["TCP/IP Model"]

    B --> D["7 Layers"]
    C --> E["4 Layers"]

    classDef main fill:#6C3483,color:#fff,stroke:#512E5F
    classDef osi fill:#2471A3,color:#fff,stroke:#154360
    classDef tcp fill:#148F77,color:#fff,stroke:#0E6251

    class A main
    class B,D osi
    class C,E tcp
```

| Feature | OSI Model | TCP/IP Model |
|---|---|---|
| Full Form | Open Systems Interconnection | Transmission Control Protocol / Internet Protocol |
| Developed by | ISO | DARPA / US Department of Defense research |
| Number of Layers | 7 | 4 (common teaching model) |
| Nature | Reference model | Practical protocol suite and model |
| Usage | Understanding and designing networks | Real-world internet communication |

---

# 3. OSI Model (Open Systems Interconnection)

## 🧠 What is the OSI Model?

The OSI Model is a **7-layer reference model** that explains how data travels from one computer to another over a network.

It was developed by the International Organization for Standardization (ISO).

Each layer performs a specific task and passes information to the next layer.

### 🏢 Real-Life Analogy: Sending a Parcel

Think of sending a parcel to someone:

- Application: You decide what you want to send.
- Presentation: The item is prepared and packaged.
- Session: A communication session is established.
- Transport: The parcel is divided into manageable shipments.
- Network: The destination address and route are determined.
- Data Link: The parcel is handled across the current delivery link.
- Physical: The parcel is physically transported.

This is only an analogy, but it helps us understand why communication is divided into layers.

## 🔥 The Seven Layers of OSI Model

```mermaid
flowchart TB
    A["7️⃣ Application Layer<br/>Network services for applications"] 
    B["6️⃣ Presentation Layer<br/>Translation, encryption, compression"]
    C["5️⃣ Session Layer<br/>Manages communication sessions"]
    D["4️⃣ Transport Layer<br/>End-to-end delivery"]
    E["3️⃣ Network Layer<br/>Logical addressing and routing"]
    F["2️⃣ Data Link Layer<br/>Frames and MAC addressing"]
    G["1️⃣ Physical Layer<br/>Transmission of raw bits"]

    A --> B --> C --> D --> E --> F --> G

    classDef l7 fill:#8E44AD,color:#fff,stroke:#6C3483
    classDef l6 fill:#2874A6,color:#fff,stroke:#1B4F72
    classDef l5 fill:#148F77,color:#fff,stroke:#0E6251
    classDef l4 fill:#D35400,color:#fff,stroke:#A04000
    classDef l3 fill:#CA6F1E,color:#fff,stroke:#935116
    classDef l2 fill:#C0392B,color:#fff,stroke:#922B21
    classDef l1 fill:#566573,color:#fff,stroke:#2C3E50

    class A l7
    class B l6
    class C l5
    class D l4
    class E l3
    class F l2
    class G l1
```

Let's understand every layer.

---

## 7️⃣ Layer 7: Application Layer

### What is it?

The Application Layer is the topmost layer of the OSI Model.

It provides network services to applications that users interact with.

It acts as the interface between network communication and application software.

### Examples

- 🌐 HTTP / HTTPS – Accessing websites.
- 📧 SMTP – Sending emails.
- 📥 FTP – File transfer.
- 🌍 DNS – Finding the IP address associated with a domain name.

### Real-Life Example

When you open a website:

1. You enter `www.google.com` in your browser.
2. The browser uses application-layer protocols such as HTTP or HTTPS to communicate with the web server.
3. The requested webpage is received.

**Remember:** Application Layer = Network services used by applications.

---

## 6️⃣ Layer 6: Presentation Layer

### What is it?

The Presentation Layer is responsible for making data understandable and suitable for communication between systems.

It mainly performs three functions:

1. **Translation:** Converts data into a suitable format.
2. **Encryption / Decryption:** Protects information by transforming it into an encoded form and restoring it for an authorized receiver.
3. **Compression / Decompression:** Reduces data size to make transmission more efficient.

### Examples

| Function | Example |
|---|---|
| Translation | Character encoding such as UTF-8 |
| Encryption | Data encryption |
| Compression | JPEG, PNG, compressed data formats |

### Real-Life Example

Suppose you send a photo to your friend.

- The image is represented in a suitable format.
- It may be compressed to reduce its size.
- Encryption can protect it during transmission.

**Remember:** Presentation Layer = Translation + Encryption + Compression.

---

## 5️⃣ Layer 5: Session Layer

### What is it?

The Session Layer manages communication sessions between two devices or applications.

A session means an organized communication relationship between systems.

### Main Functions

- Establishes communication sessions.
- Maintains active sessions.
- Coordinates communication.
- Terminates sessions when communication is finished.
- May provide synchronization and recovery points.

### Real-Life Example

Imagine attending an online meeting.

- A communication session is established.
- The meeting continues while participants communicate.
- The session ends when the meeting is closed.

**Remember:** Session Layer = Establish + Manage + Terminate sessions.

---

## 4️⃣ Layer 4: Transport Layer

### What is it?

The Transport Layer provides end-to-end data delivery between applications running on different devices.

It divides application data into smaller units and helps deliver them to the correct application.

### Main Functions

- Segmentation: Divides large data into smaller segments.
- Reassembly: Combines received segments.
- Port addressing: Identifies the destination application.
- Flow control: Helps prevent a sender from overwhelming a receiver.
- Error recovery: Provides reliability when supported by the protocol.

### Important Protocols

| Protocol | Description |
|---|---|
| TCP | Reliable, connection-oriented transport |
| UDP | Connectionless transport with lower overhead |

### TCP vs UDP

**TCP (Transmission Control Protocol)**

- Reliable delivery.
- Uses acknowledgements and retransmissions.
- Maintains data order.
- Commonly used for web communication and file transfers.

**UDP (User Datagram Protocol)**

- Does not guarantee delivery or ordering.
- Has lower protocol overhead.
- Useful for real-time applications where speed matters.

### Real-Life Example

Imagine sending a large document.

The document is divided into smaller pieces. TCP can track those pieces and arrange reliable delivery.

**Remember:** Transport Layer = End-to-end delivery + Port numbers.

---

## 3️⃣ Layer 3: Network Layer

### What is it?

The Network Layer is responsible for logical addressing and routing.

It determines how packets can travel from the source network to the destination network.

### Main Functions

- Logical addressing using IP addresses.
- Routing packets between networks.
- Selecting suitable paths.
- Forwarding packets toward their destinations.

### Important Protocols

- IP (Internet Protocol)
- ICMP (Internet Control Message Protocol)

### Important Device

**Router:** A router forwards packets between different networks using network-layer information.

### Real-Life Example

Suppose you send a message from Odisha to Delhi.

The Network Layer uses IP addressing and routing to help the packet travel across different networks toward Delhi.

**Remember:** Network Layer = IP Address + Routing.

---

## 2️⃣ Layer 2: Data Link Layer

### What is it?

The Data Link Layer provides communication between directly connected devices over a particular network link.

It organizes bits into frames and uses MAC addressing for local delivery.

### Main Functions

- Framing: Organizes data into frames.
- MAC addressing: Identifies interfaces on a local network.
- Error detection: Detects certain transmission errors.
- Media access control: Coordinates access to shared transmission media where required.

### Important Concepts

**MAC Address:** A link-layer address used to identify a network interface on a local network.

**Frame:** The data unit handled by the Data Link Layer.

### Important Devices

- Switch
- Bridge

### Real-Life Example

Suppose your laptop sends data to a printer connected to the same local network.

The Data Link Layer helps deliver frames across the local network to the intended interface.

**Remember:** Data Link Layer = Frames + MAC Address + Local Link Delivery.

---

## 1️⃣ Layer 1: Physical Layer

### What is it?

The Physical Layer is the lowest layer of the OSI Model.

It deals with transmitting raw bits (0s and 1s) through a physical transmission medium.

### Main Functions

- Transmits raw bits.
- Defines electrical, optical and radio signal characteristics.
- Defines physical connectors and interfaces.
- Specifies transmission speed and physical media characteristics.

### Examples

- Ethernet cables
- Fiber-optic cables
- Radio signals
- Hubs and repeaters

### Real-Life Example

When you connect your laptop to a router using an Ethernet cable, the Physical Layer deals with the signals carrying bits through that cable.

**Remember:** Physical Layer = Signals + Media + Raw Bits.

---

# 4. Data Flow in the OSI Model

Now let's understand something very interesting.

When you send a message from your computer, data travels from the top layer to the bottom layer.

When the receiver gets it, data travels from the bottom layer to the top layer.

This process is called **Encapsulation and Decapsulation**.

## 📤 Encapsulation (Sender Side)

Encapsulation means adding the necessary control information to data as it moves down the layers.

```mermaid
flowchart TD
    A["Application Layer<br/>DATA"] --> B["Presentation Layer<br/>DATA"]
    B --> C["Session Layer<br/>DATA"]
    C --> D["Transport Layer<br/>SEGMENT"]
    D --> E["Network Layer<br/>PACKET"]
    E --> F["Data Link Layer<br/>FRAME"]
    F --> G["Physical Layer<br/>BITS"]

    classDef data fill:#8E44AD,color:#fff
    classDef segment fill:#2874A6,color:#fff
    classDef packet fill:#148F77,color:#fff
    classDef frame fill:#D35400,color:#fff
    classDef bits fill:#566573,color:#fff

    class A,B,C data
    class D segment
    class E packet
    class F frame
    class G bits
```

### Data Units (PDU)

| Layer | Data Unit |
|---|---|
| Application | Data |
| Presentation | Data |
| Session | Data |
| Transport | Segment (TCP) / Datagram (UDP) |
| Network | Packet |
| Data Link | Frame |
| Physical | Bits |

## 📥 Decapsulation (Receiver Side)

Decapsulation is the reverse process.

The receiver removes and processes the relevant layer information as data moves upward.

```mermaid
flowchart BT
    A["Physical Layer<br/>BITS"] --> B["Data Link Layer<br/>FRAME"]
    B --> C["Network Layer<br/>PACKET"]
    C --> D["Transport Layer<br/>SEGMENT"]
    D --> E["Session Layer<br/>DATA"]
    E --> F["Presentation Layer<br/>DATA"]
    F --> G["Application Layer<br/>DATA"]

    classDef bits fill:#566573,color:#fff
    classDef frame fill:#D35400,color:#fff
    classDef packet fill:#148F77,color:#fff
    classDef segment fill:#2874A6,color:#fff
    classDef data fill:#8E44AD,color:#fff

    class A bits
    class B frame
    class C packet
    class D segment
    class E,F,G data
```

### Complete Communication Flow

```mermaid
flowchart LR
    A["💻 Sender"] --> B["Encapsulation<br/>Layers 7 → 1"]
    B --> C["🌐 Network"]
    C --> D["Decapsulation<br/>Layers 1 → 7"]
    D --> E["💻 Receiver"]

    classDef device fill:#2874A6,color:#fff
    classDef process fill:#148F77,color:#fff
    classDef network fill:#8E44AD,color:#fff

    class A,E device
    class B,D process
    class C network
```

**Important:** The sender's corresponding layers communicate logically with the receiver's layers. Actual data travels through the lower layers and the transmission medium.

---

# 5. TCP/IP Model

## What is the TCP/IP Model?

TCP/IP stands for **Transmission Control Protocol / Internet Protocol**.

It is the practical networking model used for communication across the Internet.

It describes how protocols work together to send data from one device to another.

The commonly taught TCP/IP model contains four layers.

## 🔥 Four Layers of TCP/IP Model

```mermaid
flowchart TB
    A["4️⃣ Application Layer<br/>HTTP, HTTPS, DNS, SMTP"]
    B["3️⃣ Transport Layer<br/>TCP, UDP"]
    C["2️⃣ Internet Layer<br/>IP, ICMP"]
    D["1️⃣ Network Access Layer<br/>Ethernet, Wi-Fi"]

    A --> B --> C --> D

    classDef l4 fill:#8E44AD,color:#fff,stroke:#6C3483
    classDef l3 fill:#2874A6,color:#fff,stroke:#1B4F72
    classDef l2 fill:#148F77,color:#fff,stroke:#0E6251
    classDef l1 fill:#D35400,color:#fff,stroke:#A04000

    class A l4
    class B l3
    class C l2
    class D l1
```

### 4️⃣ Layer 4: Application Layer

This layer provides network services to applications.

It combines the responsibilities of the OSI Application, Presentation and Session Layers.

**Examples:**
- HTTP / HTTPS
- DNS
- FTP
- SMTP

### 3️⃣ Layer 3: Transport Layer

It provides communication between applications on different devices.

**Main functions:**
- Segmentation.
- Port addressing.
- Reliable delivery when using TCP.
- Flow control and error recovery when supported.

**Protocols:** TCP and UDP.

### 2️⃣ Layer 2: Internet Layer

It handles logical addressing and routing packets across interconnected networks.

**Main functions:**
- IP addressing.
- Packet forwarding.
- Routing.

**Protocols:** IP and ICMP.

### 1️⃣ Layer 1: Network Access Layer

It handles communication over the local network connection.

It includes functions related to framing, MAC addressing and physical transmission.

**Examples:**
- Ethernet
- Wi-Fi

---

# 6. OSI Model vs TCP/IP Model

Both models explain network communication, but their layer structures are different.

```mermaid
flowchart LR
    subgraph OSI["OSI Model - 7 Layers"]
        direction TB
        O7["Application"]
        O6["Presentation"]
        O5["Session"]
        O4["Transport"]
        O3["Network"]
        O2["Data Link"]
        O1["Physical"]
        O7 --> O6 --> O5 --> O4 --> O3 --> O2 --> O1
    end

    subgraph TCP["TCP/IP Model - 4 Layers"]
        direction TB
        T4["Application"]
        T3["Transport"]
        T2["Internet"]
        T1["Network Access"]
        T4 --> T3 --> T2 --> T1
    end

    O7 -.-> T4
    O6 -.-> T4
    O5 -.-> T4
    O4 -.-> T3
    O3 -.-> T2
    O2 -.-> T1
    O1 -.-> T1

    classDef app fill:#8E44AD,color:#fff
    classDef trans fill:#2874A6,color:#fff
    classDef net fill:#148F77,color:#fff
    classDef access fill:#D35400,color:#fff

    class O7,O6,O5,T4 app
    class O4,T3 trans
    class O3,T2 net
    class O2,O1,T1 access
```

| OSI Model | TCP/IP Model |
|---|---|
| Application | Application |
| Presentation | Application |
| Session | Application |
| Transport | Transport |
| Network | Internet |
| Data Link | Network Access |
| Physical | Network Access |

### Major Differences

| Basis | OSI | TCP/IP |
|---|---|---|
| Layers | 7 | 4 |
| Developed by | ISO | DARPA research |
| Nature | Reference model | Practical protocol suite/model |
| Layer separation | More clearly separated | Some responsibilities are grouped |
| Usage | Learning, design and troubleshooting | Internet communication |

**Note:** Some textbooks show a five-layer TCP/IP teaching model by separating the Network Access Layer into Data Link and Physical Layers. The four-layer model is also widely used.

---

# 7. How Both Models Work Together

Let's imagine you open a website on your laptop.

1. The Application Layer handles the HTTP/HTTPS request.
2. The Transport Layer uses TCP or UDP, depending on the communication.
3. The Internet Layer uses IP addressing to route packets.
4. The Network Access Layer sends data over Wi-Fi or Ethernet.

The OSI Model helps us understand these operations in more detailed layers, while TCP/IP describes the protocol architecture used in real-world communication.

---

# 🧠 Final Concept Map

```mermaid
flowchart TD
    A["🌐 Networking Models"] --> B["OSI Model"]
    A --> C["TCP/IP Model"]

    B --> D["7 Layers"]
    D --> E["Application"]
    D --> F["Presentation"]
    D --> G["Session"]
    D --> H["Transport"]
    D --> I["Network"]
    D --> J["Data Link"]
    D --> K["Physical"]

    C --> L["4 Layers"]
    L --> M["Application"]
    L --> N["Transport"]
    L --> O["Internet"]
    L --> P["Network Access"]

    classDef main fill:#6C3483,color:#fff
    classDef osi fill:#2874A6,color:#fff
    classDef tcp fill:#148F77,color:#fff

    class A main
    class B,D,E,F,G,H,I,J,K osi
    class C,L,M,N,O,P tcp
```

## 🎯 Remember These Key Points

- OSI Model = 7 layers.
- TCP/IP Model = 4 layers in the common four-layer version.
- OSI was developed by ISO.
- TCP/IP is the foundation of Internet communication.
- Encapsulation = Adding layer-specific information.
- Decapsulation = Processing and removing that information.
- TCP = Reliable, connection-oriented transport.
- IP = Logical addressing and routing.

---

**📁 Suggested filename:** `Networking-Models.md`

**VS Code tip:** Install the *Markdown Preview Mermaid Support* extension to view the colourful diagrams. Press `Ctrl + Shift + V` to preview your notes.

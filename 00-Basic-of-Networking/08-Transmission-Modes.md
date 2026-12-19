
# 🌐 TRANSMISSION MODES
### Computer Networks | 00 — Basics of Networking

---

## 1. What is Transmission Mode?

Imagine two students communicating using walkie-talkies.

- Student A sends a message to Student B.
- Student B receives the message.
- Sometimes both students can communicate simultaneously, depending on the communication system.

But how does information travel between two devices?

The direction and flow of data between communicating devices are defined by **Transmission Mode**.

### Definition

Transmission Mode refers to the direction in which data flows between two connected devices in a communication system.

In simple words:

**Transmission Mode = How data travels between sender and receiver.**

There are three main types:

1. Simplex Mode
2. Half-Duplex Mode
3. Full-Duplex Mode

```mermaid
flowchart TD
    A["📡 TRANSMISSION MODES"] --> B["Simplex"]
    A --> C["Half-Duplex"]
    A --> D["Full-Duplex"]

    B --> E["One-way communication"]
    C --> F["Both ways, one at a time"]
    D --> G["Both ways simultaneously"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa,stroke-width:2px
    classDef type fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef detail fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A main
    class B,C,D type
    class E,F,G detail
```

---

# 2. SIMPLEX MODE

## What is Simplex Mode?

Simplex is a transmission mode in which data travels in only ONE direction.

One device acts as the sender, and the other device acts as the receiver.

The receiver cannot send data back through that same communication channel.

### Visual Understanding

```mermaid
flowchart LR
    A["📤 SENDER"] -->|"Data flows in one direction"| B["📥 RECEIVER"]

    classDef sender fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px
    classDef receiver fill:#dcfce7,color:#14532d,stroke:#16a34a,stroke-width:2px

    class A sender
    class B receiver
```

### Real-Life Examples

**1. Television Broadcasting**

A TV station broadcasts signals to televisions.

- TV station = Sender
- Television = Receiver

The television receives the broadcast but does not send a response through the same broadcast channel.

**2. Radio Broadcasting**

A radio station sends audio signals to radio receivers.

**3. Keyboard to Computer (Conceptual Example)**

A keyboard sends input signals to a computer. In the basic data-flow example, information moves from the keyboard to the computer.

### Characteristics

- Communication happens in one direction only.
- Sender cannot receive a response through the same channel.
- Simple communication structure.
- Suitable for broadcasting information.

### Advantages

- Simple to implement.
- Communication is straightforward.
- Suitable for one-way broadcasting.

### Disadvantages

- No return communication.
- Receiver cannot directly respond through the same channel.
- Not suitable when two-way interaction is required.

**Remember:** Simplex = One-way communication.

---

# 3. HALF-DUPLEX MODE

## What is Half-Duplex Mode?

Half-Duplex is a transmission mode in which data can travel in BOTH directions, but NOT at the same time.

Both devices can send and receive data, but they must take turns.

### Visual Understanding

```mermaid
flowchart TD
    A["📤 DEVICE A"] -->|"First: A sends"| B["📥 DEVICE B"]
    B -->|"Then: B sends"| A

    classDef device fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px
    class A,B device
```

Notice that the communication direction changes.

Only one device transmits at a time on the shared communication channel.

### Real-Life Example: Walkie-Talkie

Imagine two security guards using walkie-talkies.

1. Guard A presses the talk button and speaks.
2. Guard B listens.
3. Guard A stops speaking.
4. Guard B presses the talk button and responds.

Both can communicate, but they cannot speak through the shared channel simultaneously.

```mermaid
sequenceDiagram
    participant A as 🧑 Guard A
    participant B as 🧑 Guard B

    A->>B: Hello, are you there?
    Note over A,B: A transmits, B receives
    B->>A: Yes, I am here!
    Note over A,B: B transmits, A receives
```

### Characteristics

- Communication happens in both directions.
- Only one device transmits at a time.
- Devices take turns sending data.
- The communication channel is shared.

### Advantages

- Supports two-way communication.
- Simpler than simultaneous two-way communication.
- Useful for communication systems where taking turns is acceptable.

### Disadvantages

- Both devices cannot transmit simultaneously.
- Waiting for the other device can cause delay.
- Less efficient for continuous two-way communication.

### Examples

- Walkie-talkies.
- Traditional shared radio communication systems.
- Some older shared Ethernet networks using hubs.

**Remember:** Half-Duplex = Two-way communication, but one at a time.

---

# 4. FULL-DUPLEX MODE

## What is Full-Duplex Mode?

Full-Duplex is a transmission mode in which data can travel in BOTH directions simultaneously.

Both devices can send and receive data at the same time.

### Visual Understanding

```mermaid
flowchart LR
    A["📤📥 DEVICE A"] <-->|"Simultaneous two-way data flow"| B["📤📥 DEVICE B"]

    classDef device fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6,stroke-width:2px

    class A,B device
```

The two arrows represent communication in both directions at the same time.

### Real-Life Example: Telephone Call

Imagine you are talking to your friend over a telephone.

- You can speak while your friend listens.
- Your friend can speak while you listen.
- Both people can communicate simultaneously.

This is Full-Duplex communication.

### Another Example: Modern Ethernet

Modern switched Ethernet links commonly support Full-Duplex communication.

A computer can transmit data to a switch while simultaneously receiving data from it.

### Characteristics

- Communication happens in both directions.
- Both devices can transmit simultaneously.
- No need to wait for the other device to finish transmitting.
- Supports efficient two-way communication.

### Advantages

- Faster two-way communication.
- No turn-taking delay.
- Better communication efficiency.
- Suitable for real-time communication.

### Disadvantages

- Requires a communication system capable of simultaneous transmission and reception.
- Can require more complex hardware or channel arrangements.

**Remember:** Full-Duplex = Two-way communication at the same time.

---

# 5. COMPARISON OF ALL THREE MODES

| Feature | Simplex | Half-Duplex | Full-Duplex |
|---|---|---|---|
| Direction | One-way | Two-way | Two-way |
| Simultaneous transmission | No return path | No | Yes |
| Sender and receiver roles | Fixed | Can switch | Can switch |
| Communication | One direction | Both directions, one at a time | Both directions simultaneously |
| Example | TV broadcast | Walkie-talkie | Telephone call |

## Visual Comparison

```mermaid
flowchart TD
    A["TRANSMISSION MODES"]

    A --> B["SIMPLEX"]
    A --> C["HALF-DUPLEX"]
    A --> D["FULL-DUPLEX"]

    B --> B1["A ─────→ B"]
    B --> B2["One direction only"]

    C --> C1["A ─────→ B"]
    C --> C2["A ←───── B"]
    C --> C3["One direction at a time"]

    D --> D1["A ═════↔ B"]
    D --> D2["Both directions simultaneously"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa,stroke-width:2px
    classDef simplex fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef half fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef full fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A main
    class B,B1,B2 simplex
    class C,C1,C2,C3 half
    class D,D1,D2 full
```

---

# 6. UNDERSTANDING WITH A SIMPLE STORY

Imagine three different communication situations.

### Situation 1: Television 📺

A TV station broadcasts a programme.

The television only receives the broadcast.

➡️ Simplex

### Situation 2: Walkie-Talkie 📻

Two security guards communicate.

One speaks while the other listens. Then they switch.

↔️ Half-Duplex

### Situation 3: Telephone 📞

Two people talk simultaneously.

Both can speak and listen at the same time.

⇄ Full-Duplex

---

# 7. IMPORTANT TERMINOLOGY

| Term | Meaning |
|---|---|
| Simplex | One-way communication |
| Half-Duplex | Two-way communication, one direction at a time |
| Full-Duplex | Two-way simultaneous communication |
| Sender | Device that transmits data |
| Receiver | Device that receives data |
| Transmission | Sending data from one device to another |
| Simultaneously | Happening at the same time |

---

# 8. QUICK REVISION MAP

```mermaid
flowchart TD
    A["📡 TRANSMISSION MODE"] --> B["Simplex"]
    A --> C["Half-Duplex"]
    A --> D["Full-Duplex"]

    B --> E["One-way"]
    E --> F["TV / Radio"]

    C --> G["Two-way, one at a time"]
    G --> H["Walkie-Talkie"]

    D --> I["Two-way, simultaneous"]
    I --> J["Telephone / Modern Ethernet"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa,stroke-width:2px
    classDef simplex fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef half fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef full fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A main
    class B,E,F simplex
    class C,G,H half
    class D,I,J full
```

---

## 🧠 FINAL UNDERSTANDING

Remember these three rules:

- **Simplex:** Data travels in one direction only.
- **Half-Duplex:** Data travels in both directions, but one at a time.
- **Full-Duplex:** Data travels in both directions simultaneously.

### One-line memory trick

📺 TV = Simplex

📻 Walkie-Talkie = Half-Duplex

📞 Telephone = Full-Duplex

**That's the complete concept of Transmission Modes!**

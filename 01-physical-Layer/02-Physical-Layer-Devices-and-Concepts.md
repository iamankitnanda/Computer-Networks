
# 🖥️ Physical Layer – Devices and Important Concepts

## 1. Physical Layer Devices

Physical Layer devices help transmit signals or extend communication across a network.

### 1.1 Hub

A **Hub** is a basic networking device that connects multiple computers in a LAN.

When a hub receives data through one port, it repeats the incoming signal to all its other ports.

It does not identify the intended receiver.

**Example:** If Computer A sends data to Computer B, the hub also sends that signal to the other connected ports.

```mermaid
flowchart TD
    A["💻 Computer A"] --> H["🔵 HUB"]
    H --> B["💻 Computer B"]
    H --> C["💻 Computer C"]
    H --> D["💻 Computer D"]

    classDef hub fill:#2874A6,color:#fff
    classDef pc fill:#148F77,color:#fff
    class H hub
    class A,B,C,D pc
```

**Characteristics:**
- Works at the Physical Layer (Layer 1).
- Broadcasts incoming signals to other ports.
- Does not filter traffic using MAC addresses.
- All connected devices share the available bandwidth.
- Generally operates in half-duplex mode.

### 1.2 Repeater

A **Repeater** is a networking device used to extend the transmission distance of a network.

As a signal travels through a medium, it may become weaker. A repeater regenerates the received signal so it can travel farther.

**Example:** In a long network connection, a repeater can help extend the communication distance.

```mermaid
flowchart LR
    A["💻 Sender"] --> B["Weak Signal"]
    B --> C["🔄 Repeater"]
    C --> D["Regenerated Signal"]
    D --> E["💻 Receiver"]

    classDef device fill:#2874A6,color:#fff
    classDef signal fill:#D35400,color:#fff
    class A,C,E device
    class B,D signal
```

**Characteristics:**
- Works at Layer 1.
- Regenerates signals.
- Extends network transmission distance.
- Does not understand IP or MAC addresses.

### 1.3 Modem

A **Modem** stands for Modulator-Demodulator.

It converts digital data into a signal suitable for transmission over a communication medium and converts received signals back into digital data.

**Two main operations:**

- **Modulation:** Converts digital information into a suitable modulated signal.
- **Demodulation:** Recovers digital information from the received modulated signal.

**Example:** A traditional DSL modem converts data for transmission over telephone lines.

```mermaid
flowchart LR
    A["💻 Digital Data"] --> B["Modulation"]
    B --> C["📡 Communication Medium"]
    C --> D["Demodulation"]
    D --> E["💻 Digital Data"]

    classDef data fill:#2874A6,color:#fff
    classDef process fill:#148F77,color:#fff
    classDef medium fill:#8E44AD,color:#fff

    class A,E data
    class B,D process
    class C medium
```

**Note:** Modern broadband equipment may combine a modem, router, switch and wireless access point in one device. A modem's exact function depends on the access technology.

---

## 2. Other Important Networking Devices

Not every networking device belongs to the Physical Layer.

| Device | OSI Layer | Main Function |
|---|---|---|
| Hub | Physical | Repeats signals to connected ports |
| Repeater | Physical | Regenerates signals |
| Switch | Data Link | Forwards frames using MAC addresses |
| Router | Network | Forwards packets using IP addresses |
| Bridge | Data Link | Connects LAN segments and filters frames |
| Access Point | Mainly Data Link | Connects wireless devices to a LAN |

**Remember:** Hub and Repeater are Layer 1 devices, while Switch and Bridge generally operate at Layer 2.

---

## 3. Network Cables and Connectors

A network cable needs suitable connectors to establish physical connections between devices.

### 3.1 RJ45 Connector

- Commonly used with Ethernet twisted-pair cables.
- Has eight contact positions.
- Connects computers, switches and routers through Ethernet ports.
- Common in LAN networks.

### 3.2 Fiber Optic Connectors

Some common fiber connectors are:

| Connector | Description |
|---|---|
| SC | Square push-pull connector |
| LC | Small form-factor connector |
| ST | Bayonet-style connector |

### 3.3 Coaxial Connector

**BNC Connector** is a connector commonly associated with coaxial cables.

It has been used in older Ethernet systems and is also used in some video and electronic applications.

---

## 4. Important Physical Layer Concepts

### 4.1 Bandwidth

Bandwidth refers to the frequency range a communication channel can carry.

It is measured in Hertz (Hz).

A higher bandwidth can allow a channel to carry more information, depending on the signal quality and other conditions.

**Example:** A channel with a bandwidth of 100 MHz has a frequency range of 100 million Hertz.

### 4.2 Data Rate

Data Rate refers to the number of bits transmitted per second.

It is measured in bits per second (bps).

Common units:
- Kbps = Kilobits per second
- Mbps = Megabits per second
- Gbps = Gigabits per second

**Example:** A connection with a data rate of 100 Mbps can theoretically transmit 100 million bits per second.

### 4.3 Throughput

Throughput is the actual amount of data successfully delivered per second.

It is usually lower than the theoretical data rate because of network overhead, congestion and other limitations.

| Term | Meaning | Unit |
|---|---|---|
| Bandwidth | Frequency range of a channel | Hz |
| Data Rate | Bit transmission rate | bps |
| Throughput | Actual successful data delivery rate | bps |

### 4.4 Transmission Impairments

During transmission, signals may experience changes that affect communication quality.

Three important impairments are:

**1. Attenuation**

Reduction in signal strength as it travels through a medium.

Example: A signal becomes weaker over a long cable.

**2. Distortion**

A change in the shape of a signal during transmission.

Example: Different frequency components of a signal may experience different delays.

**3. Noise**

Unwanted signals that interfere with the original signal.

Example: Electromagnetic interference affecting communication.

```mermaid
flowchart TD
    A["📡 Transmission Impairments"] --> B["Attenuation"]
    A --> C["Distortion"]
    A --> D["Noise"]

    B --> E["Signal becomes weaker"]
    C --> F["Signal shape changes"]
    D --> G["Unwanted interference"]

    classDef main fill:#6C3483,color:#fff
    classDef type fill:#2874A6,color:#fff
    classDef result fill:#148F77,color:#fff

    class A main
    class B,C,D type
    class E,F,G result
```

---

## 5. Practical Network Connection

Let's understand how these components work together in a small LAN.

```mermaid
flowchart TD
    I["🌐 Internet"] <--> R["Router"]
    R <--> S["Switch"]
    S <--> A["💻 Computer A"]
    S <--> B["💻 Computer B"]
    S <--> C["🖨️ Network Printer"]

    W["📱 Phone"] <--> AP["📡 Wireless Access Point"]
    AP <--> S

    classDef router fill:#8E44AD,color:#fff
    classDef switch fill:#2471A3,color:#fff
    classDef device fill:#148F77,color:#fff

    class R,AP router
    class S switch
    class I,A,B,C,W device
```

**How it works:**

1. The router connects the local network to the Internet.
2. The switch connects wired devices inside the LAN.
3. The wireless access point connects Wi-Fi devices to the LAN.
4. Ethernet and fiber cables carry signals between network components.
5. The Physical Layer handles the actual transmission of signals.

---

## 🧠 Final Quick Revision

| Concept | Main Function |
|---|---|
| Hub | Sends incoming signals to other ports |
| Repeater | Regenerates signals |
| Modem | Performs modulation and demodulation |
| Switch | Forwards frames using MAC addresses |
| Router | Routes packets using IP addresses |
| RJ45 | Common Ethernet connector |
| Bandwidth | Frequency range |
| Data Rate | Bits transmitted per second |
| Throughput | Actual successful data rate |
| Attenuation | Signal strength decreases |
| Distortion | Signal shape changes |
| Noise | Unwanted interference |

### ⭐ Remember

- Layer 1 = Physical Layer.
- Hub and Repeater = Layer 1.
- Switch = Layer 2.
- Router = Layer 3.
- Modem = Modulation + Demodulation.
- Bandwidth = Hz.
- Data Rate = bps.

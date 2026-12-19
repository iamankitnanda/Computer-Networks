
# 🌐 Network Types and Topologies

## 1. Introduction

A computer network connects multiple devices so they can communicate and share resources.

But all networks are not the same.

Some networks connect devices inside a single room, while others connect computers across cities or even countries.

Similarly, devices can be connected in different arrangements.

These arrangements are called **Network Topologies**.

In this file, we will understand:

- Types of Computer Networks
- LAN, MAN, WAN, PAN and WLAN
- Network Topologies
- Advantages and Disadvantages of each topology

---

# 2. Types of Computer Networks

Computer networks are commonly classified according to their geographical coverage.

The main types are:

1. PAN – Personal Area Network
2. LAN – Local Area Network
3. MAN – Metropolitan Area Network
4. WAN – Wide Area Network

## 📍 2.1 PAN (Personal Area Network)

**PAN stands for Personal Area Network.**

It is a small network that connects personal devices around an individual.

Usually, it covers a few metres.

### Real-Life Example

Imagine connecting your:

- Smartphone
- Wireless earbuds
- Smartwatch
- Laptop

These devices can communicate using Bluetooth, USB or other short-range technologies.

### Diagram

```mermaid
flowchart TD
    A["📱 Smartphone"] --- B["💻 Laptop"]
    A --- C["⌚ Smartwatch"]
    A --- D["🎧 Wireless Earbuds"]

    classDef main fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef device fill:#dcfce7,stroke:#16a34a,color:#111827

    class A main
    class B,C,D device
```

**Characteristics:**

- Covers a very small area.
- Connects personal devices.
- Commonly uses Bluetooth and USB.
- Usually managed by one individual.

**Example:** Connecting wireless earbuds to a smartphone using Bluetooth.

---

## 🏢 2.2 LAN (Local Area Network)

**LAN stands for Local Area Network.**

It connects computers and other devices within a limited geographical area.

Examples include:

- Home
- Office
- Computer laboratory
- School or college building

### Real-Life Example

Imagine your college computer laboratory has 30 computers.

All computers are connected through a network switch.

Students can share files, printers and internet access.

This is a LAN.

### Diagram

```mermaid
flowchart TD
    R["🌐 Router"] --> S["🔀 Network Switch"]

    S --> A["💻 Computer 1"]
    S --> B["💻 Computer 2"]
    S --> C["💻 Computer 3"]
    S --> D["🖨️ Printer"]
    S --> E["💻 Computer 4"]

    classDef network fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef devices fill:#dcfce7,stroke:#16a34a,color:#111827

    class R,S network
    class A,B,C,D,E devices
```

**Characteristics:**

- Covers a small geographical area.
- Usually offers high-speed communication.
- Commonly uses Ethernet and Wi-Fi.
- Generally managed by one person or organization.
- Allows sharing of resources.

**Example:** Computers connected inside a college laboratory.

---

## 🏙️ 2.3 MAN (Metropolitan Area Network)

**MAN stands for Metropolitan Area Network.**

It connects multiple LANs across a city or a large metropolitan area.

Think of a university with multiple campuses located in different parts of a city.

Each campus has its own LAN, but all campuses are connected through a larger network.

That larger network can be a MAN.

### Diagram

```mermaid
flowchart TD
    A["🏫 Campus A LAN"] --- D["🌐 Metropolitan Network"]
    B["🏢 Campus B LAN"] --- D
    C["🏬 Campus C LAN"] --- D

    classDef lan fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef man fill:#dbeafe,stroke:#2563eb,color:#111827

    class A,B,C lan
    class D man
```

**Characteristics:**

- Covers a city or metropolitan region.
- Connects multiple LANs.
- Often uses high-capacity fibre-optic links.
- Can be operated by an organization or service provider.

**Example:** A city-wide network connecting multiple government offices.

---

## 🌍 2.4 WAN (Wide Area Network)

**WAN stands for Wide Area Network.**

It connects networks across large geographical areas, such as countries and continents.

A WAN can connect multiple LANs and MANs.

### Real-Life Example

Imagine a bank with branches in:

- Delhi
- Mumbai
- Bhubaneswar
- Bengaluru

Each branch has its own local network.

A WAN connects these branches so they can communicate and access centralized banking systems.

### Diagram

```mermaid
flowchart TD
    A["🏦 Delhi Branch LAN"] --- W["🌍 Wide Area Network"]
    B["🏦 Mumbai Branch LAN"] --- W
    C["🏦 Bhubaneswar Branch LAN"] --- W
    D["🏦 Bengaluru Branch LAN"] --- W

    classDef branch fill:#dcfce7,stroke:#16a34a,color:#111827
    classDef wan fill:#dbeafe,stroke:#2563eb,color:#111827

    class A,B,C,D branch
    class W wan
```

**Characteristics:**

- Covers large geographical areas.
- Connects networks across cities and countries.
- Uses service-provider infrastructure and long-distance communication links.
- Usually more complex than a LAN.

**Example:** The Internet is the largest example of an interconnected global network. It is not owned or operated as one single WAN.

---

# 3. Other Important Network Types

Apart from PAN, LAN, MAN and WAN, some other terms are also commonly used.

## 📶 3.1 WLAN (Wireless Local Area Network)

WLAN stands for **Wireless Local Area Network**.

It connects devices within a limited area without requiring physical network cables for each device.

It commonly uses Wi-Fi technology.

**Example:** Connecting your laptop and smartphone to your home Wi-Fi.

```text
       🌐 Internet
            |
         📡 Router
        /    |    \
       /     |     \
     💻      📱      📺
   Laptop  Phone  Smart TV
```

## 🏫 3.2 CAN (Campus Area Network)

CAN stands for **Campus Area Network**.

It connects multiple LANs within a campus or institution.

**Example:** Connecting the library, administrative building, computer laboratories and hostels of a college.

A CAN is generally larger than an individual LAN but smaller than a typical MAN.

---

# 4. Comparison of Network Types

| Network | Full Form | Coverage | Example |
|---|---|---|---|
| PAN | Personal Area Network | Around an individual | Bluetooth devices |
| LAN | Local Area Network | Room, building or office | Computer lab |
| CAN | Campus Area Network | Campus | College network |
| MAN | Metropolitan Area Network | City | City-wide network |
| WAN | Wide Area Network | Country or continent | Bank branches |
| WLAN | Wireless Local Area Network | Local wireless area | Wi-Fi network |

### Easy Way to Remember

```text
PAN → Personal Devices
LAN → Local Building
CAN → Campus
MAN → Metropolitan City
WAN → Wide Geographical Area
WLAN → Wireless Local Network
```

---

# 5. Network Topology

## 🧠 What is Network Topology?

Network Topology refers to the arrangement of devices and connections in a computer network.

In simple words:

**Topology describes how computers and other network devices are connected to each other.**

Imagine a classroom with 10 students.

You can arrange their communication in different ways:

- Everyone connected to one central point.
- Everyone connected in a circular arrangement.
- Every student connected to every other student.

Similarly, computer networks use different topologies.

### Types of Network Topology

1. Bus Topology
2. Star Topology
3. Ring Topology
4. Mesh Topology
5. Tree Topology
6. Hybrid Topology

---

# 6. Bus Topology

## 🧠 What is Bus Topology?

In Bus Topology, all devices are connected to a single main communication cable called the **Backbone Cable**.

Data travels along this shared cable.

Both ends of the traditional bus cable use terminators to prevent signal reflection.

### Diagram

```mermaid
flowchart LR
    T1["Terminator"] --- A["💻 PC 1"]
    A --- B["💻 PC 2"]
    B --- C["💻 PC 3"]
    C --- D["💻 PC 4"]
    D --- T2["Terminator"]

    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef term fill:#fef3c7,stroke:#d97706,color:#111827

    class A,B,C,D device
    class T1,T2 term
```

### How It Works

1. A device sends data through the backbone cable.
2. The signal travels along the shared cable.
3. Connected devices receive the signal.
4. The intended destination accepts the data.

### Advantages

- Simple design.
- Requires less cable than some other topologies.
- Low installation cost for small networks.

### Disadvantages

- Backbone cable failure can affect the entire network.
- Performance decreases as traffic increases.
- Fault detection can be difficult.
- Limited scalability.

**Example:** Older Ethernet networks using coaxial cable.

---

# 7. Star Topology

## 🧠 What is Star Topology?

In Star Topology, every device is connected to a central networking device, usually a switch.

All communication passes through this central device.

### Diagram

```mermaid
flowchart TD
    S["🔀 Central Switch"]

    A["💻 PC 1"] --- S
    B["💻 PC 2"] --- S
    C["💻 PC 3"] --- S
    D["💻 PC 4"] --- S
    E["🖨️ Printer"] --- S

    classDef central fill:#fef3c7,stroke:#d97706,color:#111827
    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827

    class S central
    class A,B,C,D,E device
```

### How It Works

Suppose PC 1 wants to send data to PC 3.

1. PC 1 sends data to the central switch.
2. The switch checks the destination MAC address.
3. It forwards the frame toward PC 3.
4. PC 3 receives the data.

### Advantages

- Easy to install and manage.
- Failure of one device's cable usually does not affect other devices.
- Easy fault detection.
- Easy to expand.

### Disadvantages

- Failure of the central switch can affect the entire network.
- Requires more cable than Bus Topology.
- Central device increases installation cost.

**Example:** Modern office and college LANs commonly use star-based Ethernet connections.

---

# 8. Ring Topology

## 🧠 What is Ring Topology?

In Ring Topology, every device is connected to two neighbouring devices, forming a closed circular path.

Data travels around the ring according to the network's transmission method.

Some traditional ring networks use a mechanism called **Token Passing**.

### Diagram

```mermaid
flowchart TD
    A["💻 PC 1"] --- B["💻 PC 2"]
    B --- C["💻 PC 3"]
    C --- D["💻 PC 4"]
    D --- A

    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827

    class A,B,C,D device
```

### How It Works – Token Passing

1. A special control message called a token circulates around the ring.
2. A device waits until it receives the token.
3. If it has data to send, it uses the token to transmit.
4. The token becomes available for another device.

### Advantages

- Token passing can provide orderly access to the network.
- Predictable access in traditional token-based systems.
- Avoids collisions in a properly operating token-passing network.

### Disadvantages

- A break in a simple ring can disrupt communication.
- Adding or removing devices may affect the network.
- Troubleshooting can be difficult.

**Example:** Traditional IBM Token Ring networks.

---

# 9. Mesh Topology

## 🧠 What is Mesh Topology?

In Mesh Topology, devices are connected through multiple paths.

In a **Full Mesh**, every device has a direct connection to every other device.

In a **Partial Mesh**, only selected devices have multiple direct connections.

### Full Mesh Diagram

```mermaid
flowchart TD
    A["💻 A"] --- B["💻 B"]
    A --- C["💻 C"]
    A --- D["💻 D"]
    B --- C
    B --- D
    C --- D

    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827
    class A,B,C,D device
```

### How It Works

Suppose device A wants to communicate with device D.

If the direct connection is unavailable, the network may use another available path through B or C, depending on the network design.

### Advantages

- Multiple communication paths.
- High redundancy.
- Can provide good fault tolerance.
- Failure of one link does not necessarily stop communication.

### Disadvantages

- Requires more connections and cables.
- Expensive to install.
- Complex to manage in large networks.

**Example:** Some wireless mesh networks and interconnected backbone networks.

---

# 10. Tree Topology

## 🧠 What is Tree Topology?

Tree Topology is a hierarchical network arrangement.

It combines characteristics of Star and Bus Topologies.

Devices are organized into branches connected through higher-level networking devices.

### Diagram

```mermaid
flowchart TD
    A["🌐 Main Switch"]
    A --> B["🔀 Switch 1"]
    A --> C["🔀 Switch 2"]

    B --> D["💻 PC 1"]
    B --> E["💻 PC 2"]

    C --> F["💻 PC 3"]
    C --> G["💻 PC 4"]

    classDef root fill:#fef3c7,stroke:#d97706,color:#111827
    classDef switch fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef pc fill:#dcfce7,stroke:#16a34a,color:#111827

    class A root
    class B,C switch
    class D,E,F,G pc
```

### How It Works

1. A main switch connects to multiple lower-level switches.
2. Each lower-level switch connects to its own devices.
3. Data moves through the hierarchy toward its destination.

### Advantages

- Easy to expand.
- Supports large networks.
- Makes network management easier through hierarchy.
- Suitable for organizations with multiple departments.

### Disadvantages

- Failure of a major central device can affect many branches.
- Requires more cabling.
- Configuration and maintenance can be complex.

**Example:** Large college or company networks organized by departments and buildings.

---

# 11. Hybrid Topology

## 🧠 What is Hybrid Topology?

Hybrid Topology combines two or more different network topologies.

For example, an organization may use:

- Star Topology inside each department.
- Tree Topology to connect different departments.
- Mesh connections between important network devices.

### Diagram

```mermaid
flowchart TD
    A["🌐 Main Network Switch"]

    A --> B["🔀 Department A Switch"]
    A --> C["🔀 Department B Switch"]

    B --> D["💻 PC 1"]
    B --> E["💻 PC 2"]

    C --> F["💻 PC 3"]
    C --> G["💻 PC 4"]

    D --- F

    classDef main fill:#fef3c7,stroke:#d97706,color:#111827
    classDef switch fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef pc fill:#dcfce7,stroke:#16a34a,color:#111827

    class A main
    class B,C switch
    class D,E,F,G pc
```

### Advantages

- Flexible network design.
- Suitable for large organizations.
- Can combine the strengths of different topologies.
- Easier to customize according to requirements.

### Disadvantages

- Can be expensive.
- Design and maintenance are complex.
- Requires proper network planning.

**Example:** Large companies and university networks.

---

# 12. Comparison of Network Topologies

| Topology | Structure | Main Advantage | Main Disadvantage |
|---|---|---|---|
| Bus | Single backbone cable | Simple and inexpensive | Backbone failure affects network |
| Star | Central device | Easy management | Central device is a failure point |
| Ring | Circular connection | Organized communication | Link failure can disrupt a simple ring |
| Mesh | Multiple paths | High redundancy | Expensive and complex |
| Tree | Hierarchical | Scalable | Major device failure affects branches |
| Hybrid | Combination | Flexible | Complex design |

---

# 13. Physical vs Logical Topology

Two important terms are used when discussing network topology.

### Physical Topology

It describes the actual physical arrangement of devices, cables and connections.

**Example:** Computers connected to a central switch using Ethernet cables.

### Logical Topology

It describes how data flows through a network, regardless of its physical arrangement.

**Example:** A network's communication rules may determine how data moves between devices.

| Physical Topology | Logical Topology |
|---|---|
| Actual device and cable arrangement | Data communication path |
| Focuses on physical connections | Focuses on data flow |
| Example: Physical star | Example: Logical bus or ring |

---

# 14. Final Quick Revision

## Network Types

- PAN → Personal devices.
- LAN → Small local area.
- CAN → Campus network.
- MAN → City-wide network.
- WAN → Large geographical area.
- WLAN → Wireless local network.

## Network Topologies

- Bus → One main cable.
- Star → One central device.
- Ring → Circular connection.
- Mesh → Multiple paths.
- Tree → Hierarchical arrangement.
- Hybrid → Combination of topologies.

## 🎯 Final Concept

Remember the difference:

**Network Type = Where the network operates and how much area it covers.**

**Network Topology = How devices are arranged and connected within the network.**

Both concepts help us understand how real-world computer networks are designed.

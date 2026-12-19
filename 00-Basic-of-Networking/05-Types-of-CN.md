
# 🌐 Types of Computer Networks

## 🎬 1. The Story Begins: A Company Goes Global!

Imagine you are the founder of a software company named **TechNova**.

Initially, you work alone with your laptop and smartphone.

After a few months, you hire 10 employees and establish a small office.

Your business grows. You open another office in the same city, then expand to other cities and eventually different countries.

But there is a challenge:

**How will all your devices, offices and employees communicate with each other?**

You cannot use the same type of network for every situation.

A small personal network requires a different arrangement from a network connecting offices across different countries.

Therefore, computer networks are classified into different types based on their coverage area and purpose.

---

## 2. Classification of Computer Networks 🗺️

Based on geographical coverage, computer networks are commonly classified into:

1. PAN – Personal Area Network
2. LAN – Local Area Network
3. CAN – Campus Area Network
4. MAN – Metropolitan Area Network
5. WAN – Wide Area Network
6. GAN – Global Area Network

Let's understand each one through our TechNova story.

### 📊 Network Classification

```mermaid
flowchart TD
    A["Types of Computer Networks"] --> B["PAN"]
    A --> C["LAN"]
    A --> D["CAN"]
    A --> E["MAN"]
    A --> F["WAN"]
    A --> G["GAN"]
    B --> H["Personal Space"]
    C --> I["Room / Building"]
    D --> J["Campus"]
    E --> K["City"]
    F --> L["Country / Continents"]
    G --> M["Worldwide Coverage"]
```

---

## 3. PAN – Personal Area Network 📱

### 🎬 Story: Your Personal Digital World

You wake up in the morning.

You connect your wireless earbuds to your smartphone, pair your smartwatch and transfer a photograph to your laptop.

All these devices communicate within your personal space.

Welcome to the world of PAN!

### Definition

**PAN (Personal Area Network)** is a computer network that connects personal electronic devices within a very short geographical range, usually around an individual.

It is mainly designed for personal communication and data exchange.

### Characteristics of PAN

1. Covers a very small geographical area.
2. Connects personal electronic devices.
3. Generally supports a small number of devices.
4. Can use wired or wireless communication.
5. Usually has low installation requirements.

### Technologies Used in PAN

- Bluetooth
- USB
- NFC (Near Field Communication)
- Wireless technologies such as Wi-Fi Direct

### Types of PAN

**A. Wired PAN**

Devices are connected through physical cables.

Example:
- Connecting a smartphone to a laptop using a USB cable.

**B. Wireless PAN (WPAN)**

Devices communicate wirelessly over a short distance.

Example:
- Connecting wireless earbuds to a smartphone through Bluetooth.

### 🌍 Real-Life Examples

- Smartphone connected to a smartwatch.
- Bluetooth keyboard connected to a laptop.
- Wireless earbuds connected to a phone.
- Smartphone sharing data with another nearby device.

### 📊 PAN Diagram

```mermaid
flowchart TD
    A["Smartphone"] <--> B["Smartwatch"]
    A <--> C["Wireless Earbuds"]
    A <--> D["Laptop"]
    A <--> E["Bluetooth Keyboard"]
```

### Advantages

- Easy to establish.
- Low installation cost.
- Convenient for personal use.
- Supports wireless communication.

### Limitations

- Limited geographical coverage.
- Usually supports fewer devices.
- Some technologies have limited data-transfer capabilities.
- Wireless communication can face interference.

---

## 4. LAN – Local Area Network 🏢

### 🎬 Story: TechNova Opens Its First Office!

Your company has grown.

You now have:
- 20 employees.
- 20 computers.
- 2 network printers.
- 1 central server.

All employees need to share files, printers and Internet access.

Connecting all devices within the office creates a LAN.

### Definition

**LAN (Local Area Network)** is a computer network that connects computers and other devices within a limited geographical area, such as a room, home, office, laboratory or building.

It is generally designed for high-speed communication and resource sharing within a limited area.

### Characteristics of LAN

1. Covers a small geographical area.
2. Usually provides high-speed communication.
3. Commonly uses Ethernet and Wi-Fi.
4. Allows resource sharing.
5. Generally managed by an individual or organization.
6. Usually has lower communication costs within the local network.

### Technologies Used in LAN

- Ethernet
- Wi-Fi
- Network switches
- Routers
- Network cables

### Types of LAN

**A. Wired LAN**

Devices communicate using physical cables, commonly Ethernet cables.

Example:
- Computers connected to a network switch using Ethernet cables.

**B. Wireless LAN (WLAN)**

Devices communicate using wireless technologies such as Wi-Fi.

Example:
- Laptops and smartphones connected to office Wi-Fi.

### 🌍 Real-Life Examples

- College computer laboratory.
- Home Wi-Fi network.
- Office computer network.
- Library computer network.

### 📊 LAN Diagram

```mermaid
flowchart TD
    R["Router"] --> S["Network Switch"]
    S --> A["Computer 1"]
    S --> B["Computer 2"]
    S --> C["Computer 3"]
    S --> D["Network Printer"]
    S --> E["Server"]
```

### Advantages

- High-speed communication.
- Easy file and resource sharing.
- Centralized management is possible.
- Relatively inexpensive for small areas.
- Easier troubleshooting within a limited network.

### Limitations

- Limited geographical coverage.
- Requires maintenance and administration.
- Security must be properly managed.
- Network failure may affect connected users.

---

## 5. CAN – Campus Area Network 🏫

### 🎬 Story: TechNova Builds a Campus!

Your company is growing rapidly.

You now have three buildings:

- Building A – Development Department
- Building B – Research Department
- Building C – Administration Department

Each building has its own LAN.

But employees in different buildings need to access shared company resources.

How can you connect all these LANs within the campus?

The answer is CAN.

### Definition

**CAN (Campus Area Network)** is a computer network that connects multiple LANs within a limited campus or organizational area.

It is commonly used in universities, colleges, research institutions and large organizations.

### Characteristics of CAN

1. Covers a campus or a group of nearby buildings.
2. Connects multiple LANs.
3. Usually managed by a single organization.
4. Supports communication between different departments.
5. Can use high-speed wired and wireless connections.

### 🌍 Real-Life Example

Consider a college with:

- Academic Building
- Administrative Building
- Library
- Hostel
- Computer Laboratory

Each building may have its own LAN.

A campus network connects these LANs so that authorized users can access shared services.

### 📊 CAN Diagram

```mermaid
flowchart TD
    A["Campus Network"] --> B["Academic Building LAN"]
    A --> C["Library LAN"]
    A --> D["Hostel LAN"]
    A --> E["Administrative LAN"]
    A --> F["Computer Lab LAN"]
```

### Advantages

- Connects multiple buildings.
- Enables centralized resource sharing.
- Supports communication between departments.
- Makes campus-wide services easier to manage.

### Limitations

- Higher installation cost than a small LAN.
- Requires proper network planning.
- Needs skilled administration.
- Infrastructure maintenance can be complex.

---

## 6. MAN – Metropolitan Area Network 🌆

### 🎬 Story: TechNova Expands Across the City!

Your company becomes successful.

Now you have offices in different parts of the same city.

For example:

- Office A – Cuttack
- Office B – Bhubaneswar
- Office C – Puri

Your employees need to communicate and share company information between these offices.

A simple office LAN cannot cover such a large geographical area.

You need a larger network.

Welcome to MAN!

### Definition

**MAN (Metropolitan Area Network)** is a computer network that connects multiple LANs or smaller networks across a metropolitan area, such as a city or a large urban region.

It covers a larger geographical area than LAN and CAN but generally a smaller area than WAN.

### Characteristics of MAN

1. Covers a city or metropolitan region.
2. Connects multiple LANs.
3. Can be operated by service providers or organizations.
4. Uses high-capacity communication links.
5. Supports communication between geographically separated locations within a city.

### Technologies Used in MAN

- Fibre-optic networks
- Metro Ethernet
- Wireless metropolitan links
- Service-provider infrastructure

### 🌍 Real-Life Examples

- Connecting different university campuses across a city.
- Connecting multiple bank branches within a metropolitan area.
- City-wide communication infrastructure.
- Metropolitan broadband networks.

### 📊 MAN Diagram

```mermaid
flowchart TD
    A["Metropolitan Network"] --> B["Office LAN - Cuttack"]
    A --> C["Office LAN - Bhubaneswar"]
    A --> D["Office LAN - Puri"]
```

### Advantages

- Covers a larger area than LAN.
- Connects multiple organizational networks.
- Supports communication across a city.
- Enables centralized services between branches.

### Limitations

- More expensive than a small LAN.
- Requires specialized infrastructure.
- Network management is more complex.
- May depend on service-provider infrastructure.

---

## 7. WAN – Wide Area Network 🌍

### 🎬 Story: TechNova Goes International!

Your company is now a multinational organization.

You have offices in:

- India 🇮🇳
- USA 🇺🇸
- Germany 🇩🇪
- Japan 🇯🇵

Employees in India need to access information stored on servers in the USA.

A city-wide network is no longer sufficient.

You need a network capable of connecting devices and smaller networks across countries and continents.

This is where WAN comes in.

### Definition

**WAN (Wide Area Network)** is a computer network that connects multiple networks over a large geographical area, such as countries or continents.

It uses communication links and networking infrastructure to connect geographically distant locations.

### Characteristics of WAN

1. Covers a large geographical area.
2. Connects LANs, CANs and MANs.
3. Can operate across cities, countries and continents.
4. May use infrastructure provided by telecommunications companies.
5. Often uses routers and long-distance communication links.
6. Generally more complex to manage than a LAN.

### Technologies Used in WAN

- Optical fibre communication
- Leased lines
- Satellite communication
- Cellular networks
- MPLS-based services
- Internet-based VPNs

### 🌍 Real-Life Examples

**1. Banking Network**

A bank connects its branches across different cities and countries to support banking operations.

**2. Multinational Company**

A company connects offices located in different countries.

**3. Railway Reservation Systems**

Different railway reservation centres communicate through interconnected networks.

**4. The Internet**

The Internet is the most familiar example of a global interconnected network and uses technologies associated with wide-area networking.

### 📊 WAN Diagram

```mermaid
flowchart TD
    W["Wide Area Network"] --> A["India Office LAN"]
    W --> B["USA Office LAN"]
    W --> C["Germany Office LAN"]
    W --> D["Japan Office LAN"]
```

### Advantages

- Connects networks across large geographical areas.
- Supports international communication.
- Enables centralized access to organizational resources.
- Supports communication between distant branches.

### Limitations

- Higher infrastructure and operating costs.
- More complex configuration and management.
- Communication delays may be higher over long distances.
- Requires strong security and monitoring.

---

## 8. GAN – Global Area Network 🌎

### 🎬 Story: Connecting the Entire World!

TechNova now has offices, customers and infrastructure across the world.

It needs worldwide connectivity.

A Global Area Network refers to networking infrastructure that provides connectivity across a very large geographical area, potentially worldwide.

### Definition

**GAN (Global Area Network)** is a network concept that provides communication over a worldwide geographical area by interconnecting networks across different countries and continents.

### Characteristics

1. Provides worldwide geographical coverage.
2. Connects networks across different countries.
3. Uses multiple communication technologies.
4. Supports international communication.
5. Requires large-scale infrastructure and coordination.

### 🌍 Examples

- Global corporate communication infrastructure.
- Worldwide connectivity using satellite communication systems.
- Global mobile communication services.

**Important:** GAN is a broader networking classification and is not always treated as a separate standard category in every textbook. Some books discuss worldwide WANs instead.

---

## 9. Other Important Network Categories

Apart from geographical classifications, some networks are classified according to their purpose.

### A. WLAN – Wireless Local Area Network 📶

WLAN is a LAN that uses wireless communication, commonly Wi-Fi, to connect devices.

Example:
- Home Wi-Fi network.
- College Wi-Fi network.

### B. SAN – Storage Area Network 💾

SAN is a specialized high-speed network that provides servers with access to shared storage resources.

Example:
- A data centre connecting multiple servers to centralized storage systems.

### C. VPN – Virtual Private Network 🔐

VPN creates a protected logical connection over an existing network, commonly the Internet.

It can help users securely access private network resources from remote locations.

Example:
- An employee securely accessing company resources while working from home.

**Remember:** WLAN, SAN and VPN describe specialized networking arrangements or purposes. They are not simply additional geographical levels alongside PAN, LAN, MAN and WAN.

---

## 10. Comparison of Different Computer Networks

| Feature | PAN | LAN | CAN | MAN | WAN |
|---|---|---|---|---|---|
| Full Form | Personal Area Network | Local Area Network | Campus Area Network | Metropolitan Area Network | Wide Area Network |
| Coverage | Personal space | Room / Building | Campus | City | Countries / Continents |
| Example | Bluetooth devices | Office network | College network | City-wide network | International network |
| Main Purpose | Personal connectivity | Local communication | Connect campus LANs | Connect city networks | Connect distant networks |

### 📊 Network Coverage Comparison

```mermaid
flowchart TD
    A["PAN"] --> B["LAN"]
    B --> C["CAN"]
    C --> D["MAN"]
    D --> E["WAN"]
    E --> F["GAN"]

    A1["Personal Space"] -.-> A
    B1["Building"] -.-> B
    C1["Campus"] -.-> C
    D1["City"] -.-> D
    E1["Countries"] -.-> E
    F1["Worldwide"] -.-> F
```

**Note:** This diagram represents an approximate progression of geographical coverage, not a mandatory hierarchy. Real networks can be interconnected in different ways.

---

## 11. Real-Life Scenario: Which Network Would You Use?

Let's test your understanding with some practical situations.

**Situation 1:** Your smartphone connects to wireless earbuds.

Answer: PAN

**Situation 2:** All computers in a college computer laboratory are connected together.

Answer: LAN

**Situation 3:** Different buildings of a university are connected.

Answer: CAN

**Situation 4:** A company connects multiple offices across Bhubaneswar.

Answer: MAN

**Situation 5:** A company connects offices in India, USA and Japan.

Answer: WAN

**Situation 6:** An employee securely accesses the company's private network from home.

Answer: VPN

---

## 12. Summary 📝

Computer networks are classified according to their geographical coverage and purpose.

The major geographical classifications are:

1. PAN – Connects personal devices over a short range.
2. LAN – Connects devices within a limited area.
3. CAN – Connects multiple LANs within a campus.
4. MAN – Connects networks across a city.
5. WAN – Connects networks over large geographical areas.
6. GAN – Refers to worldwide networking connectivity.

Other specialized network arrangements include WLAN, SAN and VPN.

Understanding these network types helps us identify which network is suitable for different communication requirements.

---

## 🔗 Related Topics

- [Introduction to Computer Networks](01-Introduction-to-Computer-Networks.md)
- [Need and Importance of Networking](02-Need-and-Importance-of-Networking.md)
- [Characteristics of Computer Networks](03-Characteristics-of-Computer-Networks.md)
- [Components of Computer Networks](04-Components-of-Computer-Networks.md)
- [Network Topologies](06-Network-Topologies.md)

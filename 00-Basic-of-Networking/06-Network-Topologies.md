
# 🌐 Network Topologies

## 1. 🧩 Introduction to Network Topology

Imagine that your college wants to establish a computer laboratory containing 30 computers.

All computers must communicate with each other and access the Internet.

But how should we connect them?

- Should all computers connect to one central device?
- Should they form a circular connection?
- Should every computer connect directly to every other computer?
- Should we create multiple groups of connected computers?

Different arrangements are possible. These arrangements are called **Network Topologies**.

### 📖 Definition

Network Topology refers to the physical or logical arrangement of computers, network devices and communication links in a computer network.

In simple words:

**Network Topology describes how devices are connected and how data travels between them.**

For example, a college laboratory may use a star topology where all computers connect to a central network switch.

### 🏫 Real-Life Analogy

Think about a city's road system.

- Houses represent computers.
- Roads represent communication links.
- Junctions represent connecting devices.
- The road arrangement represents network topology.

Just as different road arrangements affect transportation, different network topologies affect communication, performance, reliability and cost.

---

## 2. 🔍 Physical Topology vs Logical Topology

Before exploring different topologies, we need to understand two important terms.

### A. Physical Topology

Physical topology describes the actual physical arrangement of devices, cables and other network components.

It answers:

**How are devices physically connected?**

Example:

If 20 computers are connected using individual cables to one central switch, their physical topology is Star.

### B. Logical Topology

Logical topology describes how data moves between devices in a network, regardless of the physical cable arrangement.

It answers:

**How does data flow through the network?**

For example, two networks may have a similar physical arrangement but use different methods of data transmission.

### Difference

| Physical Topology | Logical Topology |
|---|---|
| Describes physical connections. | Describes data-flow arrangement. |
| Focuses on cables and devices. | Focuses on communication paths. |
| Shows how devices are connected. | Shows how devices communicate. |
| Example: Physical Star. | Example: Logical Bus or Ring. |

**Remember:** Physical topology describes the structure, while logical topology describes the communication behaviour.

---

# 3. 🛣️ Types of Network Topologies

Let's return to our college laboratory.

We have 30 computers waiting to be connected. Our first task is to explore the different possible arrangements.

## 3.1 🔗 Point-to-Point Topology

### What is it?

Point-to-Point topology is the simplest network arrangement in which two devices are connected directly through a dedicated communication link.

Only two endpoints are involved in the connection.

### Diagram

```mermaid
flowchart LR
    A[Computer A] <-->|Dedicated Link| B[Computer B]
```

### How does it work?

1. Computer A sends data through the dedicated link.
2. The data reaches Computer B directly.
3. Computer B can also send data back through the same link.

There is no need for another intermediate computer in this direct connection.

### 🏠 Real-Life Example

Imagine two buildings connected through a dedicated communication line.

The connection directly links one building's network device to the other.

### Advantages

- Simple to understand and configure.
- Dedicated communication link.
- Predictable communication performance.
- No competition with other devices for that particular link.

### Disadvantages

- Connects only two endpoints per link.
- Connecting many devices requires many separate links.
- Not suitable as the complete structure for a large network.

### Applications

- Dedicated links between routers.
- Direct communication between two network devices.
- Certain leased-line connections.

---

## 3.2 🚌 Bus Topology

### What is it?

Bus topology is a network arrangement in which all devices are connected to one common communication cable called the **Backbone Cable**.

Data travels through this shared cable.

### Diagram

```mermaid
flowchart TB
    A[Computer 1] --- B[Backbone Cable]
    C[Computer 2] --- B
    D[Computer 3] --- B
    E[Computer 4] --- B
    F[Computer 5] --- B
```

*Conceptual diagram: all computers connect to the same backbone.*

### How does it work?

Imagine that all computers in our laboratory are connected to one common cable.

1. Computer 1 wants to send data to Computer 4.
2. It places the data onto the shared backbone.
3. The signal travels along the cable.
4. Connected devices receive the signal and check whether the data is intended for them.
5. The destination device accepts the data.

In a traditional bus network, devices share the same communication medium.

### Important Technical Concept: Terminators

In a classic Ethernet bus arrangement, terminators are placed at both ends of the backbone cable.

**Why?**

Signals travelling along the cable can reflect back when they reach an unterminated end.

Terminators help prevent these signal reflections.

### ⚠️ What happens if the backbone fails?

The entire bus network can stop communicating because all devices depend on the common backbone.

Also, shared-medium Ethernet can experience collisions when multiple devices transmit at the same time.

### Advantages

- Requires less cable than some other arrangements.
- Simple structure.
- Low initial installation cost for small networks.
- Does not require a central switch.

### Disadvantages

- Backbone failure can affect the entire network.
- Network performance can decrease as traffic increases.
- Troubleshooting can be difficult.
- Shared-medium communication can experience collisions.
- Limited scalability.

### 🏠 Real-Life Analogy

Imagine a single road passing through several houses.

Every house connects to the same road. If that main road becomes unusable, all houses lose access through that route.

### Applications

- Older Ethernet LAN installations.
- Small legacy networks.
- Educational examples of shared-medium communication.

**Modern Note:** Traditional wired Ethernet bus topology is mostly obsolete. Modern Ethernet LANs generally use switches and star or hierarchical-star arrangements.

---

## 3.3 ⭐ Star Topology

### What is it?

Star topology is a network arrangement in which every device is connected individually to one central device.

The central device is generally a **Switch** in modern Ethernet networks.

### Diagram

```mermaid
flowchart TD
    S[Central Switch]
    S --- A[Computer 1]
    S --- B[Computer 2]
    S --- C[Computer 3]
    S --- D[Computer 4]
    S --- E[Computer 5]
```

### How does it work?

Let's connect our 30 college laboratory computers using a central switch.

1. Every computer gets an individual cable.
2. All cables connect to the central switch.
3. Computer 1 sends data to Computer 3.
4. The switch receives the data.
5. The switch forwards it through the appropriate port.

A modern Ethernet switch learns device MAC addresses and uses them to forward Ethernet frames.

### 🏫 College Example

Suppose our college laboratory has 30 computers.

We install a network switch with sufficient ports and connect each computer to it.

Now all computers can communicate through the switch.

### What happens if a cable fails?

If the cable connecting Computer 3 becomes damaged, Computer 3 may lose its network connection.

However, the other computers can generally continue communicating.

**What happens if the central switch fails?**

The devices connected to that switch may lose their network connectivity.

### Advantages

- Easy to install and manage.
- Easy to identify individual cable failures.
- Failure of one endpoint cable generally affects only that endpoint.
- Easy to add or remove computers.
- Good performance with modern switches.
- Suitable for expanding LANs.

### Disadvantages

- Requires more cable than a traditional bus arrangement.
- Depends on the central switch.
- Switch failure can disconnect all devices attached to it.
- Installation cost may be higher than simpler arrangements.

### 🏠 Real-Life Analogy

Imagine a teacher sitting in the middle of a classroom.

Every student communicates through the teacher.

The teacher acts like the central switch, connecting all students.

### Applications

- Computer laboratories.
- School and college networks.
- Office networks.
- Home Ethernet networks.
- Modern LAN installations.

**Modern Note:** Star topology is one of the most widely used physical arrangements in modern wired LANs.

---

## 3.4 🔄 Ring Topology

### What is it?

Ring topology is a network arrangement in which every device is connected to two neighbouring devices, forming a closed circular path.

Each device has a connection to its previous and next neighbour.

### Diagram

```mermaid
flowchart LR
    A[Computer 1] --- B[Computer 2]
    B --- C[Computer 3]
    C --- D[Computer 4]
    D --- E[Computer 5]
    E --- A
```

### How does it work?

Imagine that our five computers are connected in a circle.

1. Computer 1 generates data.
2. Data travels from one connected device to another.
3. Intermediate devices forward the data according to the network's communication method.
4. The data reaches its destination.

Depending on the implementation, data may travel in one direction or in both directions.

### 🎟️ Token Passing

Some ring networks use a technique called Token Passing.

A special control frame called a **Token** circulates around the ring.

How does it work?

1. A device waits until it receives the token.
2. The device gets permission to transmit.
3. It sends its data.
4. After transmission, the token becomes available for another device.

This method helps control access to a shared communication medium.

**Important:** Not every ring network uses token passing. It is a technique used by certain ring-network technologies.

### ⚠️ What happens if one connection breaks?

In a basic single-ring arrangement, a break can interrupt communication around the ring.

Some implementations use dual rings or bypass mechanisms to improve reliability.

### Advantages

- Organized communication structure.
- Token-passing systems can reduce transmission collisions.
- Each device can participate in forwarding data.
- Communication access can be controlled.

### Disadvantages

- A failure in a basic single ring can interrupt the network.
- Adding or removing devices may disrupt communication.
- Troubleshooting can be difficult.
- Data may pass through several intermediate devices.

### 🏠 Real-Life Analogy

Imagine people sitting in a circle and passing a message from one person to the next.

Each person receives the message and passes it along until it reaches the intended person.

### Applications

- Token Ring networks (historical).
- Some specialized ring-based network systems.
- Certain metropolitan and optical network designs.

---

## 3.5 🕸️ Mesh Topology

### What is it?

Mesh topology is a network arrangement in which devices are connected through multiple communication links.

There are two major types:

1. Full Mesh Topology
2. Partial Mesh Topology

### A. Full Mesh Topology

In full mesh topology, every device is directly connected to every other device.

### Diagram

```mermaid
flowchart TD
    A[Device A] --- B[Device B]
    A --- C[Device C]
    A --- D[Device D]
    B --- C
    B --- D
    C --- D
```

Here, each device has a direct connection to all other devices.

### B. Partial Mesh Topology

In partial mesh topology, only selected devices have direct connections to multiple other devices.

Not every device needs to connect directly to every other device.

### Diagram

```mermaid
flowchart TD
    A[Router A] --- B[Router B]
    A --- C[Router C]
    B --- C
    C --- D[Router D]
    B --- E[Router E]
```

### How does it work?

Imagine a network containing four important routers.

In a full mesh arrangement, every router has a direct connection to all other routers.

If one link fails, communication may still be possible through another available route, depending on network configuration.

This is called **Redundancy**.

### 🧮 A Little Mathematics

For a full mesh network containing `n` devices, the number of direct links required is:

\[
L = \frac{n(n-1)}{2}
\]

Where:

- `L` = Number of links.
- `n` = Number of devices.

For example, if there are 4 devices:

\[
L = \frac{4(4-1)}{2} = 6
\]

Therefore, 4 devices require 6 direct links in a full mesh.

As the number of devices increases, the number of required links increases rapidly.

### Advantages

- High reliability.
- Multiple communication paths.
- Good fault tolerance.
- Failure of one link does not necessarily stop communication.
- Useful where availability is important.

### Disadvantages

- Expensive to install.
- Requires many cables and ports.
- Complex configuration and maintenance.
- Full mesh becomes difficult to scale.

### 🏠 Real-Life Analogy

Imagine four major cities connected directly by roads between every pair of cities.

If one road becomes unavailable, people may still travel using another available road.

### Applications

- Connections between important network routers.
- Backbone networks.
- Wireless mesh networks.
- Networks requiring multiple alternative paths.

---

## 3.6 🌳 Tree Topology

### What is it?

Tree topology is a hierarchical network arrangement in which devices are organized into multiple levels.

It generally combines several star networks through a central backbone or higher-level network device.

It looks similar to the branches of a tree.

### Diagram

```mermaid
flowchart TD
    R[Core Switch]
    R --- D1[Distribution Switch 1]
    R --- D2[Distribution Switch 2]

    D1 --- A[Lab Switch 1]
    D1 --- B[Lab Switch 2]

    D2 --- C[Lab Switch 3]
    D2 --- D[Office Switch]

    A --- PC1[Computer 1]
    A --- PC2[Computer 2]

    B --- PC3[Computer 3]
    B --- PC4[Computer 4]
```

### How does it work?

Let's imagine that our college now has three computer laboratories and one administrative office.

Instead of connecting every computer directly to one huge central switch, we create levels.

1. Computers connect to their local switches.
2. Local switches connect to distribution switches.
3. Distribution switches connect to the core switch.
4. The core switch connects the different network sections.

Data travels through the required levels to reach its destination.

### 🏫 College Example

A college may organize its network like this:

- Core layer: Main network infrastructure.
- Distribution layer: Connects different buildings or departments.
- Access layer: Connects computers, printers and other end devices.

This is an example of hierarchical network design.

### Advantages

- Suitable for large networks.
- Easy to expand by adding branches.
- Supports departmental organization.
- Easier network management through hierarchical levels.
- Can support network segmentation.

### Disadvantages

- Failure of an important upper-level device can affect multiple branches.
- Requires more networking devices and cables.
- Configuration can become complex.
- Installation and maintenance costs can increase.

### 🏠 Real-Life Analogy

Think about a tree.

- The trunk represents the main network.
- Large branches represent departments.
- Smaller branches represent individual laboratories.
- Leaves represent connected devices.

### Applications

- College campuses.
- Large office buildings.
- Enterprise networks.
- Networks with multiple departments.

---

## 3.7 🔀 Hybrid Topology

### What is it?

Hybrid topology is a network arrangement that combines two or more different network topologies.

For example, a network may combine Star and Ring topologies or Star and Bus arrangements.

### Diagram: Hybrid Example

```mermaid
flowchart TD
    R[Main Network Switch]

    R --- S1[Star Network Switch]
    R --- S2[Star Network Switch]

    S1 --- A[Computer 1]
    S1 --- B[Computer 2]
    S1 --- C[Computer 3]

    S2 --- D[Computer 4]
    S2 --- E[Computer 5]
    S2 --- F[Computer 6]
```

This example combines multiple star networks through a common central network device. It is also a simple example of hierarchical-star organization.

### How does it work?

Imagine that our college has two separate buildings.

- Building A has its own star network.
- Building B has its own star network.
- Both networks connect to a common central network.

The overall network combines multiple network arrangements.

### Advantages

- Flexible network design.
- Suitable for large organizations.
- Easy to expand different network sections.
- Can combine the strengths of different topologies.
- Can be designed according to organizational needs.

### Disadvantages

- Design and configuration can be complex.
- Installation cost can be high.
- Troubleshooting may require understanding multiple topologies.
- Overall reliability depends on the selected components and design.

### 🏠 Real-Life Analogy

Imagine a large city containing different road systems.

One area may have circular roads, another may have a grid system, and highways connect both areas.

The complete city uses a combination of arrangements.

### Applications

- Large universities.
- Corporate networks.
- Banking networks.
- Enterprise networks.
- Large organizational infrastructure.

---

# 4. 📊 Comparison of Network Topologies

Let's compare all the topologies we have explored.

| Topology | Basic Structure | Major Advantage | Major Disadvantage |
|---|---|---|---|
| Point-to-Point | Direct link between two devices | Simple dedicated connection | Connects only two endpoints per link |
| Bus | Common backbone cable | Simple shared structure | Backbone failure affects the network |
| Star | Devices connect to central device | Easy management and expansion | Central device is a dependency |
| Ring | Devices form a closed loop | Organized communication | A single break can affect a basic ring |
| Mesh | Multiple direct links | High redundancy | Expensive and complex |
| Tree | Hierarchical branches | Suitable for large networks | Upper-level failures can affect branches |
| Hybrid | Combination of topologies | Flexible design | Complex implementation |

---

# 5. 🏫 Case Study: Designing Our College Computer Laboratory

Now let's apply our knowledge.

Our college has given us the responsibility of designing a network for:

- 30 student computers.
- 1 teacher's computer.
- 1 network printer.
- 1 central network connection.
- Internet access.

Which topology should we select?

### Step 1: Understand the Requirements

We need:

- Reliable communication.
- Easy maintenance.
- Simple expansion.
- Individual computer connectivity.
- Centralized network management.

### Step 2: Select a Suitable Design

A star-based arrangement is a practical choice for this laboratory.

Every computer connects to a network switch.

### Step 3: Design the Network

```mermaid
flowchart TD
    I[Internet]
    R[Router]
    S[Central Switch]

    I --- R
    R --- S

    S --- PC1[Student PC 1]
    S --- PC2[Student PC 2]
    S --- PC3[Student PC 3]
    S --- PC4[Student PC 4]
    S --- PC5[Student PC 5]

    S --- T[Teacher PC]
    S --- P[Network Printer]
```

*Simplified diagram: the five student computers represent the 30 student computers in the laboratory.*

### Step 4: Understand the Data Flow

Suppose Student Computer 1 wants to print a document.

1. The student sends a print request.
2. The request travels through the network cable.
3. The central switch receives the Ethernet frame.
4. The switch forwards the frame toward the printer.
5. The printer receives the request.
6. The document is printed.

### Step 5: Future Expansion

Suppose our college adds another laboratory containing 30 computers.

We can connect another access switch to the college's distribution network.

This gives us a larger hierarchical-star network.

**Final Design:** For a typical modern college LAN, star-based or hierarchical-star topology is a practical and commonly used choice.

---

# 6. 🌍 Real-World Understanding: Do Networks Use Only One Topology?

Not necessarily!

In real-world networks, different topologies are often combined.

For example:

- A computer laboratory may use Star topology.
- Different laboratories may connect through a Tree-like hierarchical structure.
- Important routers may use Partial Mesh connections.
- Wireless devices may connect through access points.

Therefore, modern networks are often more complex than a single textbook diagram.

The topology is selected according to:

- Network size.
- Budget.
- Performance requirements.
- Reliability requirements.
- Security requirements.
- Future expansion.

---

# 7. 🎯 Why Does Network Topology Matter?

Choosing the correct topology is important because it affects the complete network.

### Performance 🚀
The arrangement of devices and communication links can influence network traffic and performance.

### Cost 💰
Different topologies require different amounts of cables, switches and other equipment.

### Reliability 🛡️
Some arrangements provide alternative communication paths, while others depend heavily on one connection or device.

### Scalability 📈
A good topology should allow new computers and network devices to be added without redesigning everything.

### Maintenance 🔧
A well-designed topology makes it easier for network administrators to identify and solve problems.

---

# 8. 🔗 Related Topics

- [Introduction to Computer Networks](01-Introduction-to-Computer-Networks.md)
- [Need and Importance of Networking](02-Need-and-Importance-of-Networking.md)
- [Characteristics of Computer Networks](03-Characteristics-of-Computer-Networks.md)
- [Components of Computer Networks](04-Components-of-Computer-Networks.md)
- [Types of Computer Networks](05-Types-of-Computer-Networks.md)

**Next Topic:** [Network Architecture](07-Network-Architecture.md)

---

*🌐 A network is not just about connecting computers. It is about designing the right communication structure so that every device can work together efficiently.*

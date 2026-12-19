
# 🧭 Routing and Routing Protocols

## 1. 🌐 What is Routing?

Imagine travelling from Rairangpur to Delhi.

You have multiple possible routes:

- Rairangpur → Bhubaneswar → Kolkata → Delhi
- Rairangpur → Jamshedpur → Varanasi → Delhi

Which route should you choose?

You need to select a suitable path based on distance, traffic, travel time and other factors.

Computer networks face a similar situation.

**Routing** is the process of selecting a suitable path for packets to travel from a source network to a destination network.

The Network Layer performs routing with the help of routers and routing protocols.

### Real-Life Network Example

```mermaid
flowchart LR
    A["💻 Source"] --> B["Router A"]
    B --> C["Router B"]
    B --> D["Router C"]
    C --> E["Router D"]
    D --> E
    E --> F["🖥️ Destination"]

    classDef device fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef router fill:#14532d,color:#fff,stroke:#4ade80

    class A,F device
    class B,C,D,E router
```

Here, routers help packets move through different networks until they reach the destination.

---

## 2. 🛣️ What is a Router?

A **Router** is a networking device that connects different IP networks and forwards packets between them.

Example:

Your home router connects your home network to your ISP's network.

### How Does a Router Work?

1. Receives an IP packet.
2. Reads the destination IP address.
3. Checks its routing table.
4. Selects the best matching route.
5. Forwards the packet through the appropriate interface.

```mermaid
flowchart TD
    A["📦 Incoming Packet"] --> B["Read Destination IP"]
    B --> C["Check Routing Table"]
    C --> D["Choose Best Route"]
    D --> E["Select Next Hop"]
    E --> F["Forward Packet"]

    classDef start fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef process fill:#854d0e,color:#fff,stroke:#facc15
    classDef end fill:#14532d,color:#fff,stroke:#4ade80

    class A start
    class B,C,D,E process
    class F end
```

---

## 3. 📋 What is a Routing Table?

A **Routing Table** is a collection of information maintained by a router to decide where packets should be forwarded.

Think of it as a map containing directions to different destinations.

A routing table commonly contains:

- Destination Network
- Subnet Mask / Prefix
- Next Hop
- Outgoing Interface
- Metric

### Example Routing Table

| Destination Network | Next Hop | Interface |
|---|---|---|
| 192.168.1.0/24 | Directly Connected | eth0 |
| 10.0.0.0/8 | 192.168.1.1 | eth1 |
| 172.16.0.0/16 | 192.168.1.2 | eth2 |
| 0.0.0.0/0 | 192.168.1.254 | eth3 |

This is an illustrative table. Actual router tables may contain additional fields.

### What is Next Hop?

The next hop is the next router or network destination to which a packet should be forwarded.

Example:

```text
Source
  |
  v
Router A
  |
  | Next Hop = Router B
  v
Router B
  |
  v
Destination
```

### What is Default Route?

A default route is used when no more specific route matches the destination address.

In IPv4, it is represented as:

```text
0.0.0.0/0
```

It basically means:

"If no specific route is available, send the packet this way."

---

## 4. 🎯 How Does a Router Select a Route?

A router may have multiple routes available.

It uses the **Longest Prefix Match** rule to select the most specific matching route.

### Example

Suppose a router has these entries:

```text
192.168.0.0/16
192.168.1.0/24
192.168.1.128/25
```

A packet arrives with destination:

```text
192.168.1.150
```

All three routes match this address.

But `/25` is the longest and most specific matching prefix.

Therefore, the router selects:

```text
192.168.1.128/25
```

**Remember:** Longest Prefix Match means selecting the matching route with the greatest number of network prefix bits.

---

## 5. 🔀 Types of Routing

There are two major types of routing.

### A. Static Routing

Static routing means the network administrator manually configures routes on a router.

Example:

An administrator manually enters a route:

```text
Destination: 192.168.10.0/24
Next Hop:    192.168.1.2
```

The router uses this configured route to forward packets.

```mermaid
flowchart TD
    A["Administrator"] --> B["Manually Configures Route"]
    B --> C["Router Stores Route"]
    C --> D["Packet Forwarding"]

    classDef admin fill:#854d0e,color:#fff,stroke:#facc15
    classDef router fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef result fill:#14532d,color:#fff,stroke:#4ade80

    class A,B admin
    class C router
    class D result
```

**Advantages:**
- Simple for small networks.
- No routing-update traffic.
- Gives administrators direct control.

**Disadvantages:**
- Manual configuration is required.
- Difficult to manage in large networks.
- Changes in network topology require manual updates.

### B. Dynamic Routing

Dynamic routing allows routers to automatically learn and update routes using routing protocols.

Routers exchange routing information and adapt when network conditions or topology change.

```mermaid
flowchart TD
    A["Router A"] <-->|"Routing Updates"| B["Router B"]
    B <-->|"Routing Updates"| C["Router C"]
    A <-->|"Routing Updates"| C

    classDef router fill:#1e3a8a,color:#fff,stroke:#60a5fa
    class A,B,C router
```

**Advantages:**
- Automatically learns routes.
- Suitable for large networks.
- Can adapt to topology changes.
- Reduces manual configuration.

**Disadvantages:**
- More complex configuration.
- Uses processing power and network resources.
- May require time to converge after changes.

### Static vs Dynamic Routing

| Feature | Static Routing | Dynamic Routing |
|---|---|---|
| Configuration | Manual | Automatic learning |
| Route Updates | Manual | Protocol-based |
| Complexity | Lower in small networks | Higher |
| Scalability | Limited | Better |
| Network Changes | Manual adjustment | Can adapt automatically |
| Example | Manually configured route | OSPF, RIP, BGP |

---

## 6. 📡 What are Routing Protocols?

A **Routing Protocol** is a set of rules that routers use to exchange routing information and learn routes.

Think of routers as people sharing maps with one another.

Every router learns about available paths and uses that information to make routing decisions.

Important routing protocols include:

1. RIP
2. OSPF
3. EIGRP
4. BGP

Let's understand the major ones.

---

## 7. 🟢 RIP (Routing Information Protocol)

RIP stands for **Routing Information Protocol**.

It is a distance-vector routing protocol.

RIP selects routes using **Hop Count**.

### What is Hop Count?

Hop count means the number of routers a packet must pass through to reach a destination network.

Example:

```text
Source
  |
  v
Router A (Hop 1)
  |
  v
Router B (Hop 2)
  |
  v
Router C (Hop 3)
  |
  v
Destination
```

Total Hop Count = 3

RIP generally prefers the route with the lowest hop count.

### Important RIP Features

- Uses hop count as its routing metric.
- Maximum usable hop count = 15.
- Hop count 16 means the destination is unreachable.
- Periodically shares routing information.
- Uses UDP port 520.

### RIP Example

Suppose two paths are available:

```text
Path A:
Source → R1 → R2 → Destination
Hop Count = 2

Path B:
Source → R3 → R4 → R5 → Destination
Hop Count = 3
```

RIP selects Path A because it has fewer hops.

**Limitation:** RIP does not consider bandwidth or actual delay when selecting routes.

---

## 8. 🔵 OSPF (Open Shortest Path First)

OSPF stands for **Open Shortest Path First**.

It is a link-state routing protocol.

Unlike RIP, OSPF maintains information about network topology and calculates shortest paths using the **Dijkstra Shortest Path First algorithm**.

### How OSPF Works

1. Routers discover their neighbours.
2. They exchange link-state information.
3. Routers build a topology database.
4. Each router calculates suitable paths.
5. Routes are added to the routing table.

```mermaid
flowchart TD
    A["Discover Neighbours"] --> B["Exchange Link-State Information"]
    B --> C["Build Topology Database"]
    C --> D["Run Dijkstra Algorithm"]
    D --> E["Calculate Best Paths"]
    E --> F["Update Routing Table"]

    classDef step fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef result fill:#14532d,color:#fff,stroke:#4ade80

    class A,B,C,D,E step
    class F result
```

### What is Link State?

Link state describes information about a router's connected links, including their status and cost.

OSPF uses this information to understand the network topology.

### Important OSPF Features

- Link-state routing protocol.
- Uses Dijkstra's algorithm.
- Uses cost as its routing metric.
- Supports hierarchical network design using areas.
- Commonly used in medium and large enterprise networks.
- Runs directly over IP using protocol number 89.

---

## 9. 🌍 BGP (Border Gateway Protocol)

BGP stands for **Border Gateway Protocol**.

It is the main inter-domain routing protocol used to exchange routing information between different Autonomous Systems (ASes) on the Internet.

### What is an Autonomous System (AS)?

An Autonomous System is a group of IP networks and routers operated under a common routing policy.

Every public AS has an Autonomous System Number (ASN).

Examples of organisations operating autonomous systems include:

- Internet Service Providers
- Large technology companies
- Universities and research networks

### How BGP Works

Imagine different Internet service providers connected to each other.

They need to exchange information about which IP networks they can reach.

BGP allows them to advertise and learn routes.

```mermaid
flowchart LR
    A["AS 100<br/>ISP A"] <-->|"BGP"| B["AS 200<br/>ISP B"]
    B <-->|"BGP"| C["AS 300<br/>ISP C"]
    A <-->|"BGP"| C

    classDef as fill:#1e3a8a,color:#fff,stroke:#60a5fa
    class A,B,C as
```

### Important BGP Features

- Used for inter-domain routing.
- Exchanges routing information between Autonomous Systems.
- Uses path attributes and routing policies to select routes.
- Uses TCP port 179.
- Supports large-scale Internet routing.

**Important:** BGP does not simply select the geographically shortest route. Policy and path attributes play major roles.

---

## 10. ⚖️ Comparison of Routing Protocols

| Feature | RIP | OSPF | BGP |
|---|---|---|---|
| Type | Distance Vector | Link State | Path Vector |
| Main Use | Internal routing | Internal routing | Inter-domain routing |
| Metric / Selection | Hop Count | Cost | Path attributes and policies |
| Algorithm | Bellman-Ford family | Dijkstra | Path-vector decision process |
| Maximum Hop Count | 15 usable | No RIP-style limit | No RIP-style limit |
| Transport | UDP 520 | IP Protocol 89 | TCP 179 |

### Simple Memory Trick

```text
RIP  → Counts Hops
OSPF → Calculates Shortest Paths
BGP  → Connects Autonomous Systems
```

---

## 11. 🏢 What is an Autonomous System (AS)?

An Autonomous System is an important concept in Internet routing.

Think of the Internet as a collection of large organisations managing their own networks.

Each organisation can operate its own AS.

```mermaid
flowchart TD
    A["🌍 Internet"] --> B["AS 100 - ISP A"]
    A --> C["AS 200 - ISP B"]
    A --> D["AS 300 - ISP C"]

    B --> E["Customers"]
    C --> F["Customers"]
    D --> G["Customers"]

    classDef internet fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef as fill:#854d0e,color:#fff,stroke:#facc15
    classDef users fill:#14532d,color:#fff,stroke:#4ade80

    class A internet
    class B,C,D as
    class E,F,G users
```

Routing within an AS is called **Intra-domain Routing**.

Routing between different ASes is called **Inter-domain Routing**.

| Type | Meaning | Examples |
|---|---|---|
| Intra-domain | Routing within one AS | RIP, OSPF |
| Inter-domain | Routing between ASes | BGP |

---

## 12. 🔄 Complete Journey of a Packet

Let's connect everything.

Suppose you open a website hosted in another country.

What happens?

1. Your device creates an IP packet.
2. Your local router receives the packet.
3. The router checks the destination IP address.
4. It searches its routing table.
5. It selects the next hop.
6. Other routers continue forwarding the packet.
7. Routing protocols help routers learn available routes.
8. The packet reaches the destination network.

```mermaid
flowchart TD
    A["💻 Source Device"] --> B["🏠 Local Router"]
    B --> C["Check Routing Table"]
    C --> D["Select Next Hop"]
    D --> E["🌐 Intermediate Routers"]
    E --> F["🌍 Destination Network"]
    F --> G["🖥️ Destination Device"]

    H["RIP / OSPF / BGP"] -.-> C
    H -.-> E

    classDef device fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef routing fill:#854d0e,color:#fff,stroke:#facc15
    classDef protocol fill:#7e22ce,color:#fff,stroke:#c084fc

    class A,G device
    class B,C,D,E,F routing
    class H protocol
```

Note: Routing protocols help routers learn routes; they are not necessarily involved in forwarding each individual packet.

---

# 🎯 Final Understanding

```mermaid
flowchart TD
    A["🧭 Routing"] --> B["Routing Table"]
    A --> C["Routing Types"]
    A --> D["Routing Protocols"]

    B --> E["Destination Network"]
    B --> F["Next Hop"]
    B --> G["Outgoing Interface"]

    C --> H["Static Routing"]
    C --> I["Dynamic Routing"]

    D --> J["RIP"]
    D --> K["OSPF"]
    D --> L["BGP"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef sub fill:#854d0e,color:#fff,stroke:#facc15
    classDef result fill:#14532d,color:#fff,stroke:#4ade80

    class A main
    class B,C,D sub
    class E,F,G,H,I,J,K,L result
```

### Remember These Concepts

- Routing → Selecting a suitable path.
- Router → Connects networks and forwards packets.
- Routing Table → Stores available routes.
- Next Hop → Next router or destination on the path.
- Static Routing → Manually configured routes.
- Dynamic Routing → Routes learned through protocols.
- RIP → Uses hop count.
- OSPF → Uses link-state information and Dijkstra's algorithm.
- BGP → Exchanges routes between Autonomous Systems.

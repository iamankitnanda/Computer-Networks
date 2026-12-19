
# 🌐 NETWORK ARCHITECTURE
### Computer Networks | 00 — Basics of Networking

---

## 1. What is Network Architecture?

Imagine a college computer laboratory.

There are 30 computers connected to a network. Students use these computers to access files, share printers and communicate with other computers.

But how does everything work together?

- Which computer provides services?
- Which computer requests services?
- How does information travel?
- What rules should every computer follow?

To manage all these things, we need a proper structure.

This structure is called **Network Architecture**.

### Definition

Network Architecture is the overall design and structure of a computer network that defines how devices communicate, how resources are shared and how different network components work together.

In simple words:

**Network Architecture = Blueprint or design of a computer network.**

### Visual Understanding

```mermaid
flowchart TD
    A["🌐 NETWORK ARCHITECTURE"] --> B["Devices"]
    A --> C["Communication"]
    A --> D["Protocols"]
    A --> E["Services"]

    B --> B1["Computers, Servers, Routers"]
    C --> C1["How devices exchange data"]
    D --> D1["Rules of communication"]
    E --> E1["File sharing, Printing, Internet"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa,stroke-width:2px
    classDef branch fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef detail fill:#dcfce7,color:#14532d,stroke:#22c55e

    class A main
    class B,C,D,E branch
    class B1,C1,D1,E1 detail
```

---

## 2. Main Components of Network Architecture

A network architecture consists of several important components.

### A. Network Devices

These are the physical devices that participate in a network.

Examples:

- Computer
- Server
- Router
- Switch
- Printer
- Smartphone

### B. Network Media

Network media provides the path through which data travels.

It can be:

**Wired Media**
- Twisted Pair Cable
- Coaxial Cable
- Optical Fiber

**Wireless Media**
- Wi-Fi
- Radio Waves
- Bluetooth

### C. Network Protocols

Protocols are rules that allow devices to communicate with each other.

Examples:

- TCP
- IP
- HTTP
- FTP
- DNS

Think of protocols as a common language understood by communicating devices.

### D. Network Services

Network services provide useful facilities to users and devices.

Examples:

- File Sharing
- Printer Sharing
- Email
- Web Services
- Internet Access

### Complete Architecture

```mermaid
flowchart TD
    A["🌐 Computer Network"] --> B["Network Devices"]
    A --> C["Network Media"]
    A --> D["Network Protocols"]
    A --> E["Network Services"]

    B --> B1["Router, Switch, PC"]
    C --> C1["Cable, Fiber, Wi-Fi"]
    D --> D1["TCP/IP, HTTP, DNS"]
    E --> E1["File, Printer, Web"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef component fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6
    classDef detail fill:#fef3c7,color:#78350f,stroke:#d97706

    class A main
    class B,C,D,E component
    class B1,C1,D1,E1 detail
```

---

## 3. Types of Network Architecture

Network architecture is commonly classified into two major types:

1. Client-Server Architecture
2. Peer-to-Peer Architecture

Let's understand them with examples.

---

# 4. CLIENT-SERVER ARCHITECTURE

### What is Client-Server Architecture?

Client-Server Architecture is a network model in which one or more central computers called **Servers** provide services and resources to other computers called **Clients**.

- Client = Requests a service.
- Server = Provides the requested service.

### Real-Life Example

Think about opening YouTube on your laptop.

1. You open YouTube.
2. Your laptop sends a request to YouTube's server.
3. The server processes the request.
4. The server sends the required video data.
5. Your laptop displays the video.

Your laptop is acting as a Client, while the server provides the service.

### Architecture Diagram

```mermaid
flowchart TD
    S["🖥️ CENTRAL SERVER"]

    A["💻 Client 1"]
    B["💻 Client 2"]
    C["📱 Client 3"]
    D["💻 Client 4"]

    A -->|"Request"| S
    B -->|"Request"| S
    C -->|"Request"| S
    D -->|"Request"| S

    S -->|"Response"| A
    S -->|"Response"| B
    S -->|"Response"| C
    S -->|"Response"| D

    classDef server fill:#fef3c7,color:#78350f,stroke:#d97706,stroke-width:3px
    classDef client fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px

    class S server
    class A,B,C,D client
```

### How Does It Work?

Let's understand step by step.

**Step 1 — Request**

The client sends a request to the server.

Example: A student requests a file from the college server.

**Step 2 — Processing**

The server receives and processes the request.

**Step 3 — Response**

The server sends the requested information back.

**Step 4 — Result**

The client receives and uses the information.

```mermaid
sequenceDiagram
    participant C as 💻 Client
    participant S as 🖥️ Server

    C->>S: Request a file
    S->>S: Process request
    S-->>C: Send requested file
    C->>C: Display / Save file
```

### Characteristics of Client-Server Architecture

1. Centralized management.
2. Dedicated servers provide services.
3. Multiple clients can connect to a server.
4. Data and resources can be centrally managed.
5. Security and access control can be managed centrally.

### Advantages

- Easy centralized management.
- Better control over resources.
- Centralized security management.
- Easy data sharing.
- Suitable for large organizations.

### Disadvantages

- Server failure can interrupt dependent services.
- Requires server hardware and maintenance.
- Heavy traffic can overload the server.
- Setup can be more expensive.

### Applications

- Banking systems
- College management systems
- Websites
- Email services
- Online shopping platforms

---

# 5. PEER-TO-PEER (P2P) ARCHITECTURE

### What is Peer-to-Peer Architecture?

Peer-to-Peer Architecture is a network model in which computers communicate and share resources directly with each other.

Each connected computer is called a **Peer**.

A peer can act as both:

- Client — when requesting resources.
- Server — when providing resources.

Unlike the traditional client-server model, there is no requirement for one dedicated central server to provide every shared resource.

### Real-Life Example

Imagine two friends sitting in a computer laboratory.

Student A has a PDF file.

Student B needs that PDF.

Instead of downloading it from a central server, Student A directly shares the file with Student B over the network.

This is an example of peer-to-peer sharing.

### Architecture Diagram

```mermaid
flowchart TD
    A["💻 Peer 1"]
    B["💻 Peer 2"]
    C["💻 Peer 3"]
    D["💻 Peer 4"]

    A <-->|"Share Data"| B
    A <-->|"Share Data"| C
    B <-->|"Share Data"| D
    C <-->|"Share Data"| D
    A <-->|"Share Data"| D

    classDef peer fill:#dcfce7,color:#14532d,stroke:#16a34a,stroke-width:2px

    class A,B,C,D peer
```

### How Does It Work?

Suppose four computers are connected in a peer-to-peer network.

1. Peer 1 contains a document.
2. Peer 2 requests that document.
3. Peer 1 sends the document directly.
4. Peer 2 receives it.

At the same time, Peer 2 can share another file with Peer 3.

```mermaid
sequenceDiagram
    participant A as 💻 Peer 1
    participant B as 💻 Peer 2
    participant C as 💻 Peer 3

    B->>A: Request document
    A-->>B: Send document
    C->>B: Request another file
    B-->>C: Send file
```

### Characteristics of P2P Architecture

1. No dedicated central server is required for basic resource sharing.
2. Every peer can provide and request resources.
3. Computers communicate directly.
4. Each peer manages its own shared resources.
5. Suitable for small networks and distributed resource sharing.

### Advantages

- Simple to set up for small networks.
- No dedicated central server required.
- Low initial cost.
- Resources can be shared directly.
- No single central server is required for every transaction.

### Disadvantages

- Difficult to manage large networks.
- Security can be harder to control.
- No centralized administration by default.
- Shared resources depend on individual peers being available.
- Backup and maintenance are less centralized.

### Applications

- Local file sharing
- Peer-to-peer file distribution
- Some multiplayer games
- Distributed communication systems

---

# 6. CLIENT-SERVER VS PEER-TO-PEER

| Feature | Client-Server | Peer-to-Peer |
|---|---|---|
| Structure | Centralized service model | Distributed sharing model |
| Server | Dedicated server(s) | No dedicated central server required |
| Control | Centrally managed | Distributed among peers |
| Cost | Can be higher | Usually lower initially |
| Security | Centralized control is easier | Security management can be harder |
| Scalability | Can scale with server infrastructure | Depends on peer participation and design |
| Failure | Server failure can affect dependent services | No single central server is required |
| Example | Banking website | Direct file sharing |

### Visual Comparison

```mermaid
flowchart TB
    subgraph CS["CLIENT-SERVER"]
        direction TB
        S["🖥️ SERVER"]
        C1["Client 1"] --> S
        C2["Client 2"] --> S
        C3["Client 3"] --> S
    end

    subgraph P2P["PEER-TO-PEER"]
        direction TB
        P1["Peer 1"] <--> P2["Peer 2"]
        P2 <--> P3["Peer 3"]
        P1 <--> P3
    end

    classDef server fill:#fef3c7,color:#78350f,stroke:#d97706,stroke-width:2px
    classDef client fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef peer fill:#dcfce7,color:#14532d,stroke:#16a34a

    class S server
    class C1,C2,C3 client
    class P1,P2,P3 peer
```

---

# 7. TWO IMPORTANT ARCHITECTURE CONCEPTS

## A. Two-Tier Architecture

Two-tier architecture divides an application into two main layers:

1. Client Layer
2. Database Server Layer

The client communicates directly with the database server.

### Example

A desktop application directly connects to a database to retrieve student information.

```mermaid
flowchart TD
    A["💻 Client Application"] <-->|"Request / Response"| B["🗄️ Database Server"]

    classDef client fill:#dbeafe,color:#1e3a8a,stroke:#2563eb,stroke-width:2px
    classDef database fill:#dcfce7,color:#14532d,stroke:#16a34a,stroke-width:2px

    class A client
    class B database
```

**Advantages:**
- Simple architecture.
- Easy to develop for small applications.
- Direct communication.

**Disadvantages:**
- Client may need database connection details.
- Harder to manage a large number of clients.
- Business logic may be spread across clients.

## B. Three-Tier Architecture

Three-tier architecture divides an application into three layers:

1. Presentation Layer
2. Application Layer
3. Database Layer

### Understanding Each Layer

**1. Presentation Layer**

This is the user interface.

Examples:
- Website
- Mobile application
- Desktop interface

**2. Application Layer**

This layer contains business logic and processes requests.

Examples:
- Login verification
- Payment processing
- Order calculation

**3. Database Layer**

This layer stores and manages application data.

Examples:
- User information
- Product details
- Orders

### Architecture Diagram

```mermaid
flowchart TD
    A["👤 User"] --> B["🎨 Presentation Layer"]
    B --> C["⚙️ Application Layer"]
    C --> D["🗄️ Database Layer"]

    D -->|"Data Response"| C
    C -->|"Result"| B
    B -->|"Display"| A

    classDef user fill:#fef3c7,color:#78350f,stroke:#d97706
    classDef presentation fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef application fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6
    classDef database fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A user
    class B presentation
    class C application
    class D database
```

### Real-Life Example: Online Shopping

| Layer | Responsibility |
|---|---|
| Presentation | Displays products and shopping cart |
| Application | Processes orders and payments |
| Database | Stores customers, products and orders |

**Advantages:**
- Better separation of responsibilities.
- Easier maintenance.
- Improved security design.
- Business logic is centralized in the application layer.
- Easier to scale individual layers.

**Disadvantages:**
- More complex than two-tier architecture.
- Requires additional infrastructure.
- Communication between layers introduces overhead.

---

# 8. TWO-TIER VS THREE-TIER ARCHITECTURE

| Feature | Two-Tier | Three-Tier |
|---|---|---|
| Layers | 2 | 3 |
| Client communication | Directly with database | Through application layer |
| Business logic | Often in client or database | Application layer |
| Complexity | Lower | Higher |
| Maintenance | Harder as clients grow | Better separation |
| Example | Desktop database application | Modern web application |

---

# 9. COMPLETE REVISION MAP

```mermaid
flowchart TD
    A["🌐 NETWORK ARCHITECTURE"] --> B["Network Models"]
    A --> C["Application Tiers"]

    B --> D["Client-Server"]
    B --> E["Peer-to-Peer"]

    D --> F["Central Server"]
    D --> G["Multiple Clients"]

    E --> H["Direct Peer Communication"]
    E --> I["Resource Sharing"]

    C --> J["Two-Tier"]
    C --> K["Three-Tier"]

    J --> L["Client + Database"]
    K --> M["Presentation + Application + Database"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa,stroke-width:2px
    classDef model fill:#dbeafe,color:#1e3a8a,stroke:#2563eb
    classDef tier fill:#ede9fe,color:#5b21b6,stroke:#8b5cf6
    classDef detail fill:#dcfce7,color:#14532d,stroke:#16a34a

    class A main
    class B,C model
    class D,E,J,K tier
    class F,G,H,I,L,M detail
```

---

## 🧠 FINAL UNDERSTANDING

Remember these four concepts:

- **Network Architecture:** The overall blueprint of a network.
- **Client-Server:** Clients request services from dedicated servers.
- **Peer-to-Peer:** Peers directly share resources with one another.
- **Three-Tier Architecture:** An application is divided into Presentation, Application and Database layers.

### Real-Life Connection

When you open an online shopping application:

1. You interact with the Presentation Layer.
2. The Application Layer processes your request.
3. The Database Layer retrieves the required information.
4. The server sends the response back to your device.

That's networked application architecture in action! 🚀

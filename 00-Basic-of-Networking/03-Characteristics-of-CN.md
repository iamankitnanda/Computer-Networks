
# 🌐 Characteristics of Computer Networks

## 1. Introduction

A computer network connects multiple devices to exchange information and share resources.

However, simply connecting computers does not make a network efficient.

A good computer network should provide fast communication, reliable services, proper security and the ability to handle increasing numbers of users.

These important properties are known as the **Characteristics of Computer Networks**.

The major characteristics are:

1. Performance
2. Reliability
3. Security
4. Scalability
5. Resource Sharing
6. Availability
7. Flexibility

---

## 2. Performance ⚡

Performance refers to how efficiently a computer network transfers data between connected devices.

A high-performance network should transfer information quickly with minimum delay.

Network performance is commonly evaluated using the following parameters:

### A. Bandwidth

Bandwidth refers to the maximum data-carrying capacity of a network connection over a given period.

It is generally measured in bits per second (bps).

Common units:
- Kbps – Kilobits per second
- Mbps – Megabits per second
- Gbps – Gigabits per second

**Example:**

Suppose your Internet connection has a bandwidth of 100 Mbps.

It means the connection has a maximum theoretical capacity of 100 megabits per second.

Actual data transfer speeds may be lower due to network conditions and other factors.

### B. Throughput

Throughput is the actual amount of data successfully transferred through a network per unit of time.

**Example:**

Suppose your network connection has a bandwidth of 100 Mbps, but you are actually receiving data at 75 Mbps.

Then:
- Bandwidth = 100 Mbps
- Throughput = 75 Mbps

### C. Latency

Latency is the time taken by data to travel from its source to its destination.

It is generally measured in milliseconds (ms).

Lower latency means less communication delay.

**Example:**

During an online video game:
- Low latency provides a quicker response.
- High latency causes noticeable delays.

### D. Response Time

Response time is the total time taken by a system or network service to respond to a user's request.

**Example:**

When you open a website, response time refers to how long it takes for the website to respond to your request.

### 📊 Relationship Between Performance Parameters

```mermaid
flowchart TD
    A["Network Performance"] --> B["Bandwidth"]
    A --> C["Throughput"]
    A --> D["Latency"]
    A --> E["Response Time"]
    B --> F["Data Carrying Capacity"]
    C --> G["Actual Data Transfer"]
    D --> H["Communication Delay"]
    E --> I["Time to Receive a Response"]
```

**Important:** Bandwidth and throughput are related but not identical. Bandwidth represents capacity, while throughput represents actual achieved data transfer.

---

## 3. Reliability 🛡️

Reliability refers to the ability of a computer network to perform its functions correctly and consistently over time.

A reliable network should minimize failures and recover from problems effectively.

### Important Factors of Reliability

**A. Failure Frequency**

It refers to how often a network or its components fail.

A network with fewer failures is generally more reliable.

**B. Recovery Time**

It is the time required for a network to return to normal operation after a failure.

**C. Fault Tolerance**

Fault tolerance is the ability of a network to continue providing services even when some components fail.

**Example:**

A company may maintain two network connections.

If the primary connection fails, the backup connection can provide an alternative communication path.

This helps maintain network availability.

### 📊 Reliability Example

```mermaid
flowchart TD
    A["Primary Network Connection"] --> B{"Connection Working?"}
    B -->|Yes| C["Normal Communication"]
    B -->|No| D["Activate Backup Connection"]
    D --> E["Continue Communication"]
```

---

## 4. Security 🔒

Network security refers to protecting network devices, information and services from unauthorized access, misuse and cyberattacks.

It ensures that only authorized users can access permitted network resources.

### Main Objectives of Network Security

**A. Confidentiality**

Confidentiality ensures that information is accessible only to authorized users.

Example: Encryption protects private messages from unauthorized reading.

**B. Integrity**

Integrity ensures that data is not modified or altered without authorization.

Example: A banking transaction should not be changed by an unauthorized person.

**C. Availability**

Availability ensures that authorized users can access network services whenever they are needed.

Example: A banking website should remain accessible to customers.

These three principles are commonly known as the **CIA Triad**.

### 📊 CIA Triad

```mermaid
flowchart TD
    A["Network Security"] --> B["Confidentiality"]
    A --> C["Integrity"]
    A --> D["Availability"]
    B --> E["Prevent Unauthorized Access"]
    C --> F["Protect Data Accuracy"]
    D --> G["Maintain Service Access"]
```

### Common Network Security Measures

- Authentication
- Password protection
- Encryption
- Firewalls
- Access control
- Antivirus and security software

---

## 5. Scalability 📈

Scalability refers to the ability of a computer network to expand and handle an increasing number of devices, users and communication requirements without requiring a complete redesign.

A scalable network can grow according to the needs of an organization.

**Example:**

Suppose a college initially has 50 computers connected to a network.

Later, the college expands its laboratory and adds 150 more computers.

A scalable network should support this expansion through suitable additional network equipment and configuration.

### 📊 Network Expansion

```mermaid
flowchart TD
    A["Initial Network"] --> B["50 Computers"]
    B --> C["Network Expansion"]
    C --> D["200 Computers"]
    D --> E["Larger Network Infrastructure"]
```

### Importance of Scalability

- Supports future expansion.
- Allows more users to connect.
- Supports additional services.
- Reduces the need for complete network replacement.

---

## 6. Resource Sharing 🔄

Resource sharing is the ability of multiple users or computers to access common hardware, software and data resources through a network.

### Types of Shared Resources

**A. Hardware Resources**
- Printers
- Storage devices
- Scanners
- Servers

**B. Software Resources**
- Shared applications
- Licensed software
- Network-based services

**C. Data Resources**
- Files
- Databases
- Documents
- Educational materials

**Example:**

In a computer laboratory, 30 computers can use one common network printer.

This reduces the requirement for individual printers.

---

## 7. Availability ⏱️

Availability refers to the ability of a network or its services to remain accessible and operational whenever required.

High availability is especially important for services that must operate continuously.

**Example:**

Online banking services should be accessible to customers throughout the day.

If the banking network frequently becomes unavailable, customers may be unable to complete transactions.

### Factors Affecting Availability

- Hardware failures
- Network connection failures
- Power interruptions
- Software problems
- Cyberattacks

### Improving Availability

- Backup power supplies
- Redundant network connections
- Backup servers
- Regular maintenance
- Fault-tolerant infrastructure

---

## 8. Flexibility 🔧

Flexibility refers to the ability of a network to adapt to changing requirements and support different devices, applications and communication technologies.

A flexible network can be modified or upgraded without rebuilding the entire system.

**Example:**

A company may initially connect its computers using Ethernet cables.

Later, it can introduce Wi-Fi access points to support smartphones and laptops.

This makes the network more flexible for different users and devices.

---

## 9. Interoperability 🔗

Interoperability is the ability of different devices, systems and software from different manufacturers to communicate and work together.

It is achieved through common communication standards and protocols.

**Example:**

A laptop manufactured by ASUS can communicate with a router manufactured by TP-Link.

Both devices can communicate because they support common networking standards such as Wi-Fi and TCP/IP.

---

## 10. Comparison of Important Network Characteristics

| Characteristic | Meaning |
|---|---|
| Performance | Efficiency of data communication |
| Reliability | Ability to operate consistently |
| Security | Protection of network resources and data |
| Scalability | Ability to expand the network |
| Resource Sharing | Sharing common resources |
| Availability | Accessibility of network services |
| Flexibility | Ability to adapt to changes |
| Interoperability | Ability of different systems to work together |

---

## 11. Real-Life Example: Characteristics of a College Network

Consider a college with multiple departments, computer laboratories and administrative offices.

A properly designed college network should have the following properties:

1. **Performance:** Students should be able to access educational resources without unnecessary delays.

2. **Reliability:** The network should continue operating consistently.

3. **Security:** Only authorized people should access administrative records.

4. **Scalability:** More computers should be added when the college expands.

5. **Resource Sharing:** Multiple computers should be able to use shared printers and storage.

6. **Availability:** Important college services should remain accessible when required.

7. **Flexibility:** The network should support wired and wireless devices.

8. **Interoperability:** Devices from different manufacturers should communicate properly.

---

## 12. Summary 📝

The characteristics of computer networks describe the important properties that make a network efficient, dependable and useful.

The major characteristics include:

- Performance
- Reliability
- Security
- Scalability
- Resource Sharing
- Availability
- Flexibility
- Interoperability

A properly designed network should provide efficient data communication, protect information, support future expansion and remain accessible to authorized users.

Understanding these characteristics helps us understand how modern computer networks are designed and maintained.

---

## 🔗 Related Topics

- [Introduction to Computer Networks](01-Introduction-to-Computer-Networks.md)
- [Need and Importance of Networking](02-Need-and-Importance-of-Networking.md)
- [Components of Computer Networks](04-Components-of-Computer-Networks.md)

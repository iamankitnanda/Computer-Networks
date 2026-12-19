
# 🔐 Network Security and Commands

## 1. Introduction

Connecting computers through a network makes communication and resource sharing easier.

But networks also face security risks.

For example:

- Unauthorized users may try to access a network.
- Attackers may attempt to steal sensitive information.
- Malware may spread between connected devices.
- Network traffic may be monitored or interrupted.

To protect networks, we use different security mechanisms.

We also use networking commands to check connectivity, identify problems and troubleshoot network connections.

In this file, we will cover:

1. Network Security Basics
2. Firewall
3. Proxy Server
4. VPN
5. Common Network Threats
6. Network Troubleshooting Commands

---

# 2. Network Security

## 🧠 What is Network Security?

Network Security refers to the methods, technologies and practices used to protect a computer network from unauthorized access, misuse, modification and attacks.

Its main purpose is to protect:

- Data
- Devices
- Network resources
- Communication
- User privacy

### Main Goals of Network Security – CIA Triad

The CIA Triad represents three important principles of information security.

### 1. Confidentiality

Confidentiality means only authorized people should be able to access sensitive information.

**Example:** Your banking password should not be visible to unauthorized people.

### 2. Integrity

Integrity means information should remain accurate and should not be modified without authorization.

**Example:** The amount in a bank transaction should not be changed by an unauthorized person.

### 3. Availability

Availability means systems and information should be accessible to authorized users when needed.

**Example:** A banking website should remain available when customers need to use it.

### CIA Triad Diagram

```mermaid
flowchart TD
    A["🔐 Information Security"]

    A --> B["Confidentiality"]
    A --> C["Integrity"]
    A --> D["Availability"]

    B --> E["Only authorized access"]
    C --> F["Accurate and unchanged data"]
    D --> G["Accessible when required"]

    classDef main fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef principle fill:#fef3c7,stroke:#d97706,color:#111827
    classDef result fill:#dcfce7,stroke:#16a34a,color:#111827

    class A main
    class B,C,D principle
    class E,F,G result
```

---

# 3. Firewall

## 🧠 What is a Firewall?

A Firewall is a network security system that monitors and controls incoming and outgoing network traffic based on predefined security rules.

It acts like a security guard between trusted and untrusted networks.

### Real-Life Example

Imagine a college has a security gate.

- Authorized people are allowed to enter.
- Unauthorized people are stopped.
- Security staff check who can enter.

A firewall performs a similar job for network traffic.

### Diagram

```mermaid
flowchart LR
    A["🌍 Internet<br/>Untrusted Network"] --> B["🛡️ Firewall"]
    B -->|"Allowed Traffic"| C["🏢 Private Network"]
    B -.->|"Blocked Traffic"| D["🚫 Unauthorized Access"]

    classDef outside fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef firewall fill:#fef3c7,stroke:#d97706,color:#111827
    classDef inside fill:#dcfce7,stroke:#16a34a,color:#111827

    class A,D outside
    class B firewall
    class C inside
```

### How a Firewall Works

1. Network traffic reaches the firewall.
2. The firewall checks the traffic against its configured rules.
3. It determines whether the traffic is allowed or blocked.
4. Allowed traffic continues.
5. Blocked traffic is denied.

### Types of Firewalls

| Type | Description |
|---|---|
| Packet Filtering Firewall | Filters packets using information such as IP addresses, ports and protocols |
| Stateful Firewall | Tracks active network connections and evaluates traffic in connection context |
| Proxy Firewall | Acts as an intermediary between clients and destination servers |
| Next-Generation Firewall (NGFW) | Provides advanced inspection and security features |

### Advantages

- Controls network access.
- Helps block unauthorized connections.
- Can restrict traffic using security rules.
- Helps protect private networks.

### Limitations

- Cannot stop every type of cyberattack.
- Incorrect configuration can create security gaps.
- Cannot replace other security measures such as updates and authentication.

**Remember:** A firewall is an important security layer, not a complete guarantee of security.

---

# 4. Proxy Server

## 🧠 What is a Proxy Server?

A Proxy Server acts as an intermediary between a client and another server.

Instead of directly communicating with the destination server, the client sends its request through the proxy.

The proxy forwards the request and returns the response.

### Real-Life Example

Imagine you ask a college librarian to collect a book from another department.

You communicate with the librarian instead of going directly to that department.

The librarian acts as an intermediary.

Similarly, a proxy server handles requests between clients and destination servers.

### Diagram

```mermaid
flowchart LR
    A["💻 Client"] --> B["🖥️ Proxy Server"]
    B --> C["🌐 Destination Server"]

    C --> B
    B --> A

    classDef client fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef proxy fill:#fef3c7,stroke:#d97706,color:#111827
    classDef server fill:#dcfce7,stroke:#16a34a,color:#111827

    class A client
    class B proxy
    class C server
```

### How Proxy Works

1. The client sends a request to the proxy server.
2. The proxy receives the request.
3. It forwards the request to the destination server.
4. The destination server sends a response.
5. The proxy returns the response to the client.

### Types of Proxy Servers

**1. Forward Proxy**

A forward proxy acts on behalf of clients.

It is commonly used to control or manage users' access to external websites.

**2. Reverse Proxy**

A reverse proxy acts on behalf of one or more destination servers.

It receives requests from clients and forwards them to suitable backend servers.

### Reverse Proxy Diagram

```mermaid
flowchart TD
    A["👥 Multiple Clients"] --> B["🌐 Reverse Proxy"]
    B --> C["🖥️ Server 1"]
    B --> D["🖥️ Server 2"]
    B --> E["🖥️ Server 3"]

    classDef client fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef proxy fill:#fef3c7,stroke:#d97706,color:#111827
    classDef server fill:#dcfce7,stroke:#16a34a,color:#111827

    class A client
    class B proxy
    class C,D,E server
```

### Advantages

- Can hide clients' IP addresses from destination servers.
- Can filter and control access.
- Can cache frequently requested content.
- Reverse proxies can distribute requests among backend servers.

### Limitations

- A proxy does not automatically encrypt all communication.
- A poorly managed proxy can create privacy risks.
- It can become a performance bottleneck.

---

# 5. VPN (Virtual Private Network)

## 🧠 What is a VPN?

VPN stands for **Virtual Private Network**.

It creates an encrypted connection, commonly called a tunnel, between a device and a VPN endpoint over another network.

It helps protect data while travelling across untrusted networks.

### Real-Life Example

Imagine connecting your laptop to public Wi-Fi at a railway station.

A VPN can create an encrypted tunnel between your laptop and a VPN server.

This helps protect supported network traffic from being read by people monitoring the local network.

### VPN Diagram

```mermaid
flowchart LR
    A["💻 Your Device"] --> B["🔐 Encrypted VPN Tunnel"]
    B --> C["🌐 VPN Server"]
    C --> D["🌍 Internet"]

    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef tunnel fill:#fef3c7,stroke:#d97706,color:#111827
    classDef internet fill:#dcfce7,stroke:#16a34a,color:#111827

    class A device
    class B tunnel
    class C,D internet
```

### How VPN Works

1. The device establishes a connection with a VPN server.
2. The VPN software creates an encrypted tunnel.
3. Supported network traffic travels through this tunnel.
4. The VPN server forwards the traffic toward its destination.
5. Responses return through the VPN connection.

### Types of VPN

| Type | Purpose |
|---|---|
| Remote Access VPN | Connects an individual device to a private network |
| Site-to-Site VPN | Connects two or more separate networks |

### Advantages

- Encrypts supported network traffic.
- Helps protect communication on public Wi-Fi.
- Allows secure remote access to private networks.
- Can help organizations connect multiple office locations.

### Limitations

- VPN does not make someone completely anonymous.
- The VPN provider may be able to observe some connection information.
- It cannot protect against every type of malware or phishing attack.
- Connection speed may decrease depending on the service and network.

---

# 6. Firewall vs Proxy vs VPN

These three technologies are often confused, but they perform different jobs.

| Feature | Firewall | Proxy | VPN |
|---|---|---|---|
| Main Purpose | Controls network traffic | Acts as an intermediary | Creates an encrypted tunnel |
| Main Function | Allows or blocks traffic | Forwards requests | Protects supported traffic in transit |
| Encryption | Not necessarily | Not necessarily | Commonly provides encryption |
| Common Use | Network protection | Filtering and request handling | Secure remote access |
| Example | Blocking unauthorized connections | Forward proxy | Connecting to office network remotely |

### Easy Way to Remember

- Firewall = Security Guard
- Proxy = Middleman
- VPN = Encrypted Tunnel

---

# 7. Common Network Security Threats

A network can face different types of threats.

Let's understand the important ones.

## 7.1 Malware

Malware means malicious software designed to harm systems, steal information or perform unauthorized activities.

Examples:

- Virus
- Worm
- Trojan Horse
- Ransomware
- Spyware

**Protection:** Use trusted software, security tools and regular updates.

## 7.2 Phishing

Phishing is a type of social engineering attack in which an attacker tries to trick users into revealing sensitive information.

For example, a fake banking email may ask a user to enter their password on a fraudulent website.

**Protection:** Verify links and senders before sharing sensitive information.

## 7.3 DoS and DDoS Attacks

**DoS (Denial of Service):**

An attack that attempts to make a service unavailable by overwhelming or exhausting its resources.

**DDoS (Distributed Denial of Service):**

A similar attack that comes from multiple systems or sources.

### Difference

| DoS | DDoS |
|---|---|
| Usually comes from a single source | Comes from multiple sources |
| Comparatively easier to identify by source | More difficult to distinguish from legitimate distributed traffic |
| Attempts to disrupt availability | Also attempts to disrupt availability |

**Protection:** Traffic filtering, rate limiting, monitoring and specialized DDoS protection services.

## 7.4 Man-in-the-Middle (MITM) Attack

A Man-in-the-Middle attack occurs when an attacker secretly intercepts or potentially alters communication between two parties.

**Example:** Communication over an improperly secured network may be exposed to interception.

**Protection:** Use HTTPS, trusted networks and properly configured encryption.

## 7.5 Spoofing

Spoofing means pretending to be another device, user or trusted source by falsifying identifying information.

Examples include:

- IP spoofing
- MAC spoofing
- DNS spoofing
- Email spoofing

**Protection:** Authentication, network filtering, secure DNS practices and monitoring.

## 7.6 Password Attacks

Attackers may attempt to obtain or guess passwords to gain unauthorized access.

**Protection:**

- Use strong, unique passwords.
- Enable multi-factor authentication.
- Avoid sharing login credentials.
- Use password managers.

---

# 8. Network Security Best Practices

Some important practices for keeping a network secure:

1. Use strong passwords.
2. Enable multi-factor authentication.
3. Keep operating systems and software updated.
4. Use firewalls.
5. Avoid suspicious links and attachments.
6. Use HTTPS websites.
7. Secure Wi-Fi networks with modern encryption.
8. Back up important data.
9. Give users only the permissions they need.
10. Monitor unusual network activity.

---

# 9. Network Troubleshooting

## 🧠 What is Network Troubleshooting?

Network Troubleshooting is the process of identifying, diagnosing and resolving problems in a computer network.

Imagine your laptop is connected to Wi-Fi, but websites are not opening.

Instead of randomly changing settings, you can use networking commands to identify the problem.

These commands help check:

- Network connectivity.
- IP configuration.
- Communication paths.
- DNS resolution.
- Active network connections.

---

# 10. Important Networking Commands

Most of these commands can be executed using Windows Command Prompt (CMD) or PowerShell.

Some commands have different names or options on Linux and macOS.

## 10.1 ping

### 🧠 What is ping?

`ping` is used to test whether a destination can be reached over an IP network.

It sends ICMP Echo Request messages and checks for Echo Reply messages.

### Syntax

```bash
ping destination
```

### Example

```bash
ping google.com
```

### What Happens?

1. Your computer resolves the destination name if necessary.
2. It sends ICMP Echo Request messages.
3. The destination may send ICMP Echo Replies.
4. Your computer displays response times and packet statistics.

### Sample Output

```text
Pinging example.com:

Reply from 93.184.216.34:
bytes=32 time=25ms TTL=56

Reply from 93.184.216.34:
bytes=32 time=24ms TTL=56
```

### Important Information

| Term | Meaning |
|---|---|
| Reply | A response was received |
| Time | Round-trip time |
| TTL | Time To Live |
| Request Timed Out | No reply was received within the timeout |

**Use:** Checking basic network connectivity.

**Important:** A failed ping does not always mean a device is offline. Firewalls may block ICMP traffic.

---

## 10.2 ipconfig

### 🧠 What is ipconfig?

`ipconfig` is a Windows command used to view and manage IP configuration information.

### Syntax

```bash
ipconfig
```

### Useful Commands

**1. Display basic IP information**

```bash
ipconfig
```

**2. Display detailed configuration**

```bash
ipconfig /all
```

**3. Release a DHCP-assigned IPv4 address**

```bash
ipconfig /release
```

**4. Request a new DHCP IPv4 address**

```bash
ipconfig /renew
```

**5. Clear the DNS resolver cache**

```bash
ipconfig /flushdns
```

### Example Output

```text
Wireless LAN adapter Wi-Fi:

IPv4 Address . . . . . : 192.168.1.10
Subnet Mask . . . . . : 255.255.255.0
Default Gateway . . . : 192.168.1.1
```

### Important Terms

| Term | Meaning |
|---|---|
| IPv4 Address | Address assigned to your device |
| Subnet Mask | Identifies network and host portions |
| Default Gateway | Router used to reach other networks |
| DNS Server | Server that resolves domain names |

**Use:** Checking whether your computer has received correct network settings.

---

## 10.3 tracert

### 🧠 What is tracert?

`tracert` stands for **Trace Route**.

It is a Windows command used to identify the network hops taken by packets toward a destination.

It helps understand the route between your computer and another destination.

### Syntax

```bash
tracert destination
```

### Example

```bash
tracert google.com
```

### How It Works

1. It sends packets with gradually increasing TTL values.
2. Each router decreases the TTL value.
3. When TTL reaches zero, a router may return an ICMP Time Exceeded message.
4. The command displays the responding hops.
5. The process continues until the destination is reached or the trace stops.

### Diagram

```mermaid
flowchart LR
    A["💻 Your PC"] --> B["Router 1"]
    B --> C["Router 2"]
    C --> D["Router 3"]
    D --> E["🌐 Destination"]

    classDef device fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef destination fill:#dcfce7,stroke:#16a34a,color:#111827

    class A,B,C,D device
    class E destination
```

**Use:** Finding the route taken by packets and identifying where delays or failures may occur.

**Remember:** Some routers do not respond to traceroute probes, so a missing hop does not necessarily mean the route is broken.

---

## 10.4 nslookup

### 🧠 What is nslookup?

`nslookup` is a command used to query DNS servers and retrieve DNS information.

It helps check whether a domain name can be resolved into an IP address.

### Syntax

```bash
nslookup domain
```

### Example

```bash
nslookup google.com
```

### Sample Output

```text
Server:  192.168.1.1
Address: 192.168.1.1

Non-authoritative answer:
Name:    google.com
Address: 142.250.x.x
```

### Useful Commands

**Find an IPv4 address:**

```bash
nslookup -type=A example.com
```

**Find an IPv6 address:**

```bash
nslookup -type=AAAA example.com
```

**Find mail server records:**

```bash
nslookup -type=MX example.com
```

**Use:** Troubleshooting DNS problems.

---

## 10.5 netstat

### 🧠 What is netstat?

`netstat` stands for **Network Statistics**.

It displays information about network connections, listening ports and network statistics.

### Syntax

```bash
netstat
```

### Useful Commands

**1. Display active connections**

```bash
netstat
```

**2. Display listening ports and connections**

```bash
netstat -a
```

**3. Display numerical addresses and ports**

```bash
netstat -n
```

**4. Display process IDs associated with connections**

```bash
netstat -o
```

**5. Display detailed connection and listening information**

```bash
netstat -ano
```

### Important Terms

| Term | Meaning |
|---|---|
| Local Address | Your device's IP and port |
| Foreign Address | Remote device's IP and port |
| LISTENING | Waiting for incoming connections |
| ESTABLISHED | Connection is active |
| TIME_WAIT | TCP connection is waiting before final cleanup |

**Use:** Checking active connections and identifying which ports are in use.

---

# 11. More Useful Network Commands

| Command | Purpose |
|---|---|
| `hostname` | Displays the computer's host name |
| `getmac` | Displays MAC addresses |
| `arp -a` | Displays the ARP cache |
| `pathping` | Combines route tracing with packet-loss statistics |
| `route print` | Displays the IP routing table |
| `ipconfig /displaydns` | Displays cached DNS records |
| `whoami` | Displays the current logged-in user |

---

# 12. Practical Troubleshooting Example

## Situation: Wi-Fi is connected, but websites are not opening.

Instead of randomly changing settings, follow a logical troubleshooting process.

### Step 1 – Check IP Configuration

```bash
ipconfig
```

Check whether your device has a valid IP address, subnet mask and default gateway.

### Step 2 – Test Local Network Connectivity

```bash
ping 127.0.0.1
```

This tests the local TCP/IP stack using the loopback address.

### Step 3 – Test the Default Gateway

```bash
ping 192.168.1.1
```

Replace this address with the actual default gateway shown by `ipconfig`.

### Step 4 – Test External IP Connectivity

```bash
ping 8.8.8.8
```

If this works, your device may have external IP connectivity, although ping alone does not prove that every internet service is working.

### Step 5 – Check DNS Resolution

```bash
nslookup google.com
```

If external IP connectivity works but DNS resolution fails, there may be a DNS configuration or resolver problem.

### Step 6 – Check the Network Route

```bash
tracert google.com
```

This helps inspect the path toward the destination.

### Troubleshooting Flowchart

```mermaid
flowchart TD
    A["🌐 Website Not Opening"] --> B["Check IP Configuration"]
    B --> C["Test Local TCP/IP Stack"]
    C --> D["Test Default Gateway"]
    D --> E["Test External IP"]
    E --> F["Check DNS Resolution"]
    F --> G["Inspect Network Route"]
    G --> H["Identify and Fix the Problem"]

    classDef start fill:#fee2e2,stroke:#dc2626,color:#111827
    classDef check fill:#dbeafe,stroke:#2563eb,color:#111827
    classDef end fill:#dcfce7,stroke:#16a34a,color:#111827

    class A start
    class B,C,D,E,F,G check
    class H end
```

*Note: This is a basic troubleshooting sequence, not a guarantee that every network issue follows the same path.*

---

# 13. Important Command Comparison

| Command | Main Purpose |
|---|---|
| `ping` | Tests connectivity |
| `ipconfig` | Displays IP configuration |
| `tracert` | Displays the route to a destination |
| `nslookup` | Queries DNS |
| `netstat` | Displays network connections and ports |
| `getmac` | Displays MAC addresses |
| `arp -a` | Displays ARP cache |
| `hostname` | Displays computer name |
| `route print` | Displays routing table |

---

# 14. Final Quick Revision

## Network Security

- Network Security → Protects network resources and information.
- CIA Triad → Confidentiality, Integrity, Availability.
- Firewall → Allows or blocks network traffic using rules.
- Proxy → Acts as an intermediary.
- VPN → Creates an encrypted network tunnel.
- Malware → Malicious software.
- Phishing → Tricks users into revealing sensitive information.
- DoS/DDoS → Attempts to make services unavailable.
- MITM → Intercepts communication between parties.
- Spoofing → Pretends to be another identity or source.

## Network Commands

- `ping` → Check connectivity.
- `ipconfig` → Check IP configuration.
- `tracert` → Trace network route.
- `nslookup` → Check DNS.
- `netstat` → Check connections and ports.
- `getmac` → Find MAC address.
- `arp -a` → View ARP cache.
- `route print` → View routing table.

---

# 🎯 Final Concept

Computer Networks is not only about connecting computers.

It also involves:

1. Designing networks.
2. Connecting devices.
3. Managing communication.
4. Protecting information.
5. Troubleshooting network problems.

Understanding these concepts helps us move from simply knowing networking definitions to understanding how real-world networks are built, secured and maintained.


# 🌐 IP Addressing and Subnetting

## 1. 🏠 What is an IP Address?

An **IP Address (Internet Protocol Address)** is a logical address assigned to a device or network interface so that it can communicate over an IP network.

Think of it like your home address.

- Home Address → Helps identify your house.
- IP Address → Helps identify a device's network interface.

Example:

```text
IP Address: 192.168.1.10
```

When you visit a website, your device uses IP addressing to communicate with the destination server.

### Why Do We Need IP Addresses?

Imagine sending a message to millions of devices without knowing their addresses.

How would the network know where to deliver it?

IP addresses help with:

1. Identifying network interfaces.
2. Identifying the source of a packet.
3. Identifying the destination of a packet.
4. Supporting communication between different networks.

---

# 2. 🔢 Types of IP Addresses

There are two major versions of Internet Protocol:

1. IPv4
2. IPv6

## A. IPv4 (Internet Protocol Version 4)

IPv4 uses a **32-bit address**.

It is divided into four groups called octets. Each octet contains 8 bits.

Example:

```text
192.168.1.10
```

Binary representation:

```text
192       168       1         10
  |         |       |          |
11000000.10101000.00000001.00001010
```

### IPv4 Address Structure

```text
32 Bits
┌──────────┬──────────┬──────────┬──────────┐
│ 8 Bits   │ 8 Bits   │ 8 Bits   │ 8 Bits   │
├──────────┼──────────┼──────────┼──────────┤
│ Octet 1  │ Octet 2  │ Octet 3  │ Octet 4  │
└──────────┴──────────┴──────────┴──────────┘
```

Each octet can have a decimal value from 0 to 255.

Therefore, IPv4 addresses range from:

```text
0.0.0.0 to 255.255.255.255
```

IPv4 provides approximately **4.3 billion possible addresses**.

### Why Are We Moving Towards IPv6?

The Internet has billions of connected devices.

IPv4 has a limited address space, and many addresses are already allocated.

To support a much larger address space, IPv6 was introduced.

---

## B. IPv6 (Internet Protocol Version 6)

IPv6 uses a **128-bit address**.

It is written in hexadecimal and divided into eight groups separated by colons.

Example:

```text
2001:0db8:0000:0000:0000:ff00:0042:8329
```

### IPv6 Structure

```text
128 Bits
┌────────┬────────┬────────┬────────┐
│ 16 bit │ 16 bit │ 16 bit │ 16 bit │
├────────┼────────┼────────┼────────┤
│ Group1 │ Group2 │ Group3 │ Group4 │
└────────┴────────┴────────┴────────┘

       + 4 more groups
```

Each group contains 16 bits.

### IPv6 Shortening Rules

IPv6 addresses can be shortened to make them easier to write.

**Rule 1: Remove leading zeros in a group.**

```text
Original:
2001:0db8:0000:0000:0000:ff00:0042:8329

After removing leading zeros:
2001:db8:0:0:0:ff00:42:8329
```

**Rule 2: Replace one continuous sequence of zero groups with `::`.**

```text
2001:db8:0:0:0:ff00:42:8329

Shortened:
2001:db8::ff00:42:8329
```

The `::` notation can be used only once in an IPv6 address because using it more than once would make expansion ambiguous.

### IPv4 vs IPv6

| Feature | IPv4 | IPv6 |
|---|---|---|
| Address Size | 32 bits | 128 bits |
| Format | Decimal | Hexadecimal |
| Separator | Dot (.) | Colon (:) |
| Example | 192.168.1.10 | 2001:db8::1 |
| Address Space | About 4.3 billion | Extremely large |
| Header | Variable, 20–60 bytes | Fixed, 40 bytes |
| Broadcast | Supported | No broadcast |

---

# 3. 🌍 Public IP vs Private IP

IP addresses can also be classified by how they are used.

## A. Public IP Address

A public IP address is globally routable on the Internet.

It is generally assigned to your Internet connection by your Internet Service Provider (ISP).

Example:

```text
Your Home Network
       |
       v
  Wi-Fi Router
       |
       v
   Public IP
       |
       v
    Internet
```

## B. Private IP Address

A private IP address is used inside a private network, such as:

- Home Wi-Fi
- College Wi-Fi
- Office LAN

Example:

```text
          Wi-Fi Router
                |
       +--------+--------+
       |        |        |
       v        v        v
     Phone    Laptop   Desktop
    .1.10      .1.11    .1.12
```

These addresses are not directly routable across the public Internet.

### IPv4 Private Address Ranges

| Private Range | CIDR Notation |
|---|---|
| 10.0.0.0 – 10.255.255.255 | 10.0.0.0/8 |
| 172.16.0.0 – 172.31.255.255 | 172.16.0.0/12 |
| 192.168.0.0 – 192.168.255.255 | 192.168.0.0/16 |

**Important:** Your router commonly uses NAT (Network Address Translation) to allow multiple private-address devices to share a public IPv4 address.

---

# 4. 🧩 IP Address Classes (Classful Addressing)

Historically, IPv4 addresses were divided into five classes.

This system is called **Classful Addressing**.

| Class | First Octet Range | Default Mask | Purpose |
|---|---|---|---|
| A | 1–126 | 255.0.0.0 | Large networks |
| B | 128–191 | 255.255.0.0 | Medium networks |
| C | 192–223 | 255.255.255.0 | Smaller networks |
| D | 224–239 | Not applicable | Multicast |
| E | 240–255 | Not applicable | Reserved / experimental |

Note:
- 127.x.x.x is reserved for loopback.
- 0.x.x.x has special-purpose uses.
- Class D and E do not follow the normal unicast network/host division.

### Visual Understanding

```text
IPv4 Classes

A  | 1   - 126   | Large Networks
B  | 128 - 191   | Medium Networks
C  | 192 - 223   | Small Networks
D  | 224 - 239   | Multicast
E  | 240 - 255   | Experimental
```

**Modern Networking:** Classful addressing has largely been replaced by CIDR (Classless Inter-Domain Routing), which allows flexible network sizes.

---

# 5. 🎯 Network ID and Host ID

An IP address has two logical parts:

1. Network ID – Identifies the network.
2. Host ID – Identifies an interface within that network.

Example:

```text
IP Address: 192.168.1.10
Subnet Mask: 255.255.255.0

Network Part: 192.168.1
Host Part:                 10
```

```text
192.168.1.10
┌───────────┬──────┐
│ Network   │ Host │
└───────────┴──────┘
```

The subnet mask tells us which bits belong to the network prefix and which belong to the host portion.

---

# 6. 🎭 What is a Subnet Mask?

A **Subnet Mask** is a 32-bit value used with IPv4 to identify the network portion of an IP address.

Example:

```text
IP Address:
192.168.1.10

Subnet Mask:
255.255.255.0
```

Binary representation:

```text
IP:
11000000.10101000.00000001.00001010

Mask:
11111111.11111111.11111111.00000000
```

- Binary 1s → Network portion.
- Binary 0s → Host portion.

Therefore:

```text
Network ID: 192.168.1.0
Host ID:    10
```

### Common Subnet Masks

| CIDR | Subnet Mask |
|---|---|
| /8 | 255.0.0.0 |
| /16 | 255.255.0.0 |
| /24 | 255.255.255.0 |
| /25 | 255.255.255.128 |
| /26 | 255.255.255.192 |
| /27 | 255.255.255.224 |
| /28 | 255.255.255.240 |
| /30 | 255.255.255.252 |

---

# 7. 🔍 What is CIDR?

CIDR stands for **Classless Inter-Domain Routing**.

It is a method of representing IP network prefixes without depending on the old address classes.

Example:

```text
192.168.1.0/24
```

Here:

- `192.168.1.0` = Network address.
- `/24` = First 24 bits represent the network prefix.
- Remaining 8 bits = Host portion.

```text
32 Total Bits

11111111.11111111.11111111.00000000
<--------- 24 Bits --------><--8-->
         Network              Host
```

CIDR allows networks to be divided into flexible sizes.

---

# 8. ✂️ What is Subnetting?

Subnetting means dividing one larger IP network into smaller logical networks called **Subnets**.

Imagine a college with different departments:

- Computer Science
- Electrical
- Mechanical
- Civil

Instead of placing every computer in one large network, the college can create separate subnets for each department.

### Without Subnetting

```mermaid
flowchart TD
    A["College Network"] --> B["All Computers"]
    B --> C["CSE"]
    B --> D["Electrical"]
    B --> E["Mechanical"]
    B --> F["Civil"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef users fill:#854d0e,color:#fff,stroke:#facc15
    class A main
    class B,C,D,E,F users
```

### With Subnetting

```mermaid
flowchart TD
    A["College Main Network"] --> B["CSE Subnet"]
    A --> C["Electrical Subnet"]
    A --> D["Mechanical Subnet"]
    A --> E["Civil Subnet"]

    B --> F["CSE Computers"]
    C --> G["Electrical Computers"]
    D --> H["Mechanical Computers"]
    E --> I["Civil Computers"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef sub fill:#14532d,color:#fff,stroke:#4ade80
    classDef pc fill:#854d0e,color:#fff,stroke:#facc15

    class A main
    class B,C,D,E sub
    class F,G,H,I pc
```

### Why Do We Use Subnetting?

1. **Better Management:** Divide a large network into smaller sections.
2. **Reduced Broadcast Traffic:** Routers separate broadcast domains.
3. **Improved Organization:** Different departments can have separate networks.
4. **Efficient Address Allocation:** Allocate address ranges according to requirements.
5. **Network Isolation:** Apply different access and security policies.

---

# 9. 🧮 Basic Subnetting Calculation

Let's understand subnetting through an example.

### Question:

Divide the network `192.168.1.0/24` into 4 equal-sized subnets.

### Step 1: Understand the Original Network

```text
Network: 192.168.1.0/24

Total Bits = 32
Network Bits = 24
Host Bits = 8
```

### Step 2: Find Borrowed Bits

We need 4 subnets.

Formula:

```text
Number of Subnets = 2^n

Where n = Borrowed Bits

2^2 = 4
```

So, borrow 2 bits from the host portion.

New prefix:

```text
/24 + 2 = /26
```

### Step 3: Find Hosts Per Subnet

Remaining host bits:

```text
32 - 26 = 6
```

Total addresses:

```text
2^6 = 64
```

Usable host addresses in a normal IPv4 subnet:

```text
64 - 2 = 62
```

Two addresses are reserved:
- Network Address
- Broadcast Address

### Step 4: Find the Subnets

Each subnet contains 64 addresses.

| Subnet | Network Address | Usable Host Range | Broadcast Address |
|---|---|---|---|
| 1 | 192.168.1.0/26 | .1 – .62 | .63 |
| 2 | 192.168.1.64/26 | .65 – .126 | .127 |
| 3 | 192.168.1.128/26 | .129 – .190 | .191 |
| 4 | 192.168.1.192/26 | .193 – .254 | .255 |

### Final Result

```text
Original Network:
192.168.1.0/24

After Subnetting:

192.168.1.0/26
192.168.1.64/26
192.168.1.128/26
192.168.1.192/26
```

We successfully divided one network into four smaller networks.

---

# 10. 📌 Important Formulas

| Calculation | Formula |
|---|---|
| Total IPv4 Bits | 32 |
| Total IPv6 Bits | 128 |
| Number of Subnets | 2^n |
| Addresses per Subnet | 2^h |
| Usable Hosts (typical IPv4 subnet) | 2^h - 2 |
| New Prefix | Old Prefix + Borrowed Bits |

Where:

- `n` = Number of borrowed bits.
- `h` = Remaining host bits.

Note: The usual subtraction of 2 applies to ordinary IPv4 subnets, not every special-purpose prefix such as /31 or /32.

---

# 🎯 Final Understanding

```mermaid
flowchart TD
    A["IP Addressing"] --> B["IPv4"]
    A --> C["IPv6"]

    B --> D["Public / Private"]
    B --> E["Subnet Mask"]
    B --> F["CIDR"]

    E --> G["Network ID + Host ID"]
    F --> H["Subnetting"]
    H --> I["Smaller Networks"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef types fill:#854d0e,color:#fff,stroke:#facc15
    classDef result fill:#14532d,color:#fff,stroke:#4ade80

    class A main
    class B,C,D,E,F,G types
    class H,I result
```

**Remember:**

- IPv4 = 32-bit addressing.
- IPv6 = 128-bit addressing.
- Public IP = Globally routable address.
- Private IP = Used inside private networks.
- Subnet Mask = Separates network and host portions.
- CIDR = Flexible network prefix notation.
- Subnetting = Dividing a large network into smaller networks.

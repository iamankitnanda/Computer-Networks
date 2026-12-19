
# 🔄 Error Control and Flow Control

Imagine sending a parcel to a friend.

- What if the parcel gets damaged?
- What if the parcel never arrives?
- What if your friend receives parcels faster than they can process them?

Computer networks face exactly these problems while transmitting data.

Two important mechanisms solve them:

1. **Error Control** – Handles damaged or lost data.
2. **Flow Control** – Prevents a fast sender from overwhelming a slow receiver.

---

# 1. ⚠️ Understanding Transmission Errors

During transmission, bits may change because of electrical interference, noise, or other signal problems.

For example:

```text
Original Data:  10110010
Received Data:  10100010
                       ↑
                 One bit changed!
```

This is called a **transmission error**.

## Types of Errors

### A. Single-Bit Error

Only one bit changes from 0 to 1 or 1 to 0.

```text
Sent:      10110010
Received:  10100010
                 ↑
```

### B. Burst Error

Two or more bits within a sequence are affected. The affected bits do not necessarily all have to be incorrect.

```text
Sent:      101100101101
Received:  101011001101
                └───┘
             Affected region
```

Burst errors are common in real communication systems.

---

# 2. 🔍 Error Detection

Error detection means checking whether the received data has been corrupted.

The sender adds extra information to the original data. The receiver uses this information to check for errors.

Think of it like adding a security seal to a parcel.

## A. Parity Check

Parity is a simple error-detection technique.

An extra bit, called the **parity bit**, is added to the data.

There are two types:

### Even Parity

The total number of 1s, including the parity bit, must be even.

Example:

```text
Original Data:  1011001
Number of 1s:   4 (Even)

Parity Bit:     0

Transmitted:    10110010
```

### Odd Parity

The total number of 1s, including the parity bit, must be odd.

```text
Original Data:  1011001
Number of 1s:   4 (Even)

Parity Bit:     1

Transmitted:    10110011
```

**Limitation:** Parity can detect any odd number of bit changes, but it may fail to detect an even number of bit changes.

## B. Checksum

A checksum is a value calculated from the data before transmission.

The receiver calculates the checksum again and compares the result.

```text
       SENDER
          |
          v
   Original Data
          |
          v
   Calculate Checksum
          |
          v
   Send Data + Checksum
          |
          v
       RECEIVER
          |
          v
   Calculate Again
          |
          v
    Compare Results
          |
      +---+---+
      |       |
    Match   Mismatch
      |       |
   Likely   Error
    OK      Detected
```

Checksums are used in several networking protocols, including IP, TCP and UDP.

## C. CRC (Cyclic Redundancy Check)

CRC is a powerful error-detection technique widely used in Data Link Layer protocols.

For example, Ethernet uses CRC in its Frame Check Sequence (FCS).

### How CRC Works

1. Sender takes the original binary data.
2. It performs binary division using an agreed generator polynomial.
3. The remainder is calculated.
4. The remainder is attached to the original data.
5. Receiver performs the same checking operation.
6. A non-zero remainder indicates an error under the CRC checking process.

```text
             SENDER
                |
                v
          Original Data
                |
                v
        Binary Division (CRC)
                |
                v
          Calculate Remainder
                |
                v
        Data + CRC Remainder
                |
                v
          Transmit Frame
                |
                v
             RECEIVER
                |
                v
          Perform CRC Check
                |
          +-----+-----+
          |           |
       Valid       Invalid
       Check       Check
          |           |
       Accept      Reject
```

**Why CRC is important:** It is especially effective at detecting burst errors and is widely used in practical networks.

---

# 3. 🛠️ Error Correction

Error correction means not only detecting an error but also recovering the correct data.

There are two major approaches:

### A. Forward Error Correction (FEC)

The sender adds enough redundant information so that the receiver can detect and correct certain errors without asking the sender to transmit again.

Example: Hamming Code.

```text
Sender
   |
   v
Data + Redundant Bits
   |
   v
Transmission
   |
   v
Receiver
   |
   v
Detect and Correct
Certain Errors
   |
   v
Recovered Data
```

### B. Retransmission (ARQ)

If the receiver detects an error, it asks the sender to send the data again.

ARQ stands for **Automatic Repeat reQuest**.

```text
Sender                Receiver
   |                     |
   |------ Frame ------->|
   |                     |
   |                Error detected
   |                     |
   |<------ NAK ---------|
   |                     |
   |------ Again ------->|
   |                     |
   |                Frame accepted
```

ARQ uses acknowledgements, timers and retransmissions.

---

# 4. 📩 ARQ Protocols

There are three important ARQ techniques.

## A. Stop-and-Wait ARQ

The sender sends one frame and waits for an acknowledgement (ACK) before sending the next frame.

If ACK does not arrive before timeout, the sender retransmits the frame.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Frame 1
    R-->>S: ACK 1
    S->>R: Frame 2
    R-->>S: ACK 2
    S->>R: Frame 3
    R-->>S: ACK 3
```

**Advantages:**
- Simple to understand and implement.
- Only one unacknowledged frame at a time.

**Disadvantage:**
- Wastes time when the network has a long delay because the sender must wait after every frame.

## B. Go-Back-N ARQ

The sender can send multiple frames without waiting for individual acknowledgements.

If a frame is lost or damaged, the sender retransmits that frame and all subsequent frames in the current window.

Example: Frame 3 is lost.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Frame 1
    S->>R: Frame 2
    S-xR: Frame 3 (Lost)
    S->>R: Frame 4
    S->>R: Frame 5
    R-->>S: ACK 3 (Expected frame 3)
    Note over S,R: Sender goes back to frame 3
    S->>R: Retransmit Frame 3
    S->>R: Retransmit Frame 4
    S->>R: Retransmit Frame 5
```

**Key point:** One error can cause multiple frames to be retransmitted.

## C. Selective Repeat ARQ

The sender can send multiple frames. If one frame is lost or damaged, only that particular frame is retransmitted.

Example: Frame 3 is lost.

```mermaid
sequenceDiagram
    participant S as Sender
    participant R as Receiver

    S->>R: Frame 1
    S->>R: Frame 2
    S-xR: Frame 3 (Lost)
    S->>R: Frame 4
    S->>R: Frame 5
    Note over R: Frames 4 and 5 can be buffered
    R-->>S: Request / NAK for Frame 3
    S->>R: Retransmit Frame 3
    Note over R: Frames are arranged in order
```

**Key point:** Only the missing or damaged frame needs retransmission.

### Comparison of ARQ Protocols

| Feature | Stop-and-Wait | Go-Back-N | Selective Repeat |
|---|---|---|---|
| Frames sent at once | One | Multiple | Multiple |
| Retransmission | Failed frame | Failed + subsequent frames | Only failed frame |
| Efficiency | Lower | Better | Higher |
| Complexity | Simple | Medium | Higher |

---

# 5. 🚦 Flow Control

Imagine a sender that can transmit 100 frames per second, but the receiver can process only 20 frames per second.

The receiver's buffer may become full, causing frames to be lost.

**Flow Control** manages the speed of transmission so that the sender does not overwhelm the receiver.

## A. Stop-and-Wait Flow Control

The sender sends one frame and waits for the receiver's permission (ACK) before sending another.

```mermaid
sequenceDiagram
    participant S as Fast Sender
    participant R as Slow Receiver

    S->>R: Frame 1
    Note over R: Process Frame 1
    R-->>S: ACK
    S->>R: Frame 2
    Note over R: Process Frame 2
    R-->>S: ACK
    S->>R: Frame 3
    R-->>S: ACK
```

**Advantage:** Simple and prevents the receiver from being overwhelmed.

**Disadvantage:** The sender remains idle while waiting for acknowledgements.

## B. Sliding Window Flow Control

Sliding Window allows the sender to transmit multiple frames before receiving acknowledgements.

The sender and receiver maintain a window that controls how many frames can be sent or accepted.

Example: Window size = 3.

```text
Frames:  [1] [2] [3] [4] [5] [6] [7]

Initial Window:
         [1] [2] [3]  4   5   6   7
          └── Window ──┘

After ACK for Frame 1:
          1  [2] [3] [4]  5   6   7
              └── Window ──┘

After ACK for Frame 2:
          1   2  [3] [4] [5]  6   7
                  └── Window ──┘
```

As acknowledgements arrive, the window moves forward. This allows continuous transmission while respecting the receiver's capacity.

**Advantages:**
- Better use of network bandwidth.
- Multiple frames can be transmitted without waiting after each one.
- Supports efficient communication.

---

# 6. ⚖️ Flow Control vs Error Control vs Congestion Control

These three concepts are related but solve different problems.

| Mechanism | Main Problem | Purpose |
|---|---|---|
| Flow Control | Receiver is too slow | Protect the receiver |
| Error Control | Data is lost or corrupted | Detect and recover from errors |
| Congestion Control | Network is overloaded | Reduce pressure on the network |

### Real-Life Example

Imagine a road:

- **Flow Control:** A traffic signal controls how many vehicles enter a narrow road.
- **Error Control:** A damaged delivery package is identified and replaced.
- **Congestion Control:** Traffic is reduced when the entire road network becomes overloaded.

---

# 7. 🌐 Real-World Example: Ethernet

Ethernet uses CRC to detect corrupted frames.

The sender calculates a CRC value and places it in the Frame Check Sequence (FCS) field.

The receiver checks the FCS.

```text
        Ethernet Frame
   ┌───────────────────────┐
   │ Header                │
   ├───────────────────────┤
   │ Data                  │
   ├───────────────────────┤
   │ FCS (CRC)             │
   └───────────────────────┘
              |
              v
        Receiver checks FCS
              |
        +-----+-----+
        |           |
      Valid       Invalid
        |           |
      Accept      Discard
```

**Important:** Standard Ethernet detects corrupted frames but does not itself guarantee retransmission. Recovery may be handled by higher-layer protocols or other mechanisms.

Also, not every Data Link Layer protocol provides the same flow-control or error-recovery features.

---

# 🎯 Final Understanding

```mermaid
flowchart TD
    A["Data Transmission"] --> B["Problems During Transmission"]

    B --> C["Errors"]
    B --> D["Receiver Overload"]

    C --> E["Error Control"]
    E --> F["Error Detection"]
    E --> G["Error Correction"]
    E --> H["ARQ / Retransmission"]

    D --> I["Flow Control"]
    I --> J["Stop-and-Wait"]
    I --> K["Sliding Window"]

    classDef main fill:#1e3a8a,color:#fff,stroke:#60a5fa
    classDef error fill:#7f1d1d,color:#fff,stroke:#f87171
    classDef flow fill:#14532d,color:#fff,stroke:#4ade80
    class A,B main
    class C,E,F,G,H error
    class D,I,J,K flow
```

**Remember:**

- Error Detection → Finds errors.
- Error Correction → Fixes certain errors.
- ARQ → Requests retransmission.
- Flow Control → Prevents receiver overload.
- Stop-and-Wait → Send one, then wait.
- Sliding Window → Send multiple frames within a permitted window.
- CRC → Powerful error-detection technique used by Ethernet.

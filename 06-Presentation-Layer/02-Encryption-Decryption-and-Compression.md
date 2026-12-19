
# 🔐 Encryption, Decryption and Compression

## 1. Introduction

The Presentation Layer performs three important operations:

1. **Encryption** – Protects data by converting it into an unreadable form.
2. **Decryption** – Converts encrypted data back into readable form.
3. **Compression** – Reduces the size of data to make storage and transmission more efficient.

Let's understand each one.

---

## 2. 🔐 Encryption

### What is Encryption?

Encryption is the process of converting readable information (Plaintext) into an unreadable format (Ciphertext) using an encryption algorithm and a key.

Its main purpose is to protect data from unauthorized access.

### 🌍 Real-Life Example

Imagine sending a private message to your friend.

You don't want an unauthorized person to understand that message if they get access to it.

Encryption converts the original message into protected data.

```mermaid
flowchart LR
    A["📝 Plaintext<br/>HELLO"] --> B["🔐 Encryption<br/>Algorithm + Key"]
    B --> C["🔒 Ciphertext<br/>X7#P9@"]

    style A fill:#2A9D8F,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#E76F51,color:#fff
```

**Important Terms:**

| Term | Meaning |
|---|---|
| Plaintext | Original readable data |
| Ciphertext | Encrypted unreadable data |
| Encryption Algorithm | Method used to encrypt data |
| Key | Value used by the algorithm to encrypt or decrypt data |

---

## 3. 🔓 Decryption

### What is Decryption?

Decryption is the reverse process of encryption.

It converts ciphertext back into the original readable information using the appropriate key and algorithm.

```mermaid
flowchart LR
    A["🔒 Ciphertext"] --> B["🔓 Decryption<br/>Algorithm + Key"]
    B --> C["📝 Original Plaintext"]

    style A fill:#E76F51,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#2A9D8F,color:#fff
```

### Complete Encryption and Decryption Process

Suppose Ankit sends a private message to Rahul.

```mermaid
flowchart LR
    A["👤 Ankit<br/>Plaintext"] --> B["🔐 Encryption"]
    B --> C["📦 Ciphertext"]
    C --> D["🌐 Network"]
    D --> E["🔓 Decryption"]
    E --> F["👤 Rahul<br/>Plaintext"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#E76F51,color:#fff
    style D fill:#F4A261,color:#000
    style E fill:#7B2CBF,color:#fff
    style F fill:#2A9D8F,color:#fff
```

The receiver uses the appropriate key to recover the original message.

---

## 4. Types of Encryption

There are two major types of encryption:

### 🟢 A. Symmetric Key Encryption

In symmetric encryption, the **same secret key** is used for both encryption and decryption.

The sender and receiver must both have access to that secret key.

**Example:**

Ankit and Rahul share a secret key.

- Ankit uses the key to encrypt the message.
- Rahul uses the same key to decrypt it.

```mermaid
flowchart LR
    A["📝 Plaintext"] --> B["🔐 Encryption<br/>Secret Key"]
    B --> C["📦 Ciphertext"]
    C --> D["🔓 Decryption<br/>Same Secret Key"]
    D --> E["📝 Plaintext"]

    style B fill:#7B2CBF,color:#fff
    style D fill:#7B2CBF,color:#fff
    style C fill:#E76F51,color:#fff
```

**Examples:**
- AES (Advanced Encryption Standard)
- DES (Data Encryption Standard – older and insecure for modern protection)

**Advantages:**
- Fast encryption and decryption.
- Suitable for large amounts of data.

**Disadvantage:**
- The secret key must be shared securely.

### 🔵 B. Asymmetric Key Encryption

In asymmetric encryption, two different but mathematically related keys are used:

1. **Public Key** – Can be shared with others.
2. **Private Key** – Must be kept secret by its owner.

For a simple confidentiality example:

- Ankit obtains Rahul's public key.
- Ankit encrypts a message using Rahul's public key.
- Rahul decrypts it using his private key.

```mermaid
flowchart LR
    A["👤 Ankit<br/>Plaintext"] --> B["🔐 Encrypt<br/>Rahul's Public Key"]
    B --> C["📦 Ciphertext"]
    C --> D["🔓 Decrypt<br/>Rahul's Private Key"]
    D --> E["👤 Rahul<br/>Plaintext"]

    style B fill:#7B2CBF,color:#fff
    style C fill:#E76F51,color:#fff
    style D fill:#7B2CBF,color:#fff
```

**Examples:**
- RSA
- ECC (Elliptic Curve Cryptography)

**Advantages:**
- Public keys can be distributed openly.
- Helps establish secure communication without sharing a private key.

**Disadvantage:**
- Generally slower than symmetric encryption.

### Symmetric vs Asymmetric Encryption

| Symmetric | Asymmetric |
|---|---|
| Uses one shared secret key | Uses a public-private key pair |
| Generally faster | Generally slower |
| Key sharing must be protected | Public key can be shared openly |
| Example: AES | Examples: RSA, ECC |

**Remember:**

Symmetric = Same secret key.

Asymmetric = Two related keys.

---

## 5. 🔑 What is Hashing?

Hashing is a process of converting data into a fixed-length value called a hash.

Unlike encryption, hashing is designed to be a one-way process. A hash is not normally decrypted to recover the original data.

### Example

```mermaid
flowchart LR
    A["Original Data"] --> B["Hash Function"]
    B --> C["Fixed-Length Hash"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#2A9D8F,color:#fff
```

**Uses of Hashing:**
- Checking data integrity.
- Detecting accidental or intentional changes.
- Secure password storage when used with appropriate password-hashing methods.

**Encryption vs Hashing**

| Encryption | Hashing |
|---|---|
| Designed to be reversible with the correct key | Designed to be one-way |
| Uses keys | Hash functions do not require encryption keys |
| Protects confidentiality | Helps verify integrity |
| Example: AES | Example: SHA-256 |

---

## 6. 📦 Data Compression

### What is Compression?

Compression is the process of reducing the size of data so that it requires less storage space and can be transferred more efficiently.

**Example:**

Suppose you have a file of 100 MB.

After compression, its size becomes 40 MB.

```mermaid
flowchart LR
    A["📁 Original File<br/>100 MB"] --> B["📦 Compression"]
    B --> C["📁 Compressed File<br/>40 MB"]

    style A fill:#E76F51,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#2A9D8F,color:#fff
```

*These sizes are illustrative examples.*

### Why Do We Need Compression?

- Saves storage space.
- Reduces the amount of data transferred.
- Can reduce transfer time when network speed is limited.
- Helps make file sharing more efficient.

---

## 7. Types of Compression

There are two major types of data compression.

### 🟢 A. Lossless Compression

Lossless compression reduces file size without losing the original information.

After decompression, the original data can be recovered exactly.

**Example:**

Suppose a text file contains:

`AAAAABBBBBCCCC`

A compression method can represent repeated patterns more efficiently.

After decompression, the exact original text is restored.

```mermaid
flowchart LR
    A["Original Data"] --> B["Lossless Compression"]
    B --> C["Compressed Data"]
    C --> D["Decompression"]
    D --> E["Exact Original Data"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#F4A261,color:#000
    style D fill:#7B2CBF,color:#fff
    style E fill:#2A9D8F,color:#fff
```

**Examples:**
- ZIP
- PNG
- FLAC

**Uses:**
- Text documents
- Program files
- Important documents
- Data that must be restored exactly

### 🔵 B. Lossy Compression

Lossy compression reduces file size by permanently removing some information that may be less noticeable or less important for the intended use.

After decompression, the file is not exactly identical to the original.

**Example:**

A photograph may be compressed by removing some visual information that is less noticeable to human eyes.

```mermaid
flowchart LR
    A["Original Image"] --> B["Lossy Compression"]
    B --> C["Smaller Image"]
    C --> D["Decompression"]
    D --> E["Approximate Original Image"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#F4A261,color:#000
    style E fill:#2A9D8F,color:#fff
```

**Examples:**
- JPEG
- MP3
- AAC

**Uses:**
- Photos
- Music
- Videos
- Streaming services

### Lossless vs Lossy Compression

| Lossless | Lossy |
|---|---|
| No information is permanently lost | Some information is permanently removed |
| Original data can be recovered exactly | Exact original data cannot be recovered |
| Usually gives a smaller reduction for many media files | Often achieves greater size reduction |
| Examples: ZIP, PNG, FLAC | Examples: JPEG, MP3, AAC |

---

## 8. Compression vs Decompression

| Compression | Decompression |
|---|---|
| Reduces data size | Restores compressed data |
| Performed before storage or transmission | Performed when data is needed |
| Makes files smaller | Makes data usable in its original or reconstructed form |

---

## 9. Encryption vs Compression

These two processes have different purposes.

| Encryption | Compression |
|---|---|
| Protects data | Reduces data size |
| Makes data unreadable without the right key | Makes data more compact |
| Uses encryption algorithms and keys | Uses compression algorithms |
| Example: AES | Example: ZIP |

**Important:** Compression and encryption can be used together. Normally, data is compressed first and then encrypted.

---

## 10. Real-Life Example: Secure File Sharing

Suppose Ankit wants to send a large document securely to Rahul.

The process may look like this:

```mermaid
flowchart TD
    A["📄 Original Document"] --> B["📦 Compression"]
    B --> C["🔐 Encryption"]
    C --> D["🌐 Internet Transmission"]
    D --> E["🔓 Decryption"]
    E --> F["📂 Decompression"]
    F --> G["📄 Original Document"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#7B2CBF,color:#fff
    style D fill:#F4A261,color:#000
    style E fill:#2A9D8F,color:#fff
    style F fill:#2A9D8F,color:#fff
    style G fill:#219EBC,color:#fff
```

This is a simplified example. Real applications may use different processing orders and protocols.

---

## 11. Important Real-World Note

The OSI Presentation Layer is a conceptual model.

In modern TCP/IP networks, encryption, compression and data formatting are often handled by application software, libraries and protocols.

For example:
- HTTPS uses TLS to secure communication.
- JPEG and PNG define image formats.
- ZIP provides file compression.
- UTF-8 represents text characters.

TLS is not simply a standalone Presentation Layer protocol; it provides security functions used by applications over network connections.

---

## 12. Quick Revision

| Concept | Meaning |
|---|---|
| Encryption | Converts plaintext into ciphertext |
| Decryption | Converts ciphertext into plaintext |
| Symmetric Encryption | Uses the same secret key |
| Asymmetric Encryption | Uses public and private keys |
| Hashing | Produces a fixed-length hash value |
| Compression | Reduces data size |
| Decompression | Restores compressed data |
| Lossless Compression | Preserves all original information |
| Lossy Compression | Permanently removes some information |

### 🧠 Remember It Easily

Think of sending a parcel:

- 🔐 Encryption → Locking the parcel.
- 🔓 Decryption → Unlocking the parcel.
- 📦 Compression → Packing it into a smaller box.
- 🔑 Keys → Help control access to protected information.

**One-line Definition:**

The Presentation Layer handles data representation through translation, encryption, decryption and compression so that information can be exchanged in a suitable and protected form.

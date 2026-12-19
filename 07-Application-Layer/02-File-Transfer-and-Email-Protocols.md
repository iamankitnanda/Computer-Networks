
# 📁 File Transfer and Email Protocols

## 1. Introduction

Computers connected through a network can exchange files and emails using different application-layer protocols.

Two important categories are:

1. **File Transfer Protocols** – Used to transfer files between computers.
2. **Email Protocols** – Used to send, receive and access emails.

Let's understand them one by one.

---

# 📁 PART 1: FILE TRANSFER PROTOCOLS

## 2. What is File Transfer?

File Transfer is the process of sending files from one computer to another through a network.

Files may include:
- Documents
- Images
- Videos
- Software
- Audio files

### 🌍 Real-Life Example

Suppose Ankit wants to upload a project file from his laptop to a remote server.

The file transfer process looks like this:

```mermaid
flowchart LR
    A["💻 Sender<br/>Laptop"] --> B["📤 File Transfer"]
    B --> C["🌐 Network"]
    C --> D["📥 File Received"]
    D --> E["🖥️ Receiver<br/>Server"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#F4A261,color:#000
    style E fill:#2A9D8F,color:#fff
```

---

## 3. FTP (File Transfer Protocol)

FTP stands for **File Transfer Protocol**.

It is an application-layer protocol used to transfer files between a client and a server over a network.

### Main Operations of FTP

- Upload files from client to server.
- Download files from server to client.
- Rename files.
- Delete files.
- List files and directories.
- Manage remote directories.

### How FTP Works

FTP uses two separate connections:

1. **Control Connection:** Used to send commands and receive responses.
2. **Data Connection:** Used to transfer files and directory listings.

```mermaid
flowchart TD
    A["💻 FTP Client"] --> B["FTP Server"]
    A --> C["Control Connection<br/>Commands and Responses"]
    C --> B
    A --> D["Data Connection<br/>File Transfer"]
    D --> B

    style A fill:#219EBC,color:#fff
    style B fill:#2A9D8F,color:#fff
    style C fill:#7B2CBF,color:#fff
    style D fill:#E76F51,color:#fff
```

### FTP Ports

| Connection | Port |
|---|---:|
| Control | TCP 21 |
| Data | TCP 20 in traditional active-mode FTP |

**Note:** FTP data connections work differently in active and passive modes. Passive FTP commonly uses server-selected ports for data connections.

### Advantages of FTP

- Supports file upload and download.
- Can transfer large files.
- Supports remote file management.
- Can transfer multiple files.

### Disadvantages of FTP

- Traditional FTP does not encrypt usernames and passwords.
- Data is generally transferred without encryption.
- Not suitable for protecting sensitive information over untrusted networks.

---

## 4. SFTP (SSH File Transfer Protocol)

SFTP stands for **SSH File Transfer Protocol**.

It is a secure file transfer protocol that operates over SSH.

It provides encrypted communication for transferring and managing files.

### How SFTP Works

```mermaid
flowchart LR
    A["💻 SFTP Client"] --> B["🔐 SSH Connection"]
    B --> C["🌐 Secure Network"]
    C --> D["🖥️ SFTP Server"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#2A9D8F,color:#fff
    style D fill:#E9C46A,color:#000
```

### Important Features

- Encrypted file transfer.
- Secure authentication.
- File upload and download.
- Remote file management.
- Uses SSH for secure communication.

### SFTP Port

| Protocol | Default Port |
|---|---:|
| SFTP over SSH | TCP 22 |

### FTP vs SFTP

| FTP | SFTP |
|---|---|
| File Transfer Protocol | SSH File Transfer Protocol |
| Traditional FTP is unencrypted | Uses encrypted SSH communication |
| Usually uses TCP 21 for control | Usually uses TCP 22 |
| Separate control and data connections | Operates through an SSH connection |
| Less secure on untrusted networks | Suitable for secure file transfer |

**Important:** SFTP and FTPS are different protocols. FTPS is FTP secured using TLS.

---

# 📧 PART 2: EMAIL PROTOCOLS

## 5. What is Email?

Email stands for **Electronic Mail**.

It is a method of exchanging digital messages between users through a network.

For example:

Ankit sends an email to Rahul.

- Ankit is the sender.
- Rahul is the receiver.
- An email server helps deliver the message.

### Basic Email Communication

```mermaid
flowchart LR
    A["👤 Ankit<br/>Sender"] --> B["📤 Sender Mail Server"]
    B --> C["🌐 Internet"]
    C --> D["📥 Receiver Mail Server"]
    D --> E["👤 Rahul<br/>Receiver"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#F4A261,color:#000
    style D fill:#7B2CBF,color:#fff
    style E fill:#2A9D8F,color:#fff
```

There are three major email protocols you should know:

1. SMTP
2. POP3
3. IMAP

---

## 6. SMTP (Simple Mail Transfer Protocol)

SMTP stands for **Simple Mail Transfer Protocol**.

It is an application-layer protocol used for sending emails.

It helps transfer emails:
- From an email client to an outgoing mail server.
- Between mail servers.

### How SMTP Works

Suppose Ankit sends an email to Rahul.

1. Ankit writes an email.
2. His email application submits it to the outgoing mail server.
3. SMTP is used to transfer the message.
4. The sender's mail server finds the recipient's mail server.
5. The message is delivered to the recipient's mail server.

```mermaid
sequenceDiagram
    participant A as 👤 Ankit
    participant M1 as 📤 Sender Mail Server
    participant M2 as 📥 Receiver Mail Server
    participant R as 👤 Rahul

    A->>M1: Submit email using SMTP
    M1->>M2: Transfer email using SMTP
    M2-->>M1: Delivery accepted
    M2->>R: Email available in mailbox
```

### Common SMTP Ports

| Port | Purpose |
|---|---|
| 25 | Server-to-server SMTP relay |
| 587 | Message submission, commonly with STARTTLS |
| 465 | Message submission using implicit TLS |

### Important Point

SMTP is mainly used for **sending emails**, not for retrieving emails from a mailbox.

---

## 7. POP3 (Post Office Protocol Version 3)

POP3 stands for **Post Office Protocol Version 3**.

It is an application-layer protocol used by an email client to retrieve emails from a mail server.

### How POP3 Works

Think of POP3 like collecting letters from a post office.

1. Emails arrive at the mail server.
2. The user connects using a POP3 client.
3. The client downloads the available messages.
4. Depending on the settings, downloaded messages may be removed from the server or kept there.

```mermaid
flowchart LR
    A["📥 Mail Server"] --> B["POP3"]
    B --> C["📥 Download Emails"]
    C --> D["💻 User Device"]

    style A fill:#219EBC,color:#fff
    style B fill:#7B2CBF,color:#fff
    style C fill:#F4A261,color:#000
    style D fill:#2A9D8F,color:#fff
```

### POP3 Ports

| Port | Purpose |
|---|---|
| 110 | POP3 |
| 995 | POP3 over implicit TLS |

### Features of POP3

- Downloads emails to a client device.
- Can support offline email reading.
- Often used for simpler, device-focused email access.
- May remove downloaded emails from the server depending on client settings.

---

## 8. IMAP (Internet Message Access Protocol)

IMAP stands for **Internet Message Access Protocol**.

It is an application-layer protocol used to access and manage emails stored on a mail server.

Unlike the typical POP3 workflow, IMAP keeps the mailbox synchronized with the server.

### How IMAP Works

Suppose you use the same email account on:
- Your laptop.
- Your smartphone.
- Your tablet.

When you read or delete an email on one device, IMAP can synchronize that change with the server and other connected devices.

```mermaid
flowchart TD
    A["☁️ Mail Server"] <--> B["💻 Laptop"]
    A <--> C["📱 Smartphone"]
    A <--> D["📲 Tablet"]

    style A fill:#7B2CBF,color:#fff
    style B fill:#219EBC,color:#fff
    style C fill:#2A9D8F,color:#fff
    style D fill:#E9C46A,color:#000
```

### IMAP Ports

| Port | Purpose |
|---|---|
| 143 | IMAP |
| 993 | IMAP over implicit TLS |

### Features of IMAP

- Emails are primarily stored on the server.
- Supports synchronization across multiple devices.
- Supports folders and mailbox management.
- Changes can be synchronized across connected clients.

---

## 9. SMTP vs POP3 vs IMAP

This is one of the most important comparisons.

| Feature | SMTP | POP3 | IMAP |
|---|---|---|---|
| Main Purpose | Sending emails | Retrieving emails | Accessing and managing emails |
| Direction | Outgoing | Incoming | Incoming |
| Storage | Transfers messages | Commonly downloads messages | Primarily server-based |
| Synchronization | Not its main purpose | Limited | Yes |
| Default Port | 25 / 587 | 110 | 143 |
| Secure Port | 465 / 587 with TLS | 995 | 993 |

### Easy Memory Trick

- **SMTP = Send**
- **POP3 = Download**
- **IMAP = Synchronize**

---

## 10. Complete Email Communication

Let's understand how all three protocols work together.

Suppose Ankit sends an email to Rahul.

```mermaid
flowchart TD
    A["👤 Ankit writes email"] --> B["📤 SMTP"]
    B --> C["Sender Mail Server"]
    C --> D["🌐 Internet"]
    D --> E["Receiver Mail Server"]
    E --> F["📥 Rahul accesses mailbox"]
    F --> G["POP3 or IMAP"]
    G --> H["💻 Rahul reads email"]

    style B fill:#7B2CBF,color:#fff
    style E fill:#219EBC,color:#fff
    style G fill:#E76F51,color:#fff
    style H fill:#2A9D8F,color:#fff
```

### Step-by-Step

1. Ankit writes an email.
2. SMTP submits the email to his mail server.
3. SMTP transfers it to Rahul's mail server.
4. Rahul's email client connects to the mailbox.
5. POP3 downloads messages, or IMAP accesses and synchronizes them.
6. Rahul reads the email.

---

## 11. FTP vs SMTP

Both are application-layer protocols, but their purposes are different.

| FTP | SMTP |
|---|---|
| Used for file transfer | Used for email transfer |
| Transfers files | Transfers email messages |
| Client-server file operations | Mail submission and server-to-server delivery |
| Common port 21 | Common ports 25, 587 and 465 |

---

## 12. Quick Revision

| Protocol | Full Form | Main Function |
|---|---|---|
| FTP | File Transfer Protocol | File transfer |
| SFTP | SSH File Transfer Protocol | Secure file transfer |
| SMTP | Simple Mail Transfer Protocol | Sending emails |
| POP3 | Post Office Protocol Version 3 | Downloading emails |
| IMAP | Internet Message Access Protocol | Accessing and synchronizing emails |

### 🧠 Remember It Easily

Imagine a digital post office:

- 📁 FTP → Sends files.
- 🔐 SFTP → Sends files securely.
- 📤 SMTP → Sends emails.
- 📥 POP3 → Downloads emails.
- 🔄 IMAP → Keeps emails synchronized across devices.

**One-line Definition:**

File transfer and email protocols are application-layer protocols that enable computers to exchange files and send, receive and manage electronic messages over a network.

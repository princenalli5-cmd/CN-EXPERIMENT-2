# DNS Client-Server Application Using TCP Socket Programming

## 📌 Project Overview

This project demonstrates a simple **Domain Name System (DNS) resolution application** using Python socket programming. It follows a client-server architecture in which the client sends a domain name to the DNS server, and the server resolves the domain name into its corresponding IPv4 address(es).

The application uses TCP communication to establish a reliable connection between the client and server.

## 🎯 Objectives

- Understand client-server communication using Python.
- Implement TCP socket programming.
- Accept domain names from the client.
- Resolve domain names into IPv4 addresses.
- Handle invalid domain names and network errors.
- Understand the basic working mechanism of DNS resolution.

## 🛠️ Technologies Used

- **Programming Language:** Python
- **Networking Library:** Python Socket
- **Communication Protocol:** TCP
- **DNS Resolution:** `socket.gethostbyname_ex()`
- **IP Version:** IPv4

## 📂 Project Structure

```text
DNS-Client-Server/
│
├── DNS_client.py
├── DNS_server.py
└── README.md
```

## ⚙️ Features

1. **TCP Connection:** Establishes reliable communication between the client and server.
2. **Domain Name Input:** Allows users to enter a domain name.
3. **DNS Resolution:** Converts domain names into IPv4 addresses.
4. **Multiple IP Addresses:** Displays multiple IPv4 addresses when available.
5. **Error Handling:** Handles invalid domains and connection errors.
6. **Client-Server Architecture:** Separates client requests and server-side processing.

## 🚀 Installation and Execution

### Prerequisites

- Python 3.x installed on your system.
- Visual Studio Code or any Python-supported IDE.
- Both client and server files.

### Step 1: Clone or Download the Repository

Download the project files and open the project folder in VS Code.

### Step 2: Start the DNS Server

Open the terminal and execute:

```bash
python DNS_server.py
```

The server will display:

```text
DNS Server is running...
Waiting for client connection...
```

### Step 3: Run the DNS Client

Open another terminal and execute:

```bash
python DNS_client.py
```

### Step 4: Enter a Domain Name

For example:

```text
Enter domain name: google.com
```

## 📸 Sample Output

### Server Output

```text
DNS Server is running...
Waiting for client connection...
Connected to: ('127.0.0.1', 54321)
Received domain: google.com
Response sent: IP Address(es): <resolved IPv4 address>
```

### Client Output

```text
Enter domain name: google.com

DNS Resolution Result:
IP Address(es): <resolved IPv4 address>
```

*Note: The actual IP address depends on DNS resolution at runtime.*

## 🔄 Working Process

1. The DNS server creates a TCP socket.
2. The server binds to IP address `127.0.0.1` and port `5000`.
3. The server listens for incoming client connections.
4. The client establishes a TCP connection with the server.
5. The client accepts a domain name from the user.
6. The domain name is sent to the server.
7. The server uses `socket.gethostbyname_ex()` to resolve the domain.
8. The server sends the resolved IPv4 address(es) back to the client.
9. The client displays the DNS resolution result.
10. The connection is closed.

## 🧠 Concepts Used

| Concept | Description |
|---|---|
| Socket Programming | Enables communication between client and server. |
| TCP | Provides reliable data transmission. |
| Bind | Assigns an IP address and port to the server socket. |
| Listen | Waits for incoming client connections. |
| Accept | Accepts a client connection. |
| Send | Transfers data between client and server. |
| Receive | Receives data from the connected socket. |
| DNS Resolution | Converts domain names into IP addresses. |

## ⚠️ Error Handling

The application handles the following errors:

- **ConnectionRefusedError:** Occurs when the DNS server is not running.
- **socket.gaierror:** Occurs when the domain name cannot be resolved.
- **UnicodeDecodeError:** Occurs when the server receives invalid encoded data.
- **OSError:** Handles general network-related errors.

## 🔮 Future Enhancements

- Support multiple simultaneous clients using threading.
- Implement DNS caching to improve response time.
- Add support for IPv6 address resolution.
- Develop a graphical user interface.
- Store previously resolved domain names.
- Improve communication using structured request and response messages.

## 🏁 Conclusion

This project demonstrates the fundamental working of DNS resolution through Python TCP socket programming. It provides practical knowledge of networking concepts, client-server communication, domain name resolution, and exception handling.

It helps students understand how a client requests domain information from a server and receives the corresponding IP address.

---

**Project:** DNS Client-Server Application  
**Language:** Python  
**Protocol:** TCP  
**Port:** 5000  
**Host:** 127.0.0.1

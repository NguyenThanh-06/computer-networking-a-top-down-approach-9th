# Lab 01 — HTTP Traffic Analysis

## 1. Objectives

- Understand HTTP client-server communication.
- Capture and analyze HTTP traffic using Wireshark.
- Identify HTTP request and response messages.
- Examine HTTP header fields.
- Analyze HTTP status codes (200 OK and 404 Not Found).
- Understand the relationship between HTTP and TCP.

## 2. Experimental Setup

### 2.1. Tools and Environment

| Component | Configuration |
| --- | --- |
| Operating System | Windows |
| HTTP Client | Web Browser |
| HTTP Server | Python HTTP Server |
| Packet Analyzer | Wireshark |
| Network Interface | Loopback |
| IP Address | 127.0.0.1 |
| Transport Protocol | TCP |
| Server Port | 8000 |
### 2.2. Network Topology

### 2.2. Network Topology

The client and server communicate locally through the
loopback interface, while Wireshark captures the traffic.

```mermaid
flowchart TB
    subgraph HOST["Local Computer"]
        direction TB

        C("Client<br/>Web Browser")
        S("HTTP Server<br/>127.0.0.1:8000")
        L(["Loopback Interface<br/>TCP/IP"])
        W("Wireshark")

        C -->|HTTP Request| S
        S -->|HTTP Response| C

        C --- L
        S --- L

        L -.->|Capture traffic| W
    end

    classDef default stroke:#94a3b8,stroke-width:1px
    classDef network fill:#7299cc22,stroke:#7299cc,stroke-width:1px

    class L network

    style HOST fill:transparent,stroke:#94a3b8,stroke-dasharray:5 4,rx:20,ry:20

    linkStyle 0,1 stroke:#7299cc,stroke-width:1.5px
    linkStyle 2,3,4 stroke:#94a3b8,stroke-width:1px
```

## 3. Experiments

### 3.1. HTTP Client-Server Communication

Start a local HTTP server using Python:

```bash
python -m http.server 8000 --bind 127.0.0.1

```

![alt text](image-3.png)

Access the web page from the browser:

```text
http://127.0.0.1:8000/http.html
```
![alt text](image-1.png)

Capture network traffic on the loopback interface
using Wireshark and apply the display filter:

```text
tcp.port == 8000
```
![alt text](image-4.png)

### 3.2. HTTP GET Request

Identify the HTTP GET request using the following
Wireshark display filter:

```text
http.request.method == "GET" && tcp.port == 8000
```

![alt text](image-5.png)
*Figure 5. HTTP GET request captured in Wireshark.*

The captured request line is:

```http
GET /http.html HTTP/1.1
```

| Field | Value | Description |
| --- | --- | --- |
| Method | `GET` | Requests a resource from the server |
| Request URI | `/http.html` | Path of the requested resource |
| HTTP Version | `HTTP/1.1` | HTTP protocol version |
| Source Port | `56446` | Client-side TCP port |
| Destination Port | `8000` | Server listening port |

The client sends an HTTP GET request to retrieve
the resource `/http.html` from the local server.
The communication takes place over a TCP connection
through the loopback interface.

### 3.3. HTTP Response

An HTTP response is a message returned by the server
after receiving and processing an HTTP request.

![alt text](image-8.png)

*Figure 6. HTTP response captured in Wireshark.*

The HTTP response consists of three main components:

| Component | Description |
| --- | --- |
| Status Line | Contains the HTTP version, status code, and reason phrase. |
| Response Headers | Provide additional information about the response. |
| Message Body | Contains the returned data, if present. |

The captured status line is:

```http
HTTP/1.0 200 OK
```

A blank line separates the response headers from
the message body.

### 3.4. HTTP Status Codes

Apply the following Wireshark display filter to
compare the captured HTTP responses:

```text
http.response && tcp.port == 8000
```

![alt text](image-9.png)

*Figure 7. HTTP status codes captured in Wireshark.*

| Status Code | Meaning | Client Behavior |
| --- | --- | --- |
| `200 OK` | Successful request | Processes the returned resource. |
| `304 Not Modified` | Resource has not changed | Reuses the cached resource. |
| `404 File not found` | Resource does not exist at the requested path | Handles the error response. |

### 3.5. HTTP Headers

HTTP headers provide additional information about
HTTP requests and responses.

**Request Headers**

![alt text](image-12.png)

*Figure 8. HTTP request headers.*

| Header | Description |
| --- | --- |
| Host | Identifies the target host and optional port. |
| User-Agent | Identifies the client application. |
| Accept | Specifies acceptable media types. |
| Accept-Encoding | Specifies acceptable content encodings. |
| Connection | Specifies connection management options. |

**Response Headers**

![alt text](image-13.png)

*Figure 9. HTTP response headers.*

| Header | Description |
| --- | --- |
| Server | Provides information about the server software. |
| Date | Indicates when the response was generated. |
| Content-Type | Specifies the media type of the content. |
| Content-Length | Indicates the content length in bytes. |
| Last-Modified | Indicates when the resource was last modified. |

### 3.6. HTTP and TCP

HTTP operates at the application layer, while TCP
provides reliable and ordered data delivery at the
transport layer.

The following display filter isolates the TCP connection
between the client and server:

```text
tcp.port == 57575 && tcp.port == 8000
```

![alt text](image-14.png)

*Figure 10. HTTP communication over a TCP connection.*

**TCP Connection Lifecycle**

| Phase | Frames | Description |
| --- | --- | --- |
| Connection Establishment | 1–3 | Establishes a connection using SYN, SYN-ACK, and ACK. |
| Data Transfer | 4–9 | Exchanges HTTP messages and acknowledges received data. |
| Connection Termination | 10–13 | Closes the connection using FIN and ACK. |

**TCP Reassembly**

The HTTP response is transmitted across two TCP segments
and reassembled by Wireshark.

| Frame | TCP Payload | Content |
| --- | --- | --- |
| 6 | 182 bytes | Status line and response headers, including the blank line |
| 8 | 106 bytes | HTML content |
| Total | 288 bytes | Complete HTTP response |

This experiment demonstrates that a single HTTP message
can be transmitted across multiple TCP segments.

HTTP defines the structure and meaning of application
messages, while TCP ensures reliable and ordered
data delivery.

## 4. Conclusion

This lab demonstrates the operation of HTTP through
practical experiments and packet analysis using Wireshark.

The following concepts were explored:

- HTTP client-server communication.
- HTTP request and response structures.
- HTTP status codes and header fields.
- HTTP caching through the 304 Not Modified response.
- TCP connection establishment, data transfer, and termination.
- TCP sequence numbers, acknowledgment numbers, and reassembly.

The experiment demonstrates how HTTP and TCP work together
to enable communication between network applications.


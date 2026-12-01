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

Perform the experiment in this order:

1. Open a terminal in the folder containing `http.html`.
2. Start the local HTTP server:

    ```bash
    python -m http.server 8000 --bind 127.0.0.1
    ```

    ![Python HTTP server listening on port 8000](http-server-running.png)

    *Figure 1. Python HTTP server running on the loopback address.*

3. In Wireshark, select the loopback interface and start capturing before generating requests.
4. Open the page in a browser:

    ```text
    http://127.0.0.1:8000/http.html
    ```

    ![HTTP page served from localhost](browser-http-page.png)

    *Figure 2. The browser displays the page served from localhost.*

5. Capture network traffic on the loopback interface using Wireshark and apply the display filter:

    ```text
    tcp.port == 8000
    ```

    ![Loopback HTTP traffic in Wireshark](wireshark-http-capture.png)

    *Figure 3. TCP traffic captured on the loopback interface with port 8000 as the filter.*

6. Stop the capture after the requests have completed.

### 3.2. HTTP GET Request

Identify the HTTP GET request using the following
Wireshark display filter:

```text
http.request.method == "GET" && tcp.port == 8000
```


![HTTP GET request packets in Wireshark](wireshark-http-get.png)

*Figure 4. HTTP GET requests captured with the Wireshark display filter.*

The captured request line is:

```http
GET /http.html HTTP/1.1
```

| Field | Value | Description |
| --- | --- | --- |
| Method | `GET` | Requests a resource from the server |
| Request URI | `/http.html` | Path of the requested resource |
| HTTP Version | `HTTP/1.1` | HTTP protocol version |
| Source Port | `57575` | Ephemeral client-side TCP port in this capture |
| Destination Port | `8000` | Server listening port |

The client sends an HTTP GET request to retrieve `/http.html` from the local server. The source port is dynamically assigned by the client and may differ in another capture; port `8000` is the server's listening port.

### 3.3. HTTP Response

An HTTP response is a message returned by the server
after receiving and processing an HTTP request.

![HTTP response details in Wireshark](wireshark-http-response.png)

*Figure 5. HTTP response details, including the status line and response headers.*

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

![HTTP status codes in Wireshark](wireshark-http-status-codes.png)

*Figure 6. Successful, not-modified, and not-found HTTP responses in the capture.*

| Status Code | Meaning | Client Behavior |
| --- | --- | --- |
| `200 OK` | Successful request | Processes the returned resource. |
| `304 Not Modified` | Resource has not changed | Reuses the cached resource. |
| `404 File not found` | Resource does not exist at the requested path | Handles the error response. |

### 3.5. HTTP Headers

HTTP headers provide additional information about
HTTP requests and responses.

**Request Headers**

![HTTP request headers in Wireshark](wireshark-http-request-headers.png)

*Figure 7. HTTP request headers inspected in Wireshark.*

| Header | Description |
| --- | --- |
| Host | Identifies the target host and optional port. |
| User-Agent | Identifies the client application. |
| Accept | Specifies acceptable media types. |
| Accept-Encoding | Specifies acceptable content encodings. |
| Connection | Specifies connection management options. |

**Response Headers**

![HTTP response headers in Wireshark](wireshark-http-response-headers.png)

*Figure 8. HTTP response headers inspected in Wireshark.*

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

![TCP connection with sequence and acknowledgment numbers](wireshark-tcp-seq-ack.png)

*Figure 9. TCP handshake, HTTP data transfer, and connection termination with relative Seq/Ack values.*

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

**Sequence and Acknowledgment Analysis**

Wireshark displays relative sequence numbers for this connection. `Seq` identifies the sequence number of the first payload byte in a segment. `Ack` is cumulative: it identifies the next byte the receiver expects from the other endpoint. The SYN in each direction consumes one sequence number, which is why the first data byte is numbered `1`.

| Packet | Direction | Seq | Ack | Payload | Interpretation |
| --- | --- | ---: | ---: | ---: | --- |
| 4 | Client → server | 1 | 1 | 758 bytes | Carries the GET request and its headers. |
| 5 | Server → client | 1 | 759 | 0 bytes | Acknowledges the 758 client bytes, starting at Seq 1. |
| 6 | Server → client | 1 | 759 | 182 bytes | First part of the HTTP response. |
| 7 | Client → server | 759 | 183 | 0 bytes | Acknowledges the first 182 response bytes. |
| 8 | Server → client | 183 | 759 | 106 bytes | Continues the response at the next sequence number. |
| 9 | Client → server | 759 | 289 | 0 bytes | Acknowledges all 288 response bytes (182 + 106). |

For example, packet 6 starts at server Seq `1` and carries 182 bytes, so the next server byte is Seq `183`. The client's Ack `183` confirms receipt through byte `182`. After packet 8 adds 106 bytes, the next expected byte is `289`, reflected in packet 9's Ack. This illustrates TCP's cumulative acknowledgments and ordered byte stream.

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


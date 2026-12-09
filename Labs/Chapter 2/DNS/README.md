# Lab 02 — DNS Traffic Analysis

## 1. Objectives

- Understand the DNS name resolution process.
- Capture and analyze DNS traffic using Wireshark.
- Examine DNS query and response structures.
- Identify and analyze common DNS record types.
- Understand recursive and iterative DNS resolution.
- Investigate DNS caching and Time to Live (TTL).
- Analyze DNS response codes.
- Understand the relationship between DNS, UDP, and TCP.

## 2. Experimental Setup

### 2.1. Tools and Environment

| Component | Description |
| --- | --- |
| Operating System | Windows |
| Packet Analyzer | Wireshark |
| Command-Line Interface | PowerShell |
| DNS Query Tool | nslookup |
| Network Interface | Active Network Adapter |
| DNS Resolver | Configured DNS Server |
| Transport Protocol | UDP / TCP |
| DNS Server Port | 53 |
| Test Domain | example.com |

### 2.2. Network Topology

```mermaid
flowchart LR
    subgraph PC["Local Computer"]
        C("DNS Client<br/>nslookup") <--> N("Network Adapter")
        N -.->|Capture| W("Wireshark")
    end

    N -->|DNS Query| D("DNS Resolver<br/>Port 53 · UDP / TCP")
    D -->|DNS Response| N

    classDef primary fill:#eaf2ff,stroke:#7299cc,color:#24364b,stroke-width:1.5px
    classDef secondary fill:#f4f5f7,stroke:#a0aab8,color:#374151

    class C,D primary
    class N,W secondary
    style PC fill:transparent,stroke:#94a3b8,stroke-dasharray:5 4
```

*Figure 1. DNS experimental network topology.*



## 3. Experiments

### 3.1. DNS Query and Response

Start packet capture in Wireshark on the active
network interface.

Perform a DNS lookup using the following command:

```powershell
nslookup -type=A example.com
```

![DNS lookup for example.com using nslookup](image.png)

*Figure 2. DNS lookup using nslookup.*

Apply the following Wireshark display filter:

```text
dns.qry.name == "example.com"
```

![DNS query and response for example.com in Wireshark](image-1.png)

*Figure 3. DNS query and response captured in Wireshark.*

The client sends a DNS query requesting the IPv4
address of the domain name.

The DNS resolver processes the query and returns
a DNS response containing the requested DNS records
when resolution succeeds.

### 3.2. DNS Message Structure

DNS query and response messages share the same
message format, consisting of a fixed 12-byte header
and four variable-length sections: Question, Answer,
Authority, and Additional.

Apply the following Wireshark display filter
to display DNS query messages:

```text
dns.qry.name == "example.com" && dns.flags.response == 0
```

Select the DNS query packet and expand the
Domain Name System section in the Packet Details pane.

![DNS query message structure in Wireshark](image-2.png)

*Figure 4. DNS query message structure.*

The captured DNS query (Frame 155) contains
a Transaction ID of `0x0003` and a Flags field
of `0x0100`, indicating a standard query with
recursion desired.

The DNS header contains one question and no
answer, authority, or additional resource records.

The Question section specifies the domain name
`example.com`, query type A, and query class IN.

The QR flag is set to 0, indicating that the
message is a DNS query.

The DNS message is 29 bytes long, consisting of
a 12-byte header and a 17-byte Question section.

Apply the following Wireshark display filter
to display DNS response messages:

```text
dns.qry.name == "example.com" && dns.flags.response == 1
```

Select the corresponding DNS response packet
and expand the Domain Name System section.

![DNS response message structure in Wireshark](image-3.png)

*Figure 5. DNS response message structure.*

The captured DNS response (Frame 156) contains
the same Transaction ID of `0x0003`, allowing
the client to match the response with its
original query.

The Flags field is `0x8100`, indicating a
standard query response with no error.

The QR flag is set to 1, indicating that the
message is a DNS response.

The DNS response contains one question
and two answer resource records.

The Answer section returns two IPv4 addresses
associated with `example.com`:

- `172.66.147.243`
- `104.20.23.154`

The DNS response message is 61 bytes long,
consisting of a 12-byte header, a 17-byte
Question section, and a 32-byte Answer section.

The following table compares the captured
DNS query and response messages.

| Field | DNS Query | DNS Response |
| --- | --- | --- |
| Frame Number | 155 | 156 |
| Transaction ID | 0x0003 | 0x0003 |
| Flags | 0x0100 | 0x8100 |
| QR | 0 | 1 |
| Questions | 1 | 1 |
| Answer RRs | 0 | 2 |
| Authority RRs | 0 | 0 |
| Additional RRs | 0 | 0 |
| DNS Message Length | 29 bytes | 61 bytes | 
### 3.3. DNS Record Types

DNS stores information in the form of resource
records (RRs).

A resource record can be represented by four
components: Name, Value, Type, and Time to Live (TTL).

The meaning of Name and Value depends on the
record type.

| Record Type | Description |
| --- | --- |
| A | Maps a hostname to an IPv4 address. |
| AAAA | Maps a hostname to an IPv6 address. |
| NS | Identifies an authoritative DNS server. |
| CNAME | Maps an alias to a canonical hostname. |
| MX | Identifies a mail exchange server. |
| TXT | Stores textual information. |
| PTR | Provides reverse DNS resolution. |

Start packet capture in Wireshark on the active
network interface.

Perform DNS queries for different record types
using the following commands:

```powershell
nslookup -type=A example.com
nslookup -type=AAAA example.com
nslookup -type=NS example.com
nslookup -type=CNAME www.github.com
nslookup -type=MX gmail.com
nslookup -type=TXT example.com
nslookup -type=PTR 8.8.8.8.in-addr.arpa
```

![nslookup queries for multiple DNS record types](image-4.png)

*Figure 6. DNS queries for different record types.*

Apply the following Wireshark display filter
to display DNS response messages:

```text
dns.flags.response == 1
```

![DNS responses for multiple resource record types](image-5.png)

*Figure 7. DNS responses for different record types.*

Select the corresponding DNS response packets
and expand the Answer section.

Examine the record type and its associated data.

![A resource record shown in Wireshark](image-6.png)

*Figure 8. A resource record.*

An A record contains the IPv4 address associated
with a hostname.

![AAAA resource record shown in Wireshark](image-7.png)

*Figure 9. AAAA resource record.*

An AAAA record contains an IPv6 address.

![NS resource record shown in Wireshark](image-8.png)

*Figure 10. NS resource record.*

An NS record identifies an authoritative DNS
server for a domain.

![CNAME resource record shown in Wireshark](image-9.png)

*Figure 11. CNAME resource record.*

A CNAME record maps an alias hostname to its
canonical hostname.

![MX resource record shown in Wireshark](image-10.png)

*Figure 12. MX resource record.*

An MX record identifies a mail exchange server
and its preference value.

![TXT resource record shown in Wireshark](image-11.png)

*Figure 13. TXT resource record.*

A TXT record contains textual information associated
with a domain name.

![PTR resource record shown in Wireshark](image-12.png)

*Figure 14. PTR resource record.*

A PTR record is used in reverse DNS resolution
to map an IP address to a hostname.

These experiments illustrate the different types
of information that can be retrieved through DNS,
beyond conventional hostname-to-IP address mapping.

### 3.4. DNS Caching

DNS caching allows previously retrieved DNS records
to be reused until they expire, reducing unnecessary
DNS queries.

Clear the local DNS cache using the following command:

```powershell
ipconfig /flushdns
```

![DNS cache cleared by ipconfig /flushdns](image-13.png)

*Figure 15. Clearing the local DNS cache.*

The DNS cache is cleared before capturing DNS traffic
generated by web browsing.

### 3.5. DNS Traffic During Web Browsing

Start packet capture in Wireshark and visit:

http://gaia.cs.umass.edu/kurose_ross/

Apply the following display filter:

```text
dns.qry.name == "gaia.cs.umass.edu" || (http.request.method == "GET" && http.host == "gaia.cs.umass.edu")
```

![DNS and HTTP traffic during web browsing](image-15.png)

*Figure 16. DNS and HTTP traffic during web browsing.*

The DNS query (Frame 1565) and response (Frame 1566)
resolve the hostname to `128.119.245.12`.

The HTTP GET request (Frame 1639) is then sent
to the resolved IP address.

### 3.6. DNS Lookup Analysis

Perform the following DNS lookups:

```powershell
nslookup www.iitb.ac.in
nslookup -type=NS iitb.ac.in
```

![NS and A DNS lookup results for IIT Bombay domains](image-18.png)

*Figure 17. DNS lookup and authoritative name servers.*

Resolve the IP address of the first returned name server.

Perform and capture the following DNS queries:

```powershell
nslookup -type=A www.cs.umass.edu
nslookup -type=NS umass.edu
```

Apply the following display filter:

```text
dns.qry.name == "www.cs.umass.edu" || dns.qry.name == "umass.edu"
```

![A and NS DNS queries and responses in Wireshark](image-16.png)

*Figure 18. DNS queries and responses for A and NS records.*

Examine the transport protocol, port numbers,
and returned resource records.

## 4. Conclusion

This lab demonstrates DNS name resolution,
message structure, resource records, caching,
and the relationship between DNS and HTTP.
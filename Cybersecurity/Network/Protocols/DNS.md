DNS = Domain Name System

Websites have hostnames that are easy to remember, eg: google.com. However, hostnames provide little, if any, information about the location within the Internet of the host. 

Further-more, because hostnames can consist of variable-length alphanumeric
characters, they would be difficult to process by routers. For these reasons,
hosts are also identified by so-called [[IP]] addresses.

The DNS is (1) a distributed database implemented in a hierarchy of DNS servers, and (2) an application-layer protocol that allows hosts to query the distributed database. 

The DNS protocol runs over UDP and uses port 53.

Consider what happens when a browser (that is, an HTTP client),
running on some user’s host, requests the URL www.someschool.edu/
index.html. In order for the user’s host to be able to send an HTTP request
message to the Web server www.someschool.edu, the user’s host must first
obtain the IP address of www.someschool.edu. This is done as follows:

1. The same user machine runs the client side of the DNS application.
2. The browser extracts the hostname, www.someschool.edu, from the URL and passes the hostname to the client side of the DNS application.
3. The DNS client sends a query containing the hostname to a DNS server.
4. The DNS client eventually receives a reply, which includes the IP address for the hostname.
5. Once the browser receives the IP address from DNS, it can initiate a TCP connection to the HTTP server process located at port 80 at that IP address.
### Additional DNS Services

1. Host Aliasing: Maps memorable alias hostnames (e.g., `www.example.com`) to a host's canonical hostname and IP address. Canonical hostname: The actual, official hostname of a host, as opposed to its shorter, user-friendly alias.

2. Mail Server Aliasing: Uses DNS MX records to locate mail servers associated with a domain, allowing user-friendly email addresses (e.g., `bob@yahoo.com`).

3. Load Distribution: Distributes traffic across multiple replicated servers by returning multiple IP addresses and rotating their order in DNS responses (DNS Round Robin).

## How a DNS works


![[Pasted image 20261109185443.png]]

# DNS Server Hierarchy

Main idea: No single DNS server stores the mappings (hostname → IP address) for every device on the Internet. Instead, DNS records are distributed across different DNS servers organized in a hierarchy.

There are three main types of DNS servers:

## 1. Root DNS Servers

- At the top of the DNS hierarchy.
    
- Direct the client to the appropriate TLD DNS servers.
    
- They do not normally provide the final IP address of the requested hostname.
    
- There are 13 logical root server identities, operated by 12 organizations, with nearly 2,000 instances distributed worldwide (according to the textbook's 2024 data).
    

## 2. Top-Level Domain (TLD) DNS Servers

- Handle specific top-level domains, such as:
    
    - Generic TLDs: `.com`, `.org`, `.net`, `.edu`, `.gov`
        
    - Country-code TLDs: `.uk`, `.fr`, `.ca`, `.jp`
        
    
- Direct the client to the authoritative DNS server responsible for the requested domain.
    
- Examples:
    
    - Verisign maintains the `.com` TLD servers.
        
    - Educause maintains the `.edu` TLD servers.
        
    

## 3. Authoritative DNS Servers

- Store the actual DNS records for a domain.
    
- These records map hostnames to IP addresses.
    
- Organizations can either:
    
    - Maintain their own authoritative DNS servers (primary and backup/secondary).
        
    - Pay a service provider to manage their DNS records.



## 1. Local DNS Server

- A local DNS server (also called a default name server) is the DNS server that a host normally contacts first when it needs to resolve a hostname.
    
- It does not strictly belong to the DNS hierarchy (Root → TLD → Authoritative), but plays a central role in DNS resolution.
    
- Usually provided by the ISP (Internet Service Provider) or institution.
    
- Its IP address is typically provided to the host through DHCP when it connects to the network.
    
- You can also configure your device to use a public DNS provider, such as Google's DNS (`8.8.8.8`).
    

Location: A local DNS server is generally close to the host:

- Institutional network: May be on the same LAN.
    
- Residential network: Usually only a few routers away.
    

Main role: Acts as a proxy between the host and the DNS hierarchy. It forwards DNS queries to other DNS servers and returns the results to the requesting host.

## 2. Example: Resolving `gaia.cs.umass.edu`

Suppose:

- Requesting host: `cse.nyu.edu`
    
- NYU's local DNS server: `dns.nyu.edu`
    
- Authoritative DNS server: `dns.umass.edu`
    
- Requested hostname: `gaia.cs.umass.edu`
    

The DNS resolution process:

1. Host → Local DNS

`cse.nyu.edu` sends a query for `gaia.cs.umass.edu` to `dns.nyu.edu`.

2. Local DNS → Root DNS

Root recognizes `.edu` and returns the addresses of `.edu` TLD servers.

3. Local DNS → TLD DNS

TLD recognizes `umass.edu` and returns the address of its authoritative DNS server, `dns.umass.edu`.

4. Local DNS → Authoritative DNS

`dns.umass.edu` returns the IP address of `gaia.cs.umass.edu`.

5. Local DNS → Requesting Host

The local DNS server returns the obtained IP address to `cse.nyu.edu`.

Number of DNS messages: 8

- 4 query messages.
    
- 4 reply messages.
    

Each query has a corresponding reply. The local DNS server handles communication with the DNS hierarchy on behalf of the requesting host.

![[Pasted image 20261109221837.png]]

## 3. Intermediate DNS Servers

The TLD server does not always know the address of the final authoritative DNS server.

Sometimes, it provides the address of an intermediate DNS server, which then points to the actual authoritative server.

Example:

Suppose:

- `dns.umass.edu` manages DNS for the entire university.
    
- Each department has its own authoritative DNS server.
    
- `dns.cs.umass.edu` is authoritative for the Computer Science department.
    

When resolving `gaia.cs.umass.edu`:

1. The TLD server returns the address of `dns.umass.edu`.
    
2. `dns.umass.edu` identifies that `cs.umass.edu` has its own DNS server.
    
3. It returns the address of `dns.cs.umass.edu`.
    
4. The local DNS server contacts `dns.cs.umass.edu`.
    
5. The authoritative server returns the requested IP address.
    

Total: 10 DNS messages (5 queries + 5 replies).

## 4. Recursive and Iterative DNS Queries

There are two ways DNS queries can be handled.

### A. Recursive Query

- The requesting DNS client asks a DNS server to obtain the final answer on its behalf.
    
- The contacted server takes responsibility for finding the answer and returning it.
    

Example: The host `cse.nyu.edu` asks its local DNS server to resolve `gaia.cs.umass.edu`.

### B. Iterative Query

- The contacted DNS server responds with the information it has.
    
- If it does not know the final answer, it provides a referral (the address of another DNS server).
    
- The requesting server then contacts that next DNS server itself.
    

Example: The local DNS server contacts the root server, then the TLD server, and finally the authoritative server.

### Typical DNS Query Pattern

|Communication|Query type|
|---|---|
|Host → Local DNS|Recursive|
|Local DNS → Root DNS|Iterative|
|Local DNS → TLD DNS|Iterative|
|Local DNS → Authoritative DNS|Iterative|

Important distinction:

- Recursive: Find the final answer for me.
    
- Iterative: Give me the answer if you know it; otherwise, tell me where to look next.
    

The two query types are not mutually exclusive across an entire lookup. A single DNS resolution process can use both, as in the example above.

# DNS Caching

## 1. What is DNS Caching?

DNS caching is the process of temporarily storing DNS records (hostname → IP address mappings) in a DNS server's memory so they can be reused for future queries.

Its main purposes are:

- Reduce DNS resolution time: Avoid repeating the entire lookup process.
    
- Reduce DNS traffic: Fewer queries need to be sent across the Internet.
    

## 2. How Does DNS Caching Work?

1. A DNS server receives a reply containing DNS records.
    
2. It stores the received information in its local cache.
    
3. When another query arrives for the same hostname, it checks its cache.
    
4. If the required record is available and has not expired, it returns the answer directly without contacting other DNS servers.
    

Important: A DNS server can cache records even if it is not authoritative for that domain.

## 3. Example: Resolving `cnn.com`

Suppose:

- `apricot.nyu.edu` requests the IP address of `cnn.com`.
    
- NYU's local DNS server (`dns.nyu.edu`) performs the lookup and obtains the IP address.
    
- A few hours later, another host, `kiwi.nyu.edu`, requests the IP address of `cnn.com`.
    

Since `dns.nyu.edu` already has the mapping cached, it can immediately return the IP address to `kiwi.nyu.edu`.

It does not need to contact the root, TLD, or authoritative DNS servers again.

## 4. Cache Expiration (TTL)

DNS records are not permanent because hostnames and their IP address mappings can change.

Therefore:

- Cached records are stored only for a limited period.
    
- After that period, they are discarded from the cache.
    
- This prevents DNS servers from indefinitely providing outdated information.
    

This expiration period is controlled by TTL (Time To Live). The textbook mentions two days as a common example, but actual TTL values vary.

## 5. Caching TLD Server Addresses

Local DNS servers can also cache the IP addresses of TLD servers.

For example, after resolving a `.com` domain, the local DNS server may already know the addresses of `.com` TLD servers.

For subsequent `.com` lookups, it can skip contacting the root DNS servers.

In fact, because of DNS caching, root DNS servers are bypassed for all but a very small fraction of DNS queries.


## Know the common DNS record types.

DNS doesn't only map hostnames to IP addresses. It stores different types of records.

| Record | Purpose                                                                              |
| ------ | ------------------------------------------------------------------------------------ |
| A      | Maps hostname to IPv4 address                                                        |
| AAAA   | Maps hostname to IPv6 address                                                        |
| CNAME  | Maps an alias to its canonical hostname                                              |
| MX     | Identifies mail servers for a domain                                                 |
| NS     | Identifies authoritative DNS servers                                                 |
| TXT    | Stores text information, often used for domain verification and email authentication |
| PTR    | Maps an IP address back to a hostname (reverse DNS lookup)                           |
|        |                                                                                      |


![[Pasted image 20261109222733.png]]for later>
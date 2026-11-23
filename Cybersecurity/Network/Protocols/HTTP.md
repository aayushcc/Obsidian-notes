The HyperText Transfer Protocol (HTTP) is defined in \[RFC 1945], \[RFC 7230],
\[RFC 7540] and \[RFC 9114]. 

HTTP is implemented in two programs: a client program and a server pro-
gram. The client program and server program, executing on different end
systems, talk to each other by exchanging HTTP messages. HTTP defines the
structure of these messages and how the client and server exchange the mes-
sages.

A Web page (also called a document) consists of objects. An **object** is sim-
ply a file—such as an HTML file, a JPEG image, a Javascrpt file, a CCS style
sheet file, or a video clip—that is addressable by a single URL. Most Web pages
consist of a base HTML file and several referenced objects. For example, if a
Web page contains HTML text and five JPEG images, then the Web page has
six objects: the base HTML file plus the five images. The base HTML file refer-
ences the other objects in the page with the objects’ URLs. Each URL has two
components: the hostname of the server that houses the object and the object’s
path name. For example, the URL
http://www.someSchool.edu/someDepartment/picture.gif
has www.someSchool.edu for a **hostname** and /someDepartment/
picture.gif for a **path name. 

Because Web browsers implement the client side of HTTP, in the context of the Web, we will use the words browser and client interchangeably. 
Web servers, which implement the server side of HTTP, house Web objects, each addressable by a URL. Popular Web servers include Apache, Nginx, and Microsoft Internet Information Server.

HTTP defines how Web clients request Web pages from Web servers and
how servers transfer Web pages to clients. 

When a user requests a Web page (for example, clicks on a hyperlink), the
browser sends HTTP request messages for the objects in the page to the server.
The server receives the requests and responds with HTTP response messages
that contain the objects

**HTTP Over TCP**:

1. TCP connection and socket interface

- The HTTP client (browser) first establishes a TCP connection with the server.
    
- Both client and server communicate with TCP through their socket interfaces.
    
- A socket acts as the interface (door) between an application process and its transport-layer connection.
    
- The client sends HTTP requests through its socket and receives HTTP responses through it. The server does the reverse.
    

2. TCP's responsibility

- Once data is handed to TCP through the socket, its reliable delivery becomes TCP's responsibility.
    
- TCP ensures that HTTP request and response data eventually reaches the destination intact.
    
- HTTP does not need to handle packet loss, retransmission, or out-of-order delivery. These are handled by TCP and lower layers.
    
- This is a key advantage of layered architecture: each layer handles its own responsibilities.
    

3. HTTP is stateless

- An HTTP server does not retain information about previous requests from a client.
    
- If a client requests the same resource twice, the server sends it again rather than remembering that it already sent it.
    
- Therefore, HTTP is called a stateless protocol.
    

4. Client-server architecture

- The Web follows the client-server application architecture.
    
- A Web server is continuously available (always on), typically has a fixed IP address, and serves requests from potentially millions of browsers.

## HTTP with Non-Persistent Connections (not normal or popular, not usually used)

Example: A webpage consists of 1 HTML file and 10 JPEG images, all stored on the same server.

### 1. How it works

1. TCP connection: The browser establishes a TCP connection with the server (`www.someSchool.edu`) on port 80 (default HTTP port).
    
2. HTTP request: The browser sends an HTTP request through its socket, specifying the requested resource path (e.g., `/someDepartment/home.index`).
    
3. HTTP response: The server retrieves the requested object, encapsulates it in an HTTP response, and sends it back through its socket.
    
4. Connection closure: The server initiates TCP connection closure after sending the response. TCP ensures reliable delivery before terminating the connection.
    
5. HTML processing: The browser receives the HTML file, extracts it, and examines it for references to other objects (10 JPEG images).
    
6. Repeat: The same process (steps 1–4) is repeated for each referenced JPEG image.
    

Important points:

- Each non-persistent TCP connection carries exactly one HTTP request and one HTTP response.
    
- Each requested object requires a separate TCP connection.
    
- In this example: 11 objects = 11 TCP connections.
    
- The browser interprets and displays the webpage. How it is visually rendered is not defined by HTTP; HTTP only defines communication between the client and server HTTP programs.
    

### 2. Round-Trip Time (RTT)

RTT (Round-Trip Time): The time taken by a small packet to travel from the client to the server and back to the client.

RTT includes:

- Propagation delays.
    
- Queuing delays in intermediate routers and switches.
    
- Packet-processing delays.
    

Time required to retrieve an object using non-persistent HTTP:

There are two RTTs involved:

1. TCP connection establishment (1 RTT): TCP uses a three-way handshake:

- Client → Server: SYN
    
- Server → Client: SYN-ACK
    
- Client → Server: ACK
    

The first two steps take approximately 1 RTT. The HTTP request can be sent along with the third step (ACK).

2. HTTP request and response (1 RTT):

- Client sends the HTTP request.
    
- Server receives it and sends the requested object.
    
- Client receives the response.
    

Approximate response time

# 2 RTTs + transmission time

1 RTT — TCP connection establishment

1 RTT — HTTP request and response

Transmission time — Server's transmission of the requested object

### 3. HTTP with Persistent Connections (more used)

Problem with non-persistent connections:

- A new TCP connection must be established for every requested object.
    
- Each connection requires TCP buffers and connection-related variables to be maintained at both ends.
    
- This creates additional overhead for the server, especially when serving hundreds of clients simultaneously.
    
- Each object incurs approximately 2 RTTs of connection and request-response delay.
    

How persistent connections solve this:

- The server keeps the TCP connection open after sending a response.
    
- Subsequent requests and responses between the same client and server reuse the existing TCP connection.
    
- An entire webpage (1 HTML file + 10 images) can be transferred over a single TCP connection.
    
- Multiple webpages on the same server can also use that connection.
    

HTTP Pipelining:

- Multiple HTTP requests can be sent back-to-back without waiting for responses to previous requests.
    
- The server processes the requests and sends the corresponding responses back-to-back.
    
- The server generally closes an idle persistent connection after a configurable timeout.
    

### 4. Non-Persistent vs Persistent HTTP

|Feature|Non-persistent|Persistent|
|---|---|---|
|TCP connections|New connection per object|Reuses connection|
|Connection closure|After each object|Remains open|
|TCP overhead|Higher|Lower|
|Object retrieval delay|Approximately 2 RTTs per object|Avoids repeated connection-establishment RTTs|
|Multiple objects|Separate connections|Same connection|

Core takeaway: Non-persistent HTTP establishes a new TCP connection for every object. Persistent HTTP reuses an existing TCP connection to transfer multiple objects, reducing connection overhead and latency.

## HTTP Request Message Format

### 1. General structure

An HTTP request message consists of:

1. Request line: Contains the method, URL, and HTTP version.
    
2. Header lines: Provide additional information about the request.
    
3. Empty line: An additional CRLF marks the end of the headers.
    
4. Entity body: Contains data sent with the request, when applicable.
    

CRLF (Carriage Return + Line Feed):

- Each line ends with CRLF (`\r\n`).
    
- An additional CRLF after the headers marks the end of the header section.
![[Pasted image 20261108190517.png]]

![[Pasted image 20261108190113.png]]

![[Pasted image 20261108190155.png|522]]

//Biccha ko wireshark bata, baki book ko

### 2. Request line

Contains three fields:

|Field|Description|
|---|---|
|Method|Specifies the action to perform (GET, POST, HEAD, PUT, DELETE).|
|URL|Identifies the requested resource.|
|HTTP version|Specifies the HTTP version implemented by the client.|

Common HTTP methods:

| Method | Purpose                                                                                                             |
| ------ | ------------------------------------------------------------------------------------------------------------------- |
| GET    | Requests an object/resource from the server. Most commonly used method.                                             |
| POST   | Sends data (e.g., form inputs) to the server.                                                                       |
| HEAD   | Similar to GET, but the server returns the response headers without the requested object. Often used for debugging. |
| PUT    | Uploads an object to a specific path on the server. Carries the object being uploaded in the entity body.           |
| DELETE | Deletes an object from the server.                                                                                  |

### 3. Header lines

Additional information that helps the server process the request.

Using the example request:

| Header              | Purpose                                                                                                                     |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------- |
| `Host`              | Specifies the hostname where the requested object resides. Required in HTTP/1.1; useful for Web proxy caches.               |
| `Connection: close` | Requests that the server close the TCP connection after sending the response (no persistent connection).                    |
| `User-Agent`        | Identifies the client/browser type. Allows servers to provide different versions of an object to different browsers.        |
| `Accept-Language`   | Specifies the client's preferred language. Server sends that language version if available; otherwise, its default version. |

Content negotiation: HTTP mechanisms that allow clients and servers to agree on suitable content characteristics, such as language.

### 4. Entity body

Contains data sent by the client in the request.

- GET: Entity body is normally empty.
    
- POST: Commonly contains data entered into HTML form fields.
    
- The server can use the submitted data to generate a response specific to the user's input.
    

Important: HTML forms do not necessarily use POST. They can also use GET.

### 5. GET vs POST when submitting forms

Suppose a search form has two fields:

- First input: `monkeys`
    
- Second input: `bananas`
    

GET method:

- Form inputs are included in the requested URL.
    
- Example:
    

```
www.somesite.com/animalsearch?monkeys&bananas
```

POST method:

- Form inputs are included in the entity body of the HTTP request.
    
- The URL does not need to contain the submitted form data.
    

Key revision points:

- HTTP request messages are written in ASCII text in the HTTP/1.x format discussed here.
    
- Request line = Method + URL + HTTP version.
    
- Header lines provide additional request information.
    
- An empty line (additional CRLF) marks the end of headers.
    
- Entity body carries submitted data when applicable.
    
- GET retrieves resources; POST commonly submits form data; HEAD retrieves headers only; PUT uploads; DELETE removes resources.

## HTTP Response Message Format 

![[Pasted image 20261109170851.png]]![[Pasted image 20261109170947.png]]![[Pasted image 20261109171500.png]]

### 1. General structure

An HTTP response message consists of three sections:

1. Status line: Contains the HTTP version, status code, and status phrase.
    
2. Header lines: Provide information about the response and the returned object.
    
3. Entity body: Contains the requested object itself (e.g., HTML, an image, or a file).
    

### 2. Status line

Contains three fields:

|Field|Description|
|---|---|
|Protocol version|HTTP version used by the server.|
|Status code|Numeric code indicating the result of the request.|
|Status phrase|Human-readable description of the result.|

Example: `HTTP/1.1 200 OK`

### 3. Header lines

Using the example response:

| Header              | Purpose                                                                                                                                                                                                                                       |
| ------------------- | --------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------------- |
| `Connection: close` | Informs the client that the server will close the TCP connection after sending the response.                                                                                                                                                  |
| `Date`              | Date and time when the response was created and sent, not when the object was created or modified.                                                                                                                                            |
| `Server`            | Identifies the web server software that generated the response (e.g., Apache).- **Apache/2.2.3:** The web server software and its reported version.<br>- **(CentOS):** The operating-system identification associated with that Apache build. |
| `Last-Modified`     | Indicates when the requested object was last modified or created. Important for caching.                                                                                                                                                      |
| `Content-Length`    | Specifies the size of the object in bytes.                                                                                                                                                                                                    |
| `Content-Type`      | Specifies the media type of the object in the entity body (e.g., `text/html`). The actual content type is determined by this header, not the file extension.                                                                                  |

Caching: `Last-Modified` helps browsers and proxy servers determine whether a cached object is still up to date.

### 4. Entity body

- Contains the actual requested object.
    
- Examples: HTML documents, images, files, etc.
    
- Its content type is indicated by the `Content-Type` header.
    

### 5. Common HTTP Status Codes

| Status code                    | Meaning                                                                                                                             |
| ------------------------------ | ----------------------------------------------------------------------------------------------------------------------------------- |
| 200 OK                         | Request succeeded; requested information is returned.                                                                               |
| 301 Moved Permanently          | Requested object has permanently moved. Its new URL is provided in the `Location` header; the client can automatically retrieve it. |
| 400 Bad Request                | Server cannot understand the request due to a malformed or invalid request.                                                         |
| 404 Not Found                  | Requested document/resource does not exist on the server.                                                                           |
| 505 HTTP Version Not Supported |                                                                                                                                     |
![[Pasted image 20261106215558.png]]

# Introduction to TCP

The most fundamental responsibility of TCP is to extend IP's delivery service between two end systems to a delivery service between two processes running on those end systems. Extending host-to-host delivery to process-to-process delivery is called **transport-layer multiplexing and demultiplexing**.

TCP also provides integrity checking by including error-detection fields in its segments' headers.

First and foremost, TCP provides **reliable data transfer**. Using flow control, sequence numbers, acknowledgments, and timers, TCP ensures that data is delivered from the sending process to the receiving process correctly and in order. TCP thus converts IP's unreliable service between end systems into a reliable data transport service between processes.

TCP also provides **congestion control**. Congestion control is not so much a service provided to the invoking application as it is a service for the Internet as a whole, for the general good. This is done by regulating the rate at which the sending sides of TCP connections can send traffic into the network.

A protocol that provides reliable data transfer and congestion control is necessarily complex. Understanding TCP requires studying the principles of reliable data transfer and congestion control, as well as how TCP specifically implements these services. This involves alternating between the general principles behind these services and the TCP protocol itself.


# Connection-Oriented Multiplexing and Demultiplexing with TCP

## How TCP Connection Establishment and Demultiplexing Work

Consider a TCP server listening on port **12000** and a client that wants to connect to it.

**1. The server prepares to receive connections**

The server application creates a _listening socket_ associated with port **12000**.

This socket is called a welcoming socket because its purpose is to wait for incoming TCP connection requests from clients.

**2. The client initiates a connection**

The client creates a TCP socket and requests a connection to the server's IP address and port **12000**.

The operating system automatically assigns the client an available ephemeral source port (for example, 51000).

The client then sends a TCP connection-establishment request. This is a TCP segment containing the **SYN flag**, which indicates a request to establish a connection.

For example:

- Source: `192.168.1.10:51000`
    
- Destination: `203.0.113.5:12000`
    

**3. The server receives the connection request**

When the connection-request segment reaches the server, its operating system examines the destination port number (12000) and identifies the listening socket waiting for connections on that port.

At this stage, the request is directed to the listening socket, not to an already established connection socket.

TCP then performs its connection-establishment process (the three-way handshake).

**4. The server creates a new connected socket**

Once the connection is established, the server application accepts it, and the operating system provides a new _connected socket_ for communicating with that particular client.

Importantly, this is separate from the original listening socket. The listening socket remains available to accept additional connections.

The newly established connection is identified using four values:

1. Source IP address.
    
2. Source port number.
    
3. Destination IP address.
    
4. Destination port number.
    

Together, these values form the **four-tuple** that identifies the TCP connection. (This applies to the client as well)

For our example:

`(192.168.1.10, 51000, 203.0.113.5, 12000)`

![[Pasted image 20261121001223.png]]


**5. Subsequent segments are demultiplexed using the four-tuple**

After the connection is established, incoming TCP segments are matched against their four-tuple to identify the appropriate connected socket.

All subsequent segments matching that connection's four values are delivered to its associated socket and application process.

This is TCP demultiplexing.

**6. Multiple clients can connect to the same server port**

A server can support many simultaneous TCP connections, each with its own connected socket and four-tuple.

For example:

|Connection|Source IP|Source port|Destination port|
|---|---|---|---|
|Client A|192.168.1.10|51000|12000|
|Client B|192.168.1.20|52000|12000|
|Client C|192.168.1.30|53000|12000|

Notice that all three connections use the same server port (12000).

However, their four-tuples differ, allowing the operating system to distinguish between the connections and deliver incoming segments to the correct connected sockets.

The listening socket can continue accepting new connection requests while existing connected sockets handle communication with their respective clients.

## Key Takeaway

Unlike UDP, which primarily uses the destination IP address and destination port to identify the receiving socket, TCP uses the **four-tuple (source IP, source port, destination IP, destination port)** to identify individual established connections.

This allows multiple clients to communicate with the same server IP address and port simultaneously, without their TCP connections being confused.
A transport layer protocol that only provides process-to-process communication and error checking, making it an unreliable protocol.

With UDP there is no handshaking between sending and receiving transport-layer entities before sending a segment. For this reason, UDP is said to be connectionless.
# Connectionless Multiplexing and Demultiplexing with UDP

## 1. UDP Port Assignment

When a UDP socket is created, the transport layer automatically assigns it an available port number, typically from **1024 to 65535**.

Alternatively, an application can explicitly bind its socket to a particular port number.

- **Client:** Typically receives an automatically assigned (ephemeral) port number.
    
- **Server:** Typically uses a specific, predefined port number so clients know where to send requests.
    
- **Well-known protocols:** Servers use their corresponding well-known port numbers, such as HTTP (80) or DNS (53).
    

## 2. UDP Multiplexing: Sending Data

Consider two hosts:

- Host A has a UDP socket using port **19157**.
    
- Host B has a UDP socket using port **46428**.
    

Host A wants to send application data to Host B.

The process happens as follows:

1. The application passes data to its UDP socket.
    
2. The transport layer creates a UDP segment containing the application data, source port (**19157**) and destination port (**46428**), along with other header fields.
    
3. The segment is passed to the network layer.
    
4. The network layer encapsulates it inside an IP datagram and makes a best-effort attempt to deliver it to Host B.
    

This is UDP multiplexing: collecting data from sockets, creating segments with the necessary header information, and passing them to the network layer.

![[Pasted image 20261120235554.png]]
## 3. UDP Demultiplexing: Receiving Data

When the segment reaches Host B:

1. The network layer passes the UDP segment to the transport layer.
    
2. The transport layer examines its destination port (**46428**).
    
3. It identifies the UDP socket associated with that destination IP address and port.
    
4. The segment's application data is delivered through that socket to the attached application process.
    

This is UDP demultiplexing.

**Important:** A host can run multiple applications, each using different UDP sockets and port numbers. The destination port helps the transport layer deliver incoming segments to the correct socket.

## 4. How UDP Identifies the Receiving Socket

A UDP socket is identified by a two-tuple:

**(Destination IP address, Destination port number)**

This has an important implication:

Suppose two UDP segments arrive at Host B with:

- Different source IP addresses and/or source port numbers.
    
- The same destination IP address and destination port number.
    

Both segments are delivered to the **same destination socket and application process**.

In other words, UDP demultiplexing does not use the sender's IP address and port number to distinguish between these incoming datagrams.

## 5. Purpose of the Source Port Number

The source port number serves as part of the **return address**.

Suppose Host A sends a UDP segment to Host B:

|Header field|Value|
|---|---|
|Source port|19157|
|Destination port|46428|

When Host B wants to reply:

|Header field|Value|
|---|---|
|Source port|46428|
|Destination port|19157|

Host B uses the source port from the original segment as the destination port in its reply.

The complete return address consists of:

- Host A's IP address.
    
- Host A's source port number.
    

This allows Host B to send its response back to the correct application socket on Host A.

## 6. Key Takeaways

- UDP automatically assigns available ephemeral ports, although applications can bind to specific ports.
    
- Servers typically use predefined ports; clients typically use automatically assigned ports.
    
- Multiplexing happens at the sender; demultiplexing happens at the receiver.
    
- UDP identifies the receiving socket using the destination IP address and destination port.
    
- Different senders can send datagrams to the same destination socket.
    
- The source port provides part of the return address, allowing applications to reply.
    
- UDP is connectionless: it does not establish a connection before sending data.



# UDP segment structure


![[Pasted image 20261124145421.png]]

The length field specifies the length of the UDP segment, including the header, in bytes.
The checksum is used by the receiving host to check whether errors have been introduced into the segment.


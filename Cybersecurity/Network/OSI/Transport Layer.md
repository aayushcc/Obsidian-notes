Imagine two houses on opposite sides of the country, each with 12 children who love writing letters to their cousins in the other house. Every week, that's 144 letters travelling between the two families.

In each house, two kids, Ann and Bill, have an important job: they collect letters from their brothers and sisters, hand them to the postal service, and distribute incoming letters to the correct children.

Now here's the interesting part:

- The postal service (Network Layer) only cares about delivering mail from one house to another. It doesn't care which child sent or receives it.
    
- Ann and Bill (Transport Layer) handle the letters inside each house, making sure they reach the correct child.
    

This is exactly how networking works:

- Network layer: Host-to-host communication.
    
- Transport layer: Process-to-process communication.
    

A few more interesting details:

- Ann and Bill work only inside their respective houses. Similarly, the transport layer operates at end systems, not intermediate routers.
    
- Imagine Ann and Bill go on vacation and are replaced by two younger cousins, Susan and Harvey, who sometimes lose letters and deliver mail less frequently. Different transport protocols can offer different levels of service, just like these different mail handlers.
    
- Ann and Bill cannot guarantee delivery within three days if the postal service itself cannot guarantee it. Similarly, transport-layer services are constrained by the network layer. However, transport can still add features like reliable delivery and encryption even when the underlying network doesn't provide them.
    

The whole analogy in one sentence:

The postal service gets the letter to the right house; Ann and Bill get it to the right child inside that house.

**Some Terminologies**:

Internet Literature: 
	TCP packets = segments
	UDP packets = datagrams
	Network layer packets = also datagram

Book im reading:
*Segment* -> Transport layer packer  (Both TCP and UDP)
*Datagram* -> network layer packet

Extending host-to-host delivery to process-to-process delivery is called
­**transport-layer multiplexing and demultiplexing**. [[IP]] is host to host service and Transport layer protocols extend that service to process to process.


# Transport-Layer Multiplexing and Demultiplexing

## 1. Purpose

The network layer (IP) provides **host-to-host delivery**. The transport layer extends this to **process-to-process delivery**, ensuring data reaches the correct application running on the destination host.

This is achieved through multiplexing and demultiplexing.

## 2. Multiplexing vs. Demultiplexing

- **Multiplexing (Sender):** Collects data from different application sockets, adds transport-layer header information, creates segments, and passes them to the network layer.
    
- **Demultiplexing (Receiver):** Examines incoming segment headers, identifies the appropriate receiving socket, and delivers the data to it.
    

## 3. Understanding Sockets

A **socket** is the interface (or door) through which an application process sends and receives network data.

- The transport layer delivers data to sockets, not directly to application processes.
    
- A process can have one or more sockets.
    
- Each socket has an identifier that allows the transport layer to distinguish it from other sockets.
    
- The identifier format differs between UDP and TCP.
    

## 4. Port Numbers

Transport-layer segments contain two important fields:

- **Source port:** Identifies the sending application's port.
    
- **Destination port:** Identifies the receiving application's port.
    

Port numbers are 16-bit values, ranging from **0 to 65,535**.

Ports 0–1023 are called **well-known ports** and are reserved for established application protocols.

Examples:

- HTTP: 80
    
- FTP: 21
    
- SSH: 22
    

When developing a new network application, an appropriate port number must be assigned.

## 5. How Demultiplexing Works

When a segment arrives at the destination host:

1. The transport layer examines the segment's header.
    
2. It uses the relevant header fields to identify the receiving socket.
    
3. It delivers the segment's data through that socket to the attached application process.
    

**Important:** Each socket can be associated with a port number. This is basically how UDP demultiplexing works. TCP demultiplexing is more sophisticated and uses additional identification information.

## 6. Key Takeaways

- Multiplexing happens at the sender; demultiplexing happens at the receiver.
    
- Multiplexing gathers data from multiple sockets and creates transport-layer segments.
    
- Demultiplexing delivers incoming segments to the correct sockets.
    
- Port numbers help identify the sending and receiving applications.
    
- These operations are necessary whenever multiple applications share a transport-layer protocol.
    
- Both [[UDP]] and [[TCP]] perform multiplexing and demultiplexing, but their demultiplexing mechanisms differ.
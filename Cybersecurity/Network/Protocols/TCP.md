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

The operating system automatically assigns the client an available ephemeral source port (for example, 51000) or it could be specified by the programmer.

The client then sends a TCP connection-establishment request. This is a TCP segment containing the **SYN flag**, which indicates a request to establish a connection.

For example:

- Source: `192.168.1.10:51000`
    
- Destination: `203.0.113.5:12000`
    

**3. The server receives the connection request**

When the connection-request segment reaches the server, its operating system examines the destination port number (12000) and identifies the listening socket waiting for connections on that port.

At this stage, the request is directed to the listening socket, not to an already established connection socket.

TCP then performs its connection-establishment process (the three-way handshake).

**4. The server creates a new connection socket**

Once the connection is established, the server application accepts it, and the operating system provides a new _connection socket_ for communicating with that particular client.

Importantly, this is separate from the original listening socket. The listening socket remains available to accept additional connections.

The newly established connection is identified using four values:

1. Source IP address.
    
2. Source port number.
    
3. Destination IP address.
    
4. Destination port number.
    


**On the server side, the four-tuple is:**

`(client IP, client port, server IP, server port)`
So i uses the clients POV.

Together, these values form the **four-tuple** that identifies the TCP connection. (This applies to the client as well)

For our example:

`(192.168.1.10, 51000, 203.0.113.5, 12000)`

![[Pasted image 20261121001223.png]]
It's called a three way handshake as 3 segments are passed in this connection establishment procedure.


**And remember, the socket is new but the port is same. So the client sends its requests to the same address**.

**5. Subsequent segments are demultiplexed using the four-tuple**

After the connection is established, incoming TCP segments are matched against their four-tuple to identify the appropriate connected socket.

All subsequent segments matching that connection's four values are delivered to its associated socket and application process.

This is TCP demultiplexing.

**6. Multiple clients can connect to the same server port**

A server can support many simultaneous TCP connections, each with its own connected socket and four-tuple.

For example:

| Connection | Source IP    | Source port | Destination port |
| ---------- | ------------ | ----------- | ---------------- |
| Client A   | 192.168.1.10 | 51000       | 12000            |
| Client B   | 192.168.1.20 | 52000       | 12000            |
| Client C   | 192.168.1.30 | 53000       | 12000            |

Notice that all three connections use the same server port (12000).

However, their four-tuples differ, allowing the operating system to distinguish between the connections and deliver incoming segments to the correct connected sockets.

The listening socket can continue accepting new connection requests while existing connected sockets handle communication with their respective clients.

![[Pasted image 20261124143521.png]]

## Key Takeaway

Unlike UDP, which primarily uses the destination IP address and destination port to identify the receiving socket, TCP uses the **four-tuple (source IP, source port, destination IP, destination port)** to identify individual established connections.

This allows multiple clients to communicate with the same server IP address and port simultaneously, without their TCP connections being confused.




# The TCP Connection

The connection is not an end to end TDM or FDM connection, it is a logical one. It sits at the end systems. 

It is point to point, a TCP connection can only exist between two hosts. No broadcasting. 
TCP provides full duplex service, data can simultaneously be send and received from another host at the same time.

Once a TCP connection is established, the client process passes a stream of data through
the socket (the door of the process). Once the data passes through the door, the data is in the hands of TCP running in the client. As shown in Figure 3.27, TCP directs this data to the connection’s send buffer, which is one of the buffers that is set aside during the initial three-way hand-shake. From time to time, TCP will grab chunks of data from the send buffer
and pass the data to the network layer.

![[Pasted image 20261125171442.png]]

*#MSS* -> Is the maximum size of the data that be stored on the data field of our later 4 segment
*MTU* -> Is the maximum size of the datagram for layer 3, so an IP packet's maximum size.

![[Pasted image 20261125172118.png]]

Same rules apply for [[UDP]] too.


# THE TCP SEGMENT STRUCTURE


![[Pasted image 20261125223051.png]]

When a file is sent, the data typically is separated into chunks of size #MSS, except for the last chunk which will often be less than MSS.

Source and destination ports with checksum are pretty self-explanatory.
 TCP segment header alsocontains the following fields:

- The 32-bit sequence number field and the 32-bit acknowledgment number field are used by the TCP sender and receiver in implementing a reli- able data transfer service, as discussed below.

- The 16-bit receive window field is used for flow control. We will see shortly that it is used to indicate the number of bytes that a receiver is willing to accept.

- The 4-bit header length field specifies the length of the TCP header in 32-bit words. The TCP header can be of variable length due to the TCP options field. (Typically, the options field is empty, so that the length of the typical TCP header is 20 bytes.)

- The optional and variable-length options field is used when a sender and receiver negotiate the maximum segment size (MSS) or as a window scaling factor for use in high-speed networks. A time-stamping option is also defined. See RFC 854 and RFC 1323 for additional details.

- The flag field contains 6 bits. The ACK bit is used to indicate that the value carried in the acknowledgment field is valid; that is, the segment contains an acknowledgment for a segment that has been successfully received. The RST, SYN, and FIN bits are used for connection setup and teardown, as we will discuss at the end of this section. The CWR and ECE bits are used in explicit congestion notification, as discussed in Section 3.7.2. Setting the PSH bit indicates that the receiver should pass the data to the upper layer immediately. Finally, the URG bit is used to indicate that there is data in this segment that the sending-side upper-layer entity has marked as “urgent.” The location of the last byte of this urgent data is indicated by the 16-bit urgent data pointer field. TCP must inform the receiving-side upper-layer entity when urgent data exists and pass it a pointer to the end of the urgent data. (In practice, the PSH, URG, and the urgent data pointer are not used. However, we mention these fields for completeness.)

## Sequence Numbers and Acknowledgment Numbers

For a data stream to be sent over TCP, each will be divided into MSS size before assigning them headers and making them segments. But first, if we number each *byte* in the stream, the SEQUENCE NUMBER simply represents which byte number it starts from. 

So, sequence number is assigned by taking the date stream itself into consideration ignoring the segments. 

![[Pasted image 20261125175125.png]]

As we see in the diagram above, the first segment has the sequence number 0, Assuming the MSS is 1000 bytes, the second segment will have 1000, and the last will have 499,000 as its sequence number.

-------

Recall that TCP is full-duplex, so that Host A may be receiving data from Host B while it sends data to Host B (as part of the same TCP connection). Each of the segments that arrive from Host B has a sequence number for the data flowing from B to A. The acknowledgment number that HostA puts in its segment is the sequence number of the next byte Host A is expecting from Host B. 

Example: Suppose that Host A has received all bytes numbered 0 through 535 from
B and suppose that it is about to send a segment to Host B. Host A is waiting
for byte 536 and all the subsequent bytes in Host B’s data stream. So Host A
puts 536 in the acknowledgment number field of the segment it sends to B.

(IMP) As another example, suppose that Host A has received one segment from
Host B containing bytes 0 through 535 and another segment containing bytes
900 through 1,000. For some reason Host A has not yet received bytes 536
through 899. In this example, Host A is still waiting for byte 536 (and beyond)
in order to re-create B’s data stream. Thus, A’s next segment to B will contain
536 in the acknowledgment number field. Because TCP only acknowledges
bytes up to the first missing byte in the stream, TCP is said to provide cumula-
tive acknowledgments.

This last example also brings up an important but subtle issue. Host A
received the third segment (bytes 900 through 1,000) before receiving the sec-
ond segment (bytes 536 through 899). Thus, the third segment arrived out of
order. The subtle issue is: What does a host do when it receives out-of-order
segments in a TCP connection? Interestingly, the TCP RFCs do not impose any
rules here and leave the decision up to the programmers implementing a TCP
implementation. There are basically two choices: either (1) the receiver imme-
diately discards out-of-order segments (which, as we discussed earlier, can
simplify receiver design), or (2) the receiver keeps the out-of-order bytes and
waits for the missing bytes to fill in the gaps. Clearly, the latter choice is more
efficient in terms of network bandwidth, and is the approach taken in practice.


### Estimating the Round-Trip Time

RTT is the time between when a segment is sent (Passes to the layer below) and an acknowledgement is received.
It's calculated as sample RTT denoted by SampleRTT. It's only calculated for one segment at a time(that is also unacknowledged), not for every transmitted segment.

Now, a variable EstimatedRTT is calculated to account for the varying nature of SampleRTT and is calculated as it's average after recieving every SampleRTT.

EstimatedRTT is a weighted average of the SampleRTT values.
As discussed in a homework problem at the end of this chapter, this weighted
average puts more weight on recent samples than on old samples. This is natu-
ral, as the more recent samples better reflect the current congestion in the
network. In statistics, such an average is called an exponential weighted
moving average (EWMA). The word “exponential” appears in EWMA because
the weight of a given SampleRTT decays exponentially fast as the updates
proceed. 

![[Pasted image 20261125181758.png]]

In addition to having an estimate of the RTT, it is also valuable to have a
measure of the variability of the RTT. [RFC 6298] defines the RTT variation,
DevRTT, as an estimate of how much SampleRTT typically deviates from
EstimatedRTT.

Note that DevRTT is an EWMA of the difference between SampleRTT
and EstimatedRTT. If the SampleRTT values have little fluctuation, then
DevRTT will be small; on the other hand, if there is a lot of fluctuation, DevRTT
will be large.

### Setting and Managing the Retransmission Timeout Interval

The timeout is used for re-transmitting segments that are considered lost. Simply by logic, the timeout should be equal or greater then equal to  EstimatedRTT, or unnecessary retransmissions would be sent. But the time-
out interval should not be too much larger than EstimatedRTT; otherwise,
when a segment is lost, TCP would not quickly retransmit the segment, lead-
ing to large data transfer delays. It is therefore desirable to set the timeout
equal to the EstimatedRTT plus some margin. The margin should be large
when there is a lot of fluctuation in the SampleRTT values; it should be small
when there is little fluctuation. The value of DevRTT should thus come into
play here. All of these considerations are taken into account in TCP’s method
for determining the retransmission timeout interval:

TimeoutInterval = EstimatedRTT + 4 · DevRTT

TCP also uses pipelining, allowing the sender to have multiple transmit-
ted but yet-to-be-acknowledged segments outstanding at any given time. We
saw earlier that pipelining can greatly improve a session’s throughput when
the ratio of the segment size to round-trip delay is small. The specific number
of outstanding, unacknowledged segments that a sender can have is deter-
mined by TCP’s flow-control and congestion-control mechanisms. TCP flow
control is discussed at the end of this section; TCP congestion control is dis-
cussed in Section 3.7. For the time being, we must simply be aware that the
TCP sender uses pipelining.
An initial TimeoutInterval value of 1 second is recommended [RFC
6298]. Also, when a timeout occurs, the value of TimeoutInterval is

doubled to avoid a premature timeout occurring for a subsequent segment that
will soon be acknowledged. However, as soon as a segment is received and
EstimatedRTT is updated, the TimeoutInterval is again computed using
the formula above.


# Flow Control

In the receiving side of a TCP connection, when data is received, it is kept in the receive buffers shown in figure below:

![[Pasted image 20261125171442.png]]

Now the application for which the segments were sent for may not immediately take the segments. It will process them whenever it feels like as it may be performing other tasks. And on top of that, it may be slow.

This leads to the possibility that the receive may overflow. To prevent that, flow control is applied.

Flow control hence matches rate at which the sender is sending segments to the rate at which the receiving application is reading.

We suppose throughout this section that the TCP implementation is such that the TCP receiver discards out-of-order segments.

Flow control is achieved by having the sender maintain a variable called *receive window*, which gives an idea to the sender about how much space is left in the receive buffer of the receiver.

Let us consider, Host A is sending a large file to Host B in a TCP connection. 

Define the following variables:

Host B allocates a receive buffer to this connection; denote its size by
RcvBuffer. 

• LastByteRead: the number of the last byte in the data stream read from
the buffer by the application process in B

• LastByteRcvd: the number of the last byte in the data stream that has
arrived from the network and has been placed in the receive buffer at B

For Host B's receive buffer to not overflow, the data that it has received and not read should be equal or less than the size of the receive buffer allocate for this connection. 

So , we must have

LastByteRcvd – LastByteRead ≤ RcvBuffer

![[Pasted image 20261125222723.png]]

The receive window, denoted rwnd is set to the amount of spare room in
the buffer:
rwnd = RcvBuffer – \[LastByteRcvd – LastByteRead]

Since, the spare window is changing the variable rwnd is dynamic. The receiving side sends the current rwnd to the sender in the Receive window segment of the TCP header.

Initially, Host B sets rwnd = RcvBuffer. Note that to pull this off, Host B must keep track of several connection-specific variables.

Host A in turn keeps track of two variables, LastByteSent and
LastByteAcked, which have obvious meanings. Note that the difference
between these two variables, LastByteSent – LastByteAcked, is the
amount of unacknowledged data that A has sent into the connection. By keep-
ing the amount of unacknowledged data less than the value of rwnd, Host A
is assured that it is not overflowing the receive buffer at Host B. Thus, Host
A makes sure throughout the connection’s life that

LastByteSent – LastByteAcked ≤ rwnd

There is one minor technical problem with this scheme. To see this, suppose Host B’s receive buffer becomes full so that rwnd = 0. After advertising rwnd = 0 to Host A, also suppose that B has nothing to send to A. Now consider what happens. As the application process at B empties the buffer, TCP does not send new segments with new rwnd values to Host A; indeed, TCP sends a segment to Host A only if it has data to send or if it has an acknowledgment to send. Therefore, Host A is never informed that some space has opened up in Host B’s receive buffer—Host A is blocked and can transmit no more data! To solve this problem, the TCP specification requires Host A to continue to send segments with one data byte when B’s receive window is zero. These segments will be acknowledged by the receiver. Eventually the buffer will begin to empty and the acknowledgments will contain a nonzero rwnd value. 



## TCP Connection Management

![[Three way Handshake#^as-image,padding=27|692]]

![[Pasted image 20261125233712.png]]

One RTT is needed for this Three way Handshake.

A faster way exists:
### TCP Fast Open (TFO) 

**Purpose:** Reduce the delay before application data can be sent when a client reconnects to a server it has previously communicated with.

#### **1. First connection: Obtain a Fast Open cookie**

1. The client establishes a normal TCP connection and requests a Fast Open cookie by sending a SYN with an empty Fast Open cookie field.
    
2. The server generates a cookie and returns it in its SYN-ACK.
    
3. The client stores this cookie for future connections.
    

#### **2. Subsequent connection: Use Fast Open**

1. The client sends a SYN containing both the previously obtained cookie and application-layer data.
    
2. The server validates the cookie.
    
3. If valid, the server accepts the early data, acknowledges it and delivers it to the application.
    
4. The server may even send application-layer response data before the TCP handshake finishes.
    
5. The client sends its ACK, and any unacknowledged data is retransmitted if necessary.
    
6. The connection then continues normally.
    

The client can reuse the cookie for subsequent connections until the server expires it.

**Important clarification:** The three-way handshake is NOT eliminated. What is eliminated is the need to wait for the handshake to finish before sending application data. That's why it is called 0-RTT data.

Just because a client brings a cookie to a server, doesn’t mean the server has to eat
(accept) the cookie! so it might not always work


 Either of the two processes participating in a TCP connection can end
the connection. When a connection ends, the “resources” (that is, the buffers
and variables) in the hosts are deallocated. As an example, suppose the client
decides to close the connection, as shown in Figure 3.38. The client application
process issues a close command. This causes the client TCP to send a special
TCP segment to the server process. This special segment has a flag bit in the
segment’s header, the FIN bit (see Figure 3.28), set to 1. When the server
receives this segment, it sends the client an acknowledgment segment in
return. The server then sends its own shutdown segment, which has the FIN
bit set to 1. Finally, the client acknowledges the server’s shutdown segment. At
this point, all the resources in the two hosts are now deallocated.

![[Pasted image 20261125234656.png]]

-
![[Pasted image 20261125234751.png]]

--

![[Pasted image 20261125234816.png]]



# SYN Flood Attack and SYN Cookies

## 1. SYN Flood Attack (DoS)

**Normal TCP behavior:**

1. Client sends a SYN segment.
    
2. Server allocates and initializes connection resources (connection state and buffers).
    
3. Server responds with SYN-ACK.
    
4. Server waits for the client's final ACK.
    
5. If no ACK arrives, the server eventually terminates the half-open connection and reclaims the resources (often after a minute or more).
    

**Attack mechanism:**

- Attacker sends a large number of SYN segments.
    
- Does not complete the third step of the handshake (ACK).
    
- Server allocates resources for each half-open connection.
    
- These connections consume the server's limited resources.
    
- Eventually, resources become exhausted, preventing legitimate clients from establishing connections.
    

**Result:** Denial of Service (DoS).

## 2. SYN Cookies — Defense Against SYN Floods

**Core idea:** Avoid allocating and maintaining connection state when receiving an initial SYN. Instead, encode the necessary verification information into a specially generated initial sequence number called a SYN cookie.

### Step 1: Server receives SYN

- Server receives a SYN segment.
    
- Generates a special initial sequence number (SYN cookie) using a hash function.
    
- The calculation uses:
    
    - Source IP address
        
    - Destination IP address
        
    - Source port
        
    - Destination port
        
    - A secret value known only to the server.
        
- Server sends a SYN-ACK containing this cookie as its initial sequence number.
    
- **Important:** Server does not store the usual per-connection state for this half-open connection.
    

### Step 2: Server receives ACK

- A legitimate client responds with an ACK.
    
- Its acknowledgement number equals the server's initial sequence number (cookie) + 1.
    
- Server recalculates the expected cookie using the same connection information and its secret.
    
- It checks whether the received acknowledgement number matches the calculated cookie + 1.
    

### Step 3: Verification result

**If valid:**

- Server concludes that the ACK corresponds to a previously issued SYN cookie.
    
- Reconstructs the necessary connection state.
    
- Allocates resources and creates a fully established connection and socket.
    

**If no ACK arrives or verification fails:**

- No half-open connection state needs to be maintained for that original SYN.
    
- The attacker cannot exhaust the usual half-open connection resources merely by sending incomplete handshakes.
    

## 3. Key Takeaways

|Concept|Explanation|
|---|---|
|Half-open connection|TCP connection where the server has received SYN and sent SYN-ACK, but hasn't received the final ACK.|
|SYN flood|Overwhelms server resources by creating many half-open connections.|
|SYN cookie|Special sequence number generated using a secret and connection information.|
|Cookie verification|Server recalculates the cookie to validate the client's ACK without storing the original connection state.|
|Main defense|Delays per-connection resource allocation until the ACK has been validated.|

**Limitation:** SYN cookies mitigate resource exhaustion caused by half-open connections. They do not prevent attackers from overwhelming network bandwidth or consuming processing resources with excessive incoming traffic.

**Remember:** SYN cookies do not eliminate the TCP three-way handshake. They change how the server manages resources during that handshake.
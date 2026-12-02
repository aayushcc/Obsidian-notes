# Introduction

We refer any device that runs a link-layer (i.e., layer 2) protocol as a node. Nodes include hosts, routers, switches, and WiFi access points.
We will also refer to the communication channels that connect adjacent nodes along the communication path as links.

An analogy:
In order to gain further insight into the link layer and how it relates to the
network layer, let’s consider a transportation analogy. Consider a travel agent
who is planning a trip for a tourist traveling from Princeton, New Jersey, to
Lausanne, Switzerland. The travel agent decides that it is most convenient for
the tourist to take a limousine from Princeton to JFK airport, then a plane from
JFK airport to Geneva’s airport, and finally a train from Geneva’s airport to
Lausanne’s train station. Once the travel agent makes the three reservations, it
is the responsibility of the Princeton limousine company to get the tourist from
Princeton to JFK; it is the responsibility of the airline company to get the tourist
from JFK to Geneva; and it is the responsibility of the Swiss train service to get
the tourist from Geneva to Lausanne. Each of the three segments of the trip is
“direct” between two “adjacent” locations. Note that the three transportation
segments are managed by different companies and use entirely different trans-
portation modes (limousine, plane, and train). Although the transportation
modes are different, they each provide the basic service of moving passengers
from one location to an adjacent location. In this transportation analogy, the
tourist is a datagram, each transportation segment is a link, the transportation
mode is a link-layer protocol, and the travel agent is a routing protocol.


*Possible services that can be offered by a link-layer protocol include*:

- Framing: Almost all link-layer protocols encapsulate each network-layer datagram within a link-layer frame before transmission over the link. A frame consists of a data field, in which the network-layer datagram is inserted, and a number of header fields. The structure of the frame is specified by the link-layer protocol. 

- Link access: A medium access control (MAC) protocol specifies the rules by which a frame is transmitted onto the link. For point-to-point links that have a single sender at one end of the link and a single receiver at the other end of the link, the MAC protocol is simple (or nonexistent)—the sender can send a frame whenever the link is idle. The more interesting case is when multiple nodes share a single broadcast link—the so-called multiple access problem. Here, the MAC protocol serves to coordinate the frame transmissions of the many nodes.
- Reliable delevery: When a link-layer protocol provides reliable delivery ser- vice, it guarantees to move each network-layer datagram across the link without error. Recall that certain transport-layer protocols (such as TCP) also provide a reliable delivery service. Similar to a transport-layer reli- able delivery service, a link-layer reliable delivery service can be achieved with acknowledgments and retransmissions (see Section 3.4). A link-layer reliable delivery service is often used for links that are prone to high error rates, such as a wireless link, with the goal of correcting an error locally— on the link where the error occurs—rather than forcing an end-to-end retransmission of the data by a transport- or application-layer protocol. However, link-layer reliable delivery can be considered an unnecessary overhead for low bit-error links, including fiber, coax, and many twisted- pair copper links. For this reason, many wired link-layer protocols do not provide a reliable delivery service.
- Error detection and correction: The link-layer hardware in a receiving node can incorrectly decide that a bit in a frame is zero when it was transmit-ted as a one, and vice versa. Such bit errors are introduced by signal attenuation and electromagnetic noise. Because there is no need to for-ward a datagram that has an error, many link-layer protocols provide a mechanism to detect such bit errors. This is done by having the transmit-ting node include error-detection bits in the frame, and having the receiving node perform an error check. Recall from Chapters 3 and 4 that the internet’s transport layer and network layer also provide a limited form of error detection—the Internet checksum. Error detection in the link layer is usually more sophisticated and is implemented in hardware.Error correction is similar to error detection, except that a receiver not only detects when bit errors have occurred in the frame but also deter-mines exactly where in the frame the errors have occurred (and then corrects these errors)


### Where is link layer implemented

![[Pasted image 20261201133223.png]]


The Ethernet capabilities are either integrated into the motherboard chipset or implemented via a low-cost dedicated Ethernet chip. For the most part, the link layer is implemented on a chip called the network adapter, also sometimes known as a network interface controller (NIC). The network adapter implements many link layer services including framing, link access, error detection, and so on. Thus, much of a link-layer controller’s functionality is implemented in hardware. 

while most of the link layer is implemented in hardware, part of the link layer is implemented in software that runs on the host’s CPU. The software components of the link layer implement higher-level link-layer functionality such as assembling link-layer addressing information and activating the controller hardware. On the receiving side, link-layer software responds to controller interrupts (for example, due to the receipt of one or
more frames), handling error conditions and passing a datagram up to the network layer. Thus, the link layer is a combination of hardware and software—the **place in the protocol stack where software meets hardware.**


# Multiple access links and Protocols

There are two types of network links: point-to-point links and broadcast links. A point-to-point link consists of a single sender at one end of the link and a single receiver at the
other end of the link. Many link-layer protocols have been designed for point-to-point links; the point-to-point protocol (PPP) and high-level data link control (HDLC) are two such protocols. The second type of link, a broadcastlink, can have multiple sending and receiving nodes all connected to the same, single, shared broadcast channel. The term broadcast is used here because when any one node transmits a frame, the channel broadcasts the frame and each of the other nodes receives a copy. Ethernet and wireless LANs are examples of broadcast link-layer technologies.


In practice, hundreds or even thousands of nodes can directly communicate over a broadcast channel. Because all nodes are capable of transmitting frames, more than two nodes can transmit frames at the same time. When this happens, all of the nodes
receive multiple frames at the same time; that is, the transmitted frames collide
at all of the receivers. Typically, when there is a collision, none of the receiving
nodes can make any sense of any of the frames that were transmitted; in a
sense, the signals of the colliding frames become inextricably tangled together.
Thus, all the frames involved in the collision are lost, and the broadcast chan-
nel is wasted during the collision interval. Clearly, if many nodes want to
transmit frames frequently, many transmissions will result in collisions, and
much of the bandwidth of the broadcast channel will be wasted.
In order to ensure that the broadcast channel performs useful work when
multiple nodes are active, it is necessary to somehow coordinate the transmis-
sions of the active nodes. This coordination job is the responsibility of the **multiple access protocol.**

We can classify just about any multiple access protocol as belonging to one of three categories:
Channel partitioning protocols, Random access protocols, and Taking-turns
protocols. 


## Channel Partitioning Protocols

![[Pasted image 20261201140756.png]]

Another example is CDMA (Code Division Multiple access)
The frame in the above figure is a Time frame and not a link layer frame.


## Random Access Protocols

The second broad class of multiple access protocols are random access proto-
cols. In a random access protocol, a transmitting node always transmits at the
full rate of the channel, namely, R bps. When there is a collision, each node
involved in the collision repeatedly retransmits its frame (that is, packet) until
its frame gets through without a collision. But when a node experiences a colli-
sion, it doesn’t necessarily retransmit the frame right away. Instead it waits a
random delay before retransmitting the frame. Each node involved in a collision
chooses independent random delays. Because the random delays are indepen-
dently chosen, it is possible that one of the nodes will pick a delay that is
sufficiently less than the delays of the other colliding nodes and will therefore
be able to sneak its frame into the channel without a collision.

### Slotted ALOHA
### ALOHA
both skipped

### CSMA
In both slotted and pure ALOHA, a node’s decision to transmit is made inde-
pendently of the activity of the other nodes attached to the broadcast channel.
In particular, a node neither pays attention to whether another node happens to
be transmitting when it begins to transmit, nor stops transmitting if another
node begins to interfere with its transmission.

There are two important rules for polite human conversation:

• Listen before speaking. If someone else is speaking, wait until they are fin-
ished. In the networking world, this is called **carrier sensing**—a node lis-
tens to the channel before transmitting. If a frame from another node is
currently being transmitted into the channel, a node then waits until it
detects no transmissions for a short amount of time and then begins
transmission.
• If someone else begins talking at the same time, stop talking. In the networking
world, this is called **collision detection**—a transmitting node listens to the
channel while it is transmitting. If it detects that another node is transmit-
ting an interfering frame, it stops transmitting and waits a random amount
of time before repeating the sense-and-transmit-when-idle cycle.
These two rules are embodied in the family of carrier sense multiple
access (CSMA) and CSMA with collision detection (CSMA/CD) protocols

![[Pasted image 20261201142041.png]]

Above figure explains how even with carrier sensing, collisions can occur. B's transmission is slow enough that D starts transmitting as it senses no transmission as B's transmission hasn't reach D.

From Figure 6.12, it is evident that the end-to-end channel propagation delay
of a broadcast channel—the time it takes for a signal to propagate from one of
the nodes to another—will play a crucial role in determining its performance.
The longer this propagation delay, the larger the chance that a carrier-sensing
node is not yet able to sense a transmission that has already begun at another
node in the network.

### CSMA/CD

Basically CSMA with collision detection. In the above figure, there was no collision detection. 
Here, during transmission, if any node detects energy in the channel (meaning other node/s are transmitting), both colliding nodes stop the transmission and choose a random time to re-transmit their frames. 

## Taking Turns Protocol

- Polling protocol: A node acts as a controller and polls each node in a round robin fashion. If polled, a node transmits a set max number of bytes. The controller can sense the absence of transmission to poll the next node. It is centralized, if controller node fails, the whole network fails.
- Token-passing protocol: Any node only transmits frames if it has a special token. After transmitting a max bytes, it always passes to a fixed next node. If a node crashes or node fails to pass the token, the network fails.


# Switched Local Area Network

## MAC Adresses

Similar to IP addresses, tge interfaces have the link layer address, not the hosts. 

But a switch doesnt have a link layer address as opposed to routers which had IP addresses. 

MAC address is the most popular way to refer to link-layer address with physical address and LAN address as the less popular ones.

![[Pasted image 20261201144731.png]]

 For most LANs (including Ethernet and 802.11 wireless LANs), the MAC address is 6 bytes long, giving 2^48 possible MAC addresses. As shown in Figure 6.16, these 6-byte addresses
are typically expressed in hexadecimal notation, with each byte of the address
expressed as a pair of hexadecimal numbers. Although MAC addresses were
designed to be permanent, it is now possible to change an adapter’s MAC
address via software. For the rest of this section, however, we’ll assume that an
adapter’s MAC address is fixed.

MAC address doesn't change depending on where it is, it's fixed to the interface hardware itself. 



# TIRED WITH NETWORKING WILL COME BACK LATER
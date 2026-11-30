
# What's inside a Router

The router apparently does functions that extends layers below layer 3 

![[Pasted image 20261126210226.png]]

The different parts are:

- Input port: It performs the physical layer function of terminating an incoming physical link at a router; this is shown in the leftmost box of an input port and the rightmost box of an output port in Figure 4.4. An input port also performs link-layer functions needed to interoperate with the link layer at the other side of the incoming link; this is represented by the middle boxes in the input and output ports. A lookup function is performed at the input port; this will occur in the rightmost box of the input port. It is here that the forwarding table is consulted to determine the router output port to which an arriving packet will be forwarded via the switching fabric. Control packets (for example, packets carrying routing protocol information) are forwarded from an input port to the routing processor. 

- Switching fabric: The switching fabric connects the router’s input ports to its output ports. This switching fabric is completely contained within the router—a network inside of a network router!

- Output port: An output port stores packets received from the switching fabric and transmits these packets on the outgoing link by performing the necessary link-layer and physical-layer functions. When a link is bidirectional (that is, carries traffic in both directions), an output port will typically be paired with the input port for that link on the same line card(line card is basically a physical port).

-  Routing processor. The routing processor performs control-plane functions. In traditional routers, it executes the routing protocols, maintains routing tables and attached link state information, and computes the forwarding table for the router. In SDN routers, the routing processor is responsible for communicating with the remote controller in order to (among other activities) receive forwarding table entries computed by the remote controller, and install these entries in the router’s input ports. The routing processor also performs the network management functions.


**Basic idea of forwarding**:

- Destination-based forwarding: The output port is decided only based upon the packets destination.
- Generalized switching: Any number of factors my decide the output port or decide that the packet may not pass.

## Input port processing and Destination based forwarding


Each router input port handles the physical connection and Layer 2 communication for the particular link connected to it.

 **1. Line termination = Physical Layer (Layer 1)**

Imagine another router sends data to your router through an Ethernet cable.

The input port must:

- Receive electrical or optical signals.
    
- Recover the transmitted bits (0s and 1s).
    
- Handle the physical signalling requirements of that connection.


This is called **line termination**.

In simpler terms: it handles the physical incoming connection.

 **2. Link-layer processing = Layer 2**

Now the input port has received bits.

Those bits represent an Ethernet frame.

The input port's Layer 2 processing handles things such as:

- Identifying the Ethernet frame boundaries.
    
- Processing the Ethernet header.
    
- Checking the frame's integrity (FCS).
    
- Extracting the IP packet from the frame.


![[Pasted image 20261126215241.png]]


The lookup performed in the input port is central to the router’s operation—it is
here that the router uses the forwarding table to look up the output port to
which an arriving packet will be forwarded via the switching fabric. The for-
warding table is either computed and updated by the routing processor (using
a routing protocol to interact with the routing processors in other network
routers) or is received from a remote SDN controller. The forwarding table is
copied from the routing processor to the line cards over a separate bus (e.g., a
PCI bus) indicated by the dashed line from the routing processor to the input
line cards in Figure 4.4. With such a shadow copy at each line card, forwarding
decisions can be made locally, at each input port, without invoking the central-
ized routing processor on a per-packet basis and thus avoiding a centralized
processing bottleneck.

Let’s now consider the “simplest” case that the output port to which an
incoming packet is to be switched is based on the packet’s destination address.
In the case of 32-bit IP addresses, a brute-force implementation of the for-
warding table would have one entry for every possible destination address.
Since there are more than 4 billion possible addresses, this option is totally out
of the question.

As an example of how this issue of scale can be handled, let’s suppose that
our router has four links, numbered 0 through 3, and that packets are to be for-
warded to the link interfaces as follows


![[Pasted image 20261126223905.png]]

Whatever is common is taken as the prefix and the rest are don't care conditions. The second interval had to take extra bits into consideration while making the prefix because of the third interval. 3rd octate of the starting address also have same stuff in common, and the difference being shown later on: 001 instead of 000. So the 2nd prefix has 000 extra.

Example:
	11001000 00010111 00010110 10100001 -> first interface (0)
	11001000 00010111 00011000 10101010 -> prefix matches both 2nd and 3rd, however it matches with the second one more as it has 000 instead of something else/ so the answer is second. This is **longest prefix matching rule**.
that is, it finds the longest matching entry in the table and for-
wards the packet to the link interface associated with the longest prefix match.

Given the existence of a forwarding table, lookup is conceptually simple—
hardware logic just searches through the forwarding table looking for the longest
prefix match.

Once a packet’s output port has been determined via the lookup, the
packet can be sent into the switching fabric. In some designs, a packet may be
temporarily blocked from entering the switching fabric if packets from other
input ports are currently using the fabric. A blocked packet will be queued at
the input port and then scheduled to cross the fabric at a later point in time.

Although “lookup” is arguably the most important action in input port processing, many other actions must be taken: (1) physical- and link-layer processing must occur, as discussed previously; (2) the packet’s version number, checksum and time-to-live field must be checked and the latter two fields rewritten; and (3) counters used for network management (such as the number of IP datagrams received) must be updated

## Switching

SKIPPED, dont need it.


## Output Port Processing

![[Pasted image 20261127091729.png]]

### Queuing

Queuing can occur at both the input and output ports as shown in their diagrams. The location and extent of queueing (either at the input port queues or the out-put port queues) will depend on the traffic load, the relative speed of the switching fabric, and the line speed.
Since as these queues grow large, the router’s memory can eventually be exhausted and packet loss will occur when no memory is available to store arriving packets. Recall that in our earlier discussions, we said that packets were “lost within the network” or “dropped at a router.” It is here, at these queues within a router, where such packets are actually dropped and lost.


** HOL Blocking at input port**:
Head-of-the-line blocking may occur in an FCFS queuing if a packet does not have conflict or rivals for its output port, but the packet in front of it does. It simply is blocked because the packet in front of it is. 

Assumptions: (1) all link speeds are identical, (2) that one packet can be transferred from any one input port to a given output port in the same amount of time it takes for a packet to
be received on an input link, and (3) packets are moved from a given input queue to their desired output queue in an FCFS manner. 

![[Pasted image 20261127094250.png]]

**Output Port Queuing Skipped**

**Packet Scheduling skipped**


 # [[IP]]



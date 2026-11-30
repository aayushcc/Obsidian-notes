The primary role of the network layer is deceptively(a false way) simple—to move packets from a sending host to a receiving host. To do so, two important network-layer functions can be identified:


**Forwarding**: When a packet arrives at a router’s input link, the router must move the packet to the appropriate output link. Forwarding is but one function (albeit the most common and important one!) implemented in the data plane. In the more general case, a packet might also be blocked from exiting a router (for example, if the packet originated at a known malicious sending host, or if the packet were destined to a forbidden destination host), or might be duplicated and sent over multiple outgoing links.

**Routing**. The network layer must determine the route or path taken by packets as they flow from a sender to a receiver. The algorithms that calculate these paths are referred to as routing algorithms. A routing algorithm would determine, for example, the path along which packets flow from Host A to Host B. Routing is implemented in the control plane of the network layer.

Forwarding refers to the router-local action of transferring a packet from an input link interface to the appropriate output link interface. Forwarding takes place at very short timescales (typically a few nanoseconds), and thus is typically implemented in hardware. Routing refers to the network-wide process that determines the end-to-end paths that packets take from source to destination. Routing takes place on much longer timescales (typically seconds), and as we will see is often implemented in software.

![[Pasted image 20261126124812.png]]
This is the traditional approach.

![[Pasted image 20261126125912.png]]
This is the modern SDN(software-defined networking) approach.


## The network service model

The network service model defines the characteristics of end-to-end delivery of packets
between sending and receiving hosts.

Let’s now consider some possible services that the network layer could
provide. These services could include:

• Guaranteed delivery. This service guarantees that a packet sent by a source
host will eventually arrive at the destination host.

• Guaranteed delivery with bounded delay. This service not only guarantees
delivery of the packet, but delivery within a specified host-to-host delay
bound (for example, within 100 msec).

• In-order packet delivery. This service guarantees that packets arrive at the
destination in the order that they were sent.

• Guaranteed minimal bandwidth. This network-layer service emulates the
behavior of a transmission link of a specified bit rate (for example, 1 Mbps)
between sending and receiving hosts. As long as the sending host trans-
mits bits (as part of packets) at a rate below the specified bit rate, then all
packets are eventually delivered to the destination host.

• Security. The network layer could encrypt all datagrams at the source and
decrypt them at the destination, thereby providing confidentiality to all
transport-layer segments.

This is only a partial list of services that a network layer could provide—
there are countless variations possible.

The Internet’s network layer [[IP]] provides a single service, known as *best-
effort service*. With best-effort service, packets are neither guaranteed to be
received in the order in which they were sent, nor is their eventual delivery
even guaranteed. There is no guarantee on the end-to-end delay nor is there a
minimal bandwidth guarantee. It might appear that best-effort service is a
euphemism for no service at all—a network that delivered no packets to the des-
tination would satisfy the definition of best-effort delivery service! Other
network architectures have defined and implemented service models that go
beyond the Internet’s best-effort service. For example, the ATM network archi-
tecture \[Black 1995] provides for guaranteed in-order delay, bounded delay,
and guaranteed minimal bandwidth.

For the book I'm covering: 
- forwarding and routing are defined precisely
- forwarding and switching are used interchangeably
- other papers or authors use all three interchangeably


This layer is divided into 
- [[The Data plane]]
- [[The Control plane]]
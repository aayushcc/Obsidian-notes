The IP service model is a best-effort delivery service. This means that IP makes its “best effort” to deliver segments between communicating hosts, but it makes no guarantees. In particular, it does not guarantee segment delivery, it does not guarantee orderly delivery of segments, and it does not guarantee the integrity of the data in the segments. For these reasons, IP is said to be an unreliable service.


# IPV4

## Datagram format

![[Pasted image 20261127100903.png]]

- *Version*: Which version is this ip-datagram? v4 or v6? Different ip versions have different datagram format.
- *Header length*: For most of the cases, the ip-header will be 20bytes, unless the options field are used causing the header length to increase. Whatever it is will be specified here.
- *Type of service*: Used to distinguish different ip types as in FTP or real-time ip.
- *Datagram length*: Gives full datagram length in bytes.
- 2nd line: all are used for when ip is fragmented into smaller ips. We wont be studying it, also IPv6 does not allow fragmentation.
- *Time-to live*: The time-to-live (TTL) field is included to ensure that datagrams do not circulate forever (due to, for example, a long-lived routing loop) in the network. This field is decremented by one each time the datagram is processed by a router. If the TTL field reaches 0, a router must drop that datagram.
- *Upper layer protocol*: Represents which transport layer segment type is contained in the data field, to which the data portion of this IP datagram should be passed.
- *Header checksum*: Performs checksum of only the ip header. Aids in bit error detection.  Routers typically discard datagrams for which an error has been detected. Also every router recomputes checksum because the TTL changes and maybe the options field too.
- *Source and destination IP-address*: Self-explanatory. The destination ip is determined by host with a DNS loockup.
- *Options*: Not implemented in IPv6. Meant to be used rarely in IPv4.
- *Data*: Contains the actual upper layer segment.

## IPv4 Addressing

Any device/host communicates to other hosts through links. A router or a laptop uses links to send and receive IP packets. Now, what sits between a link and a device is an **interface**. Through an interface any device maintains a link.

An IP-address is associated with an interface rather than a host. So, a laptop could have an ethernet interface and a wifi-card interface, each with their own IP addresses. Same for a router with many interfaces.

IP address is basically a 32 bit number, where each 8 bits are separated by a dot written in decimal.

The address 193.32.216.9 in binary notation is

11000001 00100000 11011000 00001001

Each interface on every host and router in the global Internet must have an IP address that is globally unique (except for interfaces behind NATs). These addresses cannot be chosen in a willy-nilly manner, however. A portion of an interface’s IP address will be determined by the subnet to which it is connected.

![[Pasted image 20261127110052.png]]


The three hosts in the upper-left portion of Figure 4.18, and the router interface to which they are connected, all have an IP address of the form 223.1.1.xxx. That is, they all have the same leftmost 24 bits in their IP address. In IP terms, this network interconnecting three host interfaces and one router interface forms a **subnet**.

IP addressing assigns an address to this subnet: 223.1.1.0/24, where the /24 (“slash-24” ) notation, sometimes known as a subnet mask, indicates that the leftmost 24 bits of the 32-bit quantity define the subnet address. The 223.1.1.0/24 subnet thus consists of the three
host interfaces (223.1.1.1, 223.1.1.2, and 223.1.1.3) and one router interface 223.1.1.4 . Any additional hosts attached to the 223.1.1.0/24 subnet would be required to have an address of the form 223.1.1.xxx. There are two additional subnets shown in Figure 4.18.

![[Pasted image 20261127144734.png]]

![[Pasted image 20261127144808.png]]![[Pasted image 20261127144842.png]]


#### How addressing is handled in the global internet

##### **CIDR**: Classless Interdomain routing

Basically the same idea as subnetting. Any organization has their IP address in the form of a.b.c.d/x, where x is basically the prefix length. The x most significant bits is enough to represent the organization, so it's simply assigned that mush. The rest are used to address the hosts inside the organization (which can be direct or with further addressing).

##### **Classful addressing**

Same as CIDR, but the prefix length were restricted to few options: 8, 16 and 24 bits with them being assigned classes namely A, B ad C respectively. 
This system was used before CIDR, however it was too restrictive. 

The network capacity within a prefix or subnet depends on how small the prefix is because more bits will be given to the hosts for addressing so -> more hosts. But in Classful system, if an organization needed capacity between class A and B, they had no option but to use class A which might have wayyy more capacity than they needed. And the unused addresses cannot be used by other organizations.

### DHCP

**Dynamic Host Configuration Protocol**
A system administrator manually configures the IP addresses of the routers, typically with a networking tool. But for hosts, a DHCP server automatically assigns an available IP address for a specified duration of *lease time*.

DHCP is oftern referred to zeroconf or plug-n-play protocol.

In the simplest case, each subnet will have a DHCP server. If no server is present on the subnet, a DHCP relay agent (typically a router) that knows the address of a DHCP server
for that network is needed. 

![[Pasted image 20261127155217.png|699]]

--

![[Pasted image 20261127155554.png]]


- DHCP server discovery: A new arriving client sends a 'DHCP discover' message on UDP port 67(from 68). the DHCP client creates an IP datagram containing its DHCP discover message along with the broadcast destination IP address of 255.255.255.255 and a “this host” source IP address of 0.0.0.0.
- DHCP server offer(s): So the server replies with a DHCP offer message, which is again broadcast. Each server offer message contains the transaction ID of the received discover message, the proposed IP address for the client, the network mask, and an IP address lease time—the amount of time for which the IP address will be valid. If multiple DHCP servers are present in the subnet, the client has options to choose between them.
- DHCP request: The newly arriving client will choose from among one or more server offers and respond to its selected offer with a DHCP request message, echoing back the configuration parameters.
- DHCP ACK. The server responds to the DHCP request message with a DHCP ACK message, confirming the requested parameters.



## Network Address Translation (NAT)

![[Pasted image 20261130202302.png]]



A realm with private addresses refers to a network whose addresses only have meaning to devices within that network. Addresses like 192.168.1.1 are reused by many home networks, however they don't make sense outside of our home network.

In figure 4.25, we see that the packets going out to the internet has the source IP address of 138.76.29.7, same for the incoming traffic. That IP address is assigned to our router by the DHCP server of our ISPs. And, the internet sees our private network as a single device as opposed to a network of devices. 

The devices inside our network also have their IP addresses assigned by the DHCP server of the router. These IP are assigned and depend on the region for eg:*19.168.0.0/16*. 

To direct incoming traffic to the hosts the packets are assigned for, a NAT-enabled router uses a NAT translation table. Consider the example in Figure 4.25. Suppose a user sitting in a home network behind host 10.0.0.1 requests a Web page on some Web server (port 80) with IP address 128.119.40.186. The host 10.0.0.1 assigns the (arbitrary) source port number 3345 and sends the datagram into the LAN. The NAT router receives the datagram, generates a new source port number 5001 for the datagram, replaces the source IP address with its WAN-side IP address 138.76.29.7, and replaces the original source port number 3345 with the new source port number 5001. When generating a new source port number, the NAT router can select any source port number that is not currently in the NAT translation
table. 

 NAT in the router also adds an entry to its NAT translation table. The Web server, blissfully unaware that the arriving datagram containing the HTTP request has been manipulated by the NAT router, responds with a datagram whose destination address is the IP address of the NAT router, and whose destination port number is 5001. When this datagram
arrives at the NAT router, the router indexes the NAT translation table using the destination IP address and destination port number to obtain the appropriate IP address 10.0.0.1( ) and destination port number 3345( ) for the browser in the home network. The router then rewrites the datagram’s destination address and destination port number, and forwards the datagram into the home network.

ISPs also use NAT to assign private IP addresses to routers.



# IPv6

Why? IPv4 addressing space seemed to run out at some point in future and hence this was developed.

## IPv6 Datagram format

![[Pasted image 20261130204819.png]]


The format of the IPv6 datagram is shown in Figure 4.26. The most important
changes introduced in IPv6 are evident in the datagram format:

• Expanded addressing capabilities. IPv6 increases the size of the IP address
from 32 to 128 bits. This ensures that the world won’t run out of IP
addresses. Now, every grain of sand on the planet can be IP-addressable.
In addition to unicast and multicast addresses, IPv6 has introduced a new
type of address, called an anycast address, that allows a datagram to be
delivered to any one of a group of hosts. (This feature could be used, for
example, to send an HTTP GET to the nearest of a number of mirror sites
that contain a given document.)

• A streamlined byte40- header. As discussed below, a number of IPv4 fields
have been dropped or made optional. The resulting 40-byte fixed-length
header allows for faster processing of the IP datagram by a router. A new
encoding of options allows for more flexible options processing.
• Flow labeling. IPv6 has an elusive definition of a flow. RFC 2460 states that
this allows “labeling of packets belonging to particular flows for which
the sender requests special handling, such as a non-default quality of ser-
vice or real-time service.” For example, audio and video transmission
might likely be treated as a flow. On the other hand, the more traditional
applications, such as file transfer and e-mail, might not be treated as flows.
It is possible that the traffic carried by a high-priority user (for example,
someone paying for better service for their traffic) might also be treated as
a flow. What is clear, however, is that the designers of IPv6 foresaw the
eventual need to be able to differentiate among the flows, even if the exact
meaning of a flow had yet to be determined.

As noted above, a comparison of Figure 4.26 with Figure 4.17 reveals the
simpler, more streamlined structure of the IPv6 datagram. The following fields
are defined in IPv6:

• Version. This 4-bit field identifies the IP version number. Not surprisingly,
IPv6 carries a value of 6 in this field. Note that putting a 4 in this field
does not create a valid IPv4 datagram. (If it did, life would be a lot
simpler—see the discussion below regarding the transition from IPv4 to
IPv6.)

• Traffic class. The 8-bit traffic class field, like the TOS field in IPv4, can be
used to give priority to certain datagrams within a flow, or it can be used
to give priority to datagrams from certain applications (for example,
voice-over-IP) over datagrams from other applications (for example,
SMTP e-mail).

• Flow label. As discussed above, this 20-bit field is used to identify a flow of
datagrams.

• Payload length. This 16-bit value is treated as an unsigned integer giving
the number of bytes in the IPv6 datagram following the fixed-length,
40-byte datagram header.

• Next header. This field identifies the protocol to which the contents (data
field) of this datagram will be delivered (for example, to TCP or UDP).
The field uses the same values as the protocol field in the IPv4 header.

• Hop limit. The contents of this field are decremented by one by each router
that forwards the datagram. If the hop limit count reaches zero, a router
must discard that datagram.

• Source and destination addresses. The various formats of the IPv6 128-bit
address are described in RFC 4291.

• Data. This is the payload portion of the IPv6 datagram. When the data-
gram reaches its destination, the payload will be removed from the IP
datagram and passed on to the protocol specified in the next header field.


### Tunneling

![[Pasted image 20261130210154.png]]

Used for the reverse compatibility of IPv6 nodes with IPv4 routers in the middle.
The trick is to put the whole IPv6 datagram inside an IPv4 datagram, have the protocol number field as 41(indicating that it has an IPv6 packet in the data field). 

Since IPv6 devices can read IPv4 packets, it simply reads the protocol number field, then decapsulates and reads the packet normally.

# General Forwarding and SDN

Both types of forwarding can be described as match-plus-action. Here, the matching is more generalized as compared to just matching destinations. Actions also could mean more as compared to sending the packet to one or more output ports. 

Instead of just using destination to decide the switching, here a lot of stuffs can be done discussed later. But because forwarding decisions may be made using network-layer
and/or link-layer source and destination addresses, the forwarding devices
shown in Figure 4.28 are more accurately described as “**packet switches**” rather
than layer 3 “routers” or layer 2 “switches.”


![[Pasted image 20261130212535.png]]


In practice, generalized match-plus-action capabilities are implemented via a remote controller that computes, installs, and updates these tables.

for now we take OpenFlow1.0 as an example

Fields that can be matched are: 

![[Pasted image 20261130215544.png]]

and these are the actions:

Forwarding. An incoming packet may be forwarded to a particular physical output port, broadcast over all ports (except the port on which it arrived) or multicast over a selected set of ports. The packet may be encapsulated and sent to the remote controller for this device. That controller then may (or may not) take some action on that packet, including installing new flow table entries, and may return the packet to the device for forwarding under the updated set of flow table rules.

• Dropping. A flow table entry with no action indicates that a matched packet should be dropped.

• Modify-field. The values in 10 packet-header fields (all layer 2, 3, and 4 fields shown in Figure 4.29 except the IP Protocol field) may be re-written before the packet is forwarded to the chosen output port

Look at books page 132 for some examples..

## Middleboxes

Basically stuff that sits between or uses multiple layer functionalities to perform some specified task. Examples include, NAT, and firewalls. These guys violate the philosophy of clean separated network layer but now we see that these middleboxes are here to stay permanently and will be used more prominently as time goes on.


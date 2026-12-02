- Stands for Internet Control Message Protocol
- Used by devices to communicate network-related information and errors


For example, imagine your computer wants to check whether Google's server is reachable.

Your computer sends a message essentially saying:

"Hey, are you there? Can you send this message back to me?"

The destination responds by sending that message back.

This is what `ping` does.

![[Pasted image 20261106130329.png]]

So, there are different **types** of ICMP for different messages.
![[Pasted image 20261106130633.png]]


ICMP Packet format:
![[Pasted image 20261106131026.png]]

**Code (8-bit):** The next 8 bits are for the code field, which provides additional information/reasons about the error message and its type.
For example, if type == 3, code may specify why.

**Checksum (16-bit):** The last 16 bits are for the checksum field, which checks the number of bits in the complete message to ensure that all data is delivered correctly.

[[tcpdump]] can be used to access specific bytes of this protocol packet as the same for any packet/protocol type. It can be accessed using icmp[0], where 0 can be replaced for any byte of the packet.

example:
![[Pasted image 20261106132234.png]]


![[Pasted image 20261130224112.png|700]]

ping and traceroute are implemented using ICMP.
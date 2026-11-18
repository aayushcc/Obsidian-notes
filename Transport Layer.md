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
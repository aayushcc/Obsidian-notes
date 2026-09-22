- Physical Layer: The physical connection between devices. Deals with moduation, wires, interface cards, frequencies and optics.
- Data link Layer: It basically handles communication of data between two devices by framing the data stream into manageable chunks, handling the addressing(main is mac addressing, p2p and other types use different ways), from which device to which to send, and helping with the flow, and definitely with the error.
- Network Layer: The network layer is concerned with concepts such as routing, forwarding, and addressing. IP adressing is the most important example, each node looks at the destination, decides which path to forward the packet through by its own decision with using the routing table.
- Transport layer: IP only gets packets from one machine to another — it doesn't know which app the data belongs to, doesn't guarantee packets arrive in order, and doesn't guarantee they arrive at all. Every packet is treated independently, with no memory of what came before it.

	The transport layer fixes that at the endpoints (not inside the network):
	
	- **Ports** — so data reaches the right app, not just the right machine.
	- **Ordering & reliability (TCP)** — using sequence numbers and acknowledgments to detect loss, retransmit, and reassemble things in the right order.
	- **Flow & congestion control** — pacing data so a fast sender doesn't overwhelm a slow receiver or a congested network.
	- **UDP** — skips all that overhead for apps that want speed over guarantees (like live video or gaming).
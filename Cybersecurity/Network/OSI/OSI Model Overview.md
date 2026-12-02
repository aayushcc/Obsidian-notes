- **Physical Layer:** The physical connection between devices. Deals with modulation, wires, interface cards, frequencies and optics.
    
- **[[Data Link Layer]]:** It basically handles communication of data between two devices by framing the data stream into manageable chunks, handling the addressing (main is MAC addressing, P2P and other types use different ways), from which device to which to send, and helping with the flow, and definitely with the error.
    
- **[[Network Layer]]:** The network layer is concerned with concepts such as routing, forwarding, and addressing. IP addressing is the most important example, each node looks at the destination, decides which path to forward the packet through by its own decision with using the routing table.

A transport-layer protocol provides logical communication
between processes running on different hosts, a network-layer protocol pro-
vides logical- communication between hosts.

- **[[Transport Layer]]:** IP only gets packets from one machine to another — it doesn't know which app the data belongs to, doesn't guarantee packets arrive in order, and doesn't guarantee they arrive at all. Every packet is treated independently, with no memory of what came before it. The transport layer fixes that at the endpoints (not inside the network):
    
    - **[[Ports]]** — so data reaches the right app, not just the right machine.
    - **Ordering & reliability (TCP)** — using sequence numbers and acknowledgments to detect loss, retransmit, and reassemble things in the right order. Slower because it has overhead from computation.
    - **Flow & congestion control** — pacing data so a fast sender doesn't overwhelm a slow receiver or a congested network.
    - **UDP** — skips all that overhead for apps that want speed over guarantees (like live video or gaming). Fast but not 100% reliable to get all of the bits correctly.
    - TCP and UDP being two modes of this layer.
    
- **Session Layer:** About managing a single session of a download, video call or a user login. Doesn't really exist in the current TCP/IP model as its functions got absorbed into other layers.
    
- **Presentation Layer:** Standardize data into a common format both ends agree on — handling character encoding, data structure/syntax, compression, and encryption — so the applications on each end don't need to worry about how the other side represents data internally.
    
- **[[Application Layer]]:** The application layer is the only place that defines what the data actually is for — what action is being requested and what response means what AND the application itself. The application layer has two halves working together:
    
    1. **The protocol/semantics side ([[HTTP]]/[[HTTPS]])** — defines what's being asked for (GET, POST), what the outcome is (status codes), and how to interpret the payload (headers like Content-Type). HTTPS is a more secure version of HTTP.
    2. **The application/execution side (the browser itself)** — takes the actual payload once delivered and:
        - **Renders** HTML/CSS into a visual layout (the rendering engine — Blink, Gecko, etc.)
        - **Executes** JavaScript to make things interactive/dynamic (the JS engine — V8, SpiderMonkey, etc.)
        - Handles the "miscellaneous stuff" — things like the DOM (the in-memory structure the engine builds from HTML so JS can manipulate it), the browser's own UI (tabs, address bar), extensions, caching decisions, cookie storage, etc.

Each layer provides a service(defined transformation function) for the layer above it.

The real world implementation of the OSI model is the [[TCP_IP]] model.
Think of **Network Fundamentals & Models** as the "rules of the road" before you ever touch a Cisco router. Every exam question in this section is really asking: *what kind of network is this, who is talking to whom, and how is a message wrapped and carried?*

---

<img width="820" height="374" alt="images" src="https://github.com/user-attachments/assets/8a5a34aa-0446-4dee-8574-4b4c67ffc873" />


### 1. LAN, WAN, Internet & Client/Server vs. P2P

* **Scope:**
* **LAN (Local Area Network):** One building, home, or campus under local control; fast and private.
* **WAN (Wide Area Network):** Connects LANs across cities or countries using telecom/ISP links.
* **Internet:** The global "network of networks" connecting millions of public and private networks.


* **Roles:**
* **Client/Server:** Dedicated servers host resources (web pages, files, DNS); clients request them. Easy to manage and secure, though the server can become a bottleneck.
* **Peer-to-Peer (P2P):** Every device can act as both client and server (no central server). Simple to start, harder to secure or scale.



### 2. OSI vs. TCP/IP, Encapsulation & PDUs

* **Models:**
* **OSI (7 layers):** A teaching/reference blueprint (Application, Presentation, Session, Transport, Network, Data Link, Physical).
* **TCP/IP (4 layers):** The practical model the Internet actually runs on (Application, Transport, Internet, Network Access).


* **Encapsulation & De-encapsulation:** As data goes **down** the stack, each layer adds its own header (and sometimes trailer) like putting a letter in labeled envelopes. When it arrives, the receiving device strips those headers **up** the stack to read the payload.
* **PDUs (Protocol Data Units — names by layer):**
* **Data** (Application/upper layers) → **Segment** (TCP) or **Datagram** (UDP) at Transport → **Packet** at Network/Internet → **Frame** at Data Link → **Bits** at Physical.



---

<img width="576" height="532" alt="images (1)" src="https://github.com/user-attachments/assets/0f42300b-1bd9-40e4-bbc2-29e48fec4730" />


### 3. Unicast, Multicast, and Broadcast

* **Unicast (1-to-1):** One sender to one specific receiver (normal web browsing).
* **Multicast (1-to-group):** One sender to a subscribed group (live streams, routing protocol updates like OSPF).
* **Broadcast (1-to-all on the LAN):** One sender to every device in that broadcast domain (e.g., ARP requests; Ethernet broadcast MAC is `FF:FF:FF:FF:FF:FF`).

### 4. Media Types & Speed Terms

* **Physical media:**
* **Copper (UTP/STP/coax):** Cheap and common for LANs, but limited by distance, attenuation, and EMI/crosstalk.
* **Fiber optic:** Uses light pulses; long distance, high capacity, and immune to EMI, though costlier to terminate.
* **Wireless (RF):** Convenient and mobile, but shared airwaves mean interference, security, and range trade-offs.


* **Speed metrics (always shrinks from top to bottom):**
* **Bandwidth:** Theoretical max capacity of the link (e.g., 1 Gbps).
* **Throughput:** Actual transfer rate observed (lower due to congestion, TCP overhead, or hardware limits).
* **Goodput:** Usable application data delivered per second (excludes headers, retransmissions, and protocol chatter).



### Quick Exam Memory Check

* **Encapsulation trap:** Routers inspect/change **IP packets** (Layer 3) and rewrite **Ethernet frames** (Layer 2) at each hop; they don't need to unpack your web page.
* **Speed trap:** `Bandwidth >= Throughput >= Goodput`.

19-Dec-2026

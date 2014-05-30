The WONDER library assumes there won’t be a standard WebRTC signaling protocol to give developers the freedom to select (or invent) the protocol that better suits Web RTC Application needs and, at the same time, standardization tasks effort are minimized, shortening innovation to market timing. The WONDER library let developers focus on the App logic without concerning with server side infra-structure keeping the App independent of it. By using the WONDER library, App providers may decide on the best signaling solution to use, like an existing Cloud based signaling service, hosting the signaling infrastructure by deploying a solution provided by a vendor, or even to design and deploy a new signaling infra-structure to fulfill any specific App needs. After the initial deployment, WONDER enables App providers to change back-end signaling infrastructure e.g. for scalability or for new features needed purposes, with no change required on the App side. But above all, the WONDER library let different Service Providers seamless interoperate each other independently of the signaling back-end used by each service provider. Inter-domain interoperability is supported with minimum network resource spent by using triangle network topologies, where peers are controlled by the same server, instead of using the more conventional trapezoid network topology where each peer is controlled by its own server.

![Triangle Network Topology](https://github.com/hypercomm/wonder/raw/master/docs/images/Triangle%20Network%20Topology.png)

**Triangle Network Topology**

![Trapezoid Network Topology](https://github.com/hypercomm/wonder/raw/master/docs/images/Trapezoid%20Network%20Topology.png)

**Trapezoid Network Topology**

To achieve such compelling benefits, the WONDER library implements the novel [signaling on-the-fly](Signalling-on-the-fly) concept.
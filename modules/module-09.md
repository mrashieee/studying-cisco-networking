# IPv4 and Network Segmentation

## CIDR and Slash Notation

CIDR (Classless Inter-Domain Routing) is the system behind the
slash number. /24 means the first 24 bits are network - just count
the ones in the binary mask. 255.255.255.0 is three full octets of
ones, so 8 + 8 + 8 = /24. The number after the slash always answers
how many bits are network, the rest are host.

## IPv4 Types of Transmission

### Unicast

Unicast transmission refers to one device sending a message to one
device in one-to-one communications. It has a destination IP address
that is unicast which goes to a single recipient. A source IP address
can only be a unicast address, because the packet can only originate
from a single source. This is true whether the destination IP is a unicast,
broadcast, or multicast.

### Broadcast

Broadcast transmission refers to a device sending a message to all the
devices on a network in one-to-all communications. Broadcast packet
uses all ones (1s) in the host portion (192.25.5.255) or 32 one
(1) bits in the destination IP address (255.255.255.255). A broadcast
packet must be processed by all devices in the same broadcast domain,
it also identifies all hosts on the same network segment. Routers
don't forward broadcast, otherwise our packet would reach the whole
internet. There are two types of broadcast, directed names one network
(192.25.5.255 shouts at the 192.25.5.0/24 LAN), limited is
255.255.255.255 meaning my own LAN, used when the sender doesn't know
its network yet.

(Note: IPv6 doesn't use broadcast packets)

Broadcasts cost everyone: they use network resources and force every
host to stop and process them. So splitting one big LAN into smaller
networks will improve network performance by eliminating excessive
broadcast traffic.

### Multicast

Multicast transmission refers to a device sending a message to
selected devices that are subscribed to a multicast group. IPv4 has
reserved the 224.0.0.0 to 239.255.255.255 addresses as a multicast
range. Hosts that receive multicast packets are called multicast
clients. One group will have one address and all hosts in that group
will process the packets, they will also process packets sent to their
uniquely allocated address. Routing protocols use this. OSPF (Open
Shortest Path First) is one such protocol. It lets routers swap best
path info on the reserved address 224.0.0.5. Only OSPF devices listen
in, the rest ignore it.

(Note: some addresses in this range are taken by router protocols like
OSPF and EIGRP (Enhanced Interior Gateway Routing Protocol). The open
plots, especially 239.x.x.x, are free to make your own multicast
groups.)

## Types of IPv4 Addresses

### Public and Private IPv4 Addresses

Like different types of transmission of IPv4 packets, there are also
different types of IPv4 addresses. Not all IPv4 addresses can be used
to go out on the internet. There are many blocks of addresses called
private addresses that are used by most organizations to assign IPv4
addresses to their internal network.

Some addresses are used to route traffic globally between internet
service providers (ISPs) and your routers. However, as we said, we
can't use all the IPv4 addresses on the internet.

In the mid-1990s, with the introduction of the World Wide Web (WWW),
private IPv4 addresses were introduced because of the depletion of
IPv4 address space. Private IPv4 addresses are not unique and can be
used internally within any network.

**Note**: The long-term solution to IPv4 address depletion was IPv6.

| Network Address and Prefix | RFC 1918 Private Address Range |
|:---------------------------|:-------------------------------|
| 10.0.0.0/8                 | 10.0.0.0 - 10.255.255.255      |
| 172.16.0.0/12              | 172.16.0.0 - 172.31.255.255    |
| 192.168.0.0/16             | 192.168.0.0 - 192.168.255.255  |

**Note**: Private addresses are defined in RFC 1918 and sometimes
referred to as RFC 1918 address space.

### Routing to the Internet

#### Private IPv4 Addresses and Network Address Translation (NAT)

Most internal networks use private IPv4 addresses for addressing all
intranet devices including hosts and routers. However, private
addresses are not globally routable. So the packet's source address
must be translated to a public address before the packet is forwarded
to an ISP. NAT is usually performed by the edge router that joins the
inside network to the ISP (the course says "the ISP translates"; in
practice the customer-side edge router does the translation). Private
addresses get translated before anything routes outward.

### Special Use IPv4 Addresses

There are certain addresses such as the network and broadcast address,
that cannot be assigned to hosts. There are also special addresses
that can be assigned to hosts, but with restrictions on how those
hosts can interact within the network.

#### Loopback addresses

Loopback addresses (127.0.0.0/8 or 127.0.0.1 to 127.255.255.254) are
more commonly identified as only 127.0.0.1. These are special
addresses used by a host to direct traffic to itself. For example, the
`ping` command is commonly used to test connection to other hosts. But
you can also use the `ping` command to test if the IP configuration on
your own device with `ping 127.0.0.1`

(Side notes by rashieee: loopback is a test track with the network
removed. The lo interface lives in the kernel. ping 127.0.0.1 checks
the OS stack, running your own client and server on it checks your
code. Dev servers like localhost:3000 are just programs bound to
127.0.0.1. Bind 0.0.0.0 instead and the LAN can reach it too. And
127.0.0.1 on your phone means your phone, never your laptop.)

#### Link-Local addresses

Link-local (169.254.0.0/16, usable 169.254.0.1 to 169.254.255.254)
means self-assigned, also called APIPA (Automatic Private IP
Addressing) addresses. When a machine gets no answer from DHCP, it
picks one of these itself so the local wire still works. Same wire
only, never past a router. Two machines can talk peer-to-peer on
these, but nobody sets that up on purpose.

### Legacy Classful Addressing

Back in 1981 addresses were assigned using classful addressing defined
in RFC 790. The RFC divided the unicast ranges into specific classes
as follows:

- **Class A (0.0.0.0/8 to 127.0.0.0/8)**: Designed to support extremely
  large networks with more than 16 million host addresses. It used a
  fixed /8 prefix with the first octet to indicate the network address
  and the remaining three octets for host addresses.

- **Class B (128.0.0.0/16 to 191.255.0.0/16)**: Designed to support
  moderately large networks with approximately 65,000 host
  addresses. It used /16 prefix with first two octets to indicate the
  network address and the remaining two octets for host addresses.

- **Class C (192.0.0.0/24 to 223.255.255.0/24)**: Designed to support
  small networks with 254 hosts. It used a fixed /24 prefix with the
  first three octets to indicate the network address and the remaining
  octet for host addresses.

- **Class D (224.0.0.0 to 239.255.255.255)**: multicast address. (The
  course abbreviates the top end as 239.0.0.0.)

- **Class E (240.0.0.0 to 255.255.255.255)**: for experiments.
  (Unusable addresses; the course abbreviates the top end as
  255.0.0.0.)

Back then few computers were online, so fixed sizes worked. But Class
A alone swallowed half of all IPv4 space while most of it sat
unused. In the mid 1990s the web boom made that waste unbearable, so
classes got dropped for classless addressing, where you take only what
you can justify. CIDR is that system.

### Assignment of IP Addresses

#### Regional Internet Registries

Both IPv4 and IPv6 public addresses are managed by the Internet
Assigned Numbers Authority (IANA). The IANA manages and allocates
blocks of IP addresses to the Regional Internet Registries (RIRs), who
are responsible for allocating IP addresses to ISPs who provide IPv4
address blocks to organizations and smaller ISPs. Organizations can
also get their addresses directly from an RIR (subject to the policies
of that RIR).

RIRs:

- **AfriNIC (African Network Information Centre)**: Africa Region

- **APNIC (Asia Pacific Network Information Centre)**: Asia/Pacific
  Region

- **ARIN (American Registry for Internet Numbers)**: North
  America Region

- **LACNIC (Regional Latin-American and Caribbean IP Address
  Registry)**: Latin America and some Caribbean Islands

- **RIPE NCC (Réseaux IP Européens Network Coordination Centre)**:
  Europe, the Middle East, and Central Asia

## Network Segmentation

### Broadcast Domains and Segmentation

#### Routers Segment Broadcast Domains

In an Ethernet LAN, devices can use broadcasts and the Address
Resolution Protocol (ARP) to locate other devices. ARP sends Layer 2
(Data-Link Layer) broadcasts to a known IPv4 address on the local
network to discover the associated MAC address. A host typically
acquires its IPv4 address using the Dynamic Host Configuration
Protocol (DHCP) which sends broadcasts on the local network to locate
a DHCP server. Switches send broadcasts out all interfaces except the
one it was received on. Routers do not forward broadcasts. Therefore,
each router interface is a boundary between broadcast domains, and
broadcasts are only propagated within each domain.

#### Problems with Large Broadcast Domain

A problem with a large broadcast domain is that these hosts can
generate excessive broadcasts and negatively affect the network. This
results in slow network operations due to the significant amount of
traffic it can cause, and slow device operations because a device must
accept and process each broadcast packet.

#### Solution for Large Broadcast Domains

##### Communicating Between Networks

Solution for large broadcast domain problem is to reduce the size of
the network to create smaller broadcast domains in a process called
subnetting. We can divide huge network into two subnets by changing
network address. The prefix length will also change in this
process. That is the basis of subnetting: using host bits to create
additional subnets.

**Note**: The terms subnet and network are often used
interchangeably. Most networks are a subnet of some larger address
block.

### Reasons for Segmenting Networks

Subnetting reduces overall network traffic and improves network
performance. It also enables an administrator to implement security
policies such as which subnets are allowed or not allowed to
communicate together. Another reason is that it also reduces the
number of devices affected by abnormal broadcast traffic due to
misconfigurations, hardware/software problems, or malicious
intent. This also helps in easy troubleshooting.

Subnetting can be done in respective to:

- **Location**: Subnetting per floors of a building.  
- **Group or Function/Role**: Subnetting per group members or roles
  per their function.  
- **Device Type**: Subnetting per all hosts/servers/printers.  

Network administrators can create subnets using any other division
that makes sense for the network. Understanding how to subnet networks
is a fundamental skill that all network administrators must
develop. Various methods have been created to help understand this
process.

## Assessment Questions

1. Which statement describes one purpose of the subnet mask setting
   for a host?  
   Ans: It is used to determine to which network the host is
   connected.

2. What is one reason for subnetting an IP network?  
   Ans: To reduce the scope of broadcast flooding.

3. A message is sent to all hosts on a remote network. Which type of
   message is it?  
   Ans: Directed broadcast

4. A user is unable to access the company server from a computer. On
   issuing the ipconfig command, the user finds that the IP address of
   the computer is displayed as 169.254.0.2. What type of address is
   this?  
   Ans: Link-Local

5. Which network device can serve as a boundary to divide a layer 2
   broadcast domain?  
   Ans: Router

6. What are the roles of important organizations
   that create and maintain open standards?  
   Ans:  
	   - The Internet Assigned Numbers Authority (IANA) oversees and
         manages the allocation of IP addresses and domain names to
         preserve their uniqueness.  
	   - The Electronic Industries Alliance (EIA) maintains standards
         related to wiring and connectors to ensure cabling
         interoperability between different devices.  
	   - The Internet Engineering Task Force (IETF) maintains the
         technologies and protocols used on the internet, such as
         TCP/IP.  
	   - The Internet Society (ISOC) promotes the use of the internet
         around the world.  

7. Which address prefix range is reserved for IPv4 multicast?  
   Ans: 224.0.0.0 - 239.255.255.255

8. A host is transmitting a broadcast. Which host or hosts will
   receive it?  
   Ans: All hosts in the same network


# Dynamic Addressing with DHCP

## Static and Dynamic Addressing

### Static IPv4 Address Assignment

With static addressing, the network administrator manually sets the
network information on each host. This includes:

- **IP Address**: This identifies the host on the network.  
- **Subnet Mask**: This is used to identify the network on which the
  host is connected.  
- **Default Gateway**: This identifies the networking device that the
  host uses to access the internet or another remote network.  
- **DNS Server**: This resolves names, such as `example.com`, into IP
  addresses.  

Static addresses are typically used for printers, servers, and other
networking devices that need to be reachable at a known address.
Static configuration can also take time on each host. When using
static IPv4 addressing, keep an accurate list of which IPv4 address
belongs to which device. These are fixed assignments: they are not
handed out automatically, but they can be reused if a device is
removed from the network.  

### Dynamic IPv4 Address Assignment

Assigning IPv4 addresses to every new workstation is hard, so it is
done automatically using the Dynamic Host Configuration Protocol
(DHCP).  
DHCP automatically gives the host an IPv4 address, subnet mask, default
gateway, and DNS server addresses.  
Another benefit of DHCP is that an address is not permanently assigned
to a host but is only leased for a period of time. If the host is
powered down or leaves the network, the address is not returned
immediately; it becomes available again when the lease expires or the
client releases it. This is especially helpful for mobile users who
come and go on a network.  

**Course note**: The course says the address is returned when the host
is powered down or taken off the network. Technically, the server only
knows when the lease expires or the client releases it, so a host that
is powered off may keep its lease until then.  

## DHCP Servers

A DHCP server is the device or service that owns the pool of available
IPv4 addresses and leases them to clients. It can be:

- a home wireless router: it acts as a DHCP client on the WAN side
  (getting a public address from the ISP) and as a DHCP server on the
  LAN side (giving private addresses to internal hosts),
- a dedicated server in medium or large networks (for example, a Linux
  server running DHCP software),
- a router or other networking device running DHCP service.

The server is configured with a **pool** (also called a **scope**):
the range of addresses it is allowed to hand out. The pool must sit
inside the subnet, and addresses used by routers, printers, servers,
and other static devices should be excluded from it.  
The server also keeps the lease information: which address is leased
to which client and when the lease expires. In a home network, the
router usually acts as both the default gateway and the DHCP server.  
In a coffee shop or airport, the local DHCP server gives your laptop
an address before you can use the hotspot.  

### DHCPv4 Operation

The client starts by broadcasting a DHCP Discover message. This message
includes the client's MAC address, so the server knows who is asking.
The DHCP server answers with a DHCP Offer. The offer contains an IPv4
address the client can use, along with the subnet mask, default
gateway, DNS server, and lease time.  
The client then sends a DHCP Request to accept the offer. When the
server receives it, it sends back a DHCP ACK. This tells the client the
address is approved, and the server records the IP address next to the
client's MAC address in its lease table. The client applies the
settings only after the ACK arrives.

```text
Host (client)                        DHCP server  
     |                                    |  
     |--- Discover (broadcast) ---------->|  
     |    "Can I get an IP?"              |  
     |                                    |  
     |<-- Offer --------------------------|  
     |    "Use 192.168.1.100"             |  
     |                                    |  
     |--- Request (broadcast) ----------->|  
     |    "I accept 192.168.1.100"        |  
     |                                    |  
     |<-- ACK ----------------------------|  
     |    "Confirmed, it is yours"        |  
     |                                    |  
  Applies IP, mask, gateway, DNS  
```

Discover and Request are broadcast, so other DHCP servers on the same
LAN see them too. The Discover message also carries the client's MAC
address, and often a client identifier. Offer and ACK come back from
the server and may be broadcast or unicast depending on the client and
network.  

## Assessment Questions

1. Match each description with an appropriate DHCP message.  
   Ans:  
   
   | Category                                                                 | DHCP signal  |
   |:-------------------------------------------------------------------------|:-------------|
   | A client initiating a message<br> to find a DHCP server.                 | DHCPDISCOVER |
   | A DHCP server responding to the<br> initial request by a client.         | DHCPOFFER    |
   | The client accepting the IP<br> address provided by the DHCP<br> server. | DHCPREQUEST  |
   | The DHCP server confirming that<br> the address lease has been accepted. | DHCPACK      |
   
2. Which are the reasons generally make DHCP the preferred method of
   assigning IP addresses on hosts on large networks.  
   Ans: DHCP is generally the preferred method of assigning IP
   addresses to hosts on large networks because it reduces the burden
   on network support staff and virtually eliminates entry
   errors. However, DHCP itself does not discriminate between
   authorized and unauthorized devices and will assign configuration
   parameters to all requesting devices. DHCP servers are usually
   configured to assign addresses from a subnet range, so there is no
   guarantee that every device that needs an address will get one.  

3. Which message does an IPv4 host use to reply when it receives a
   DHCPOFFER message from a DHCP server?  
   Ans: DHCPREQUEST  
   (Note: in course it shows wrong, but i think it is a bug.)

4. What is the difference between a directed broadcast and a limited
   broadcast, and which one does DHCP Discover use?  
   Ans: A directed broadcast is sent to all hosts on a specific
   network. A limited broadcast is sent to **255.255.255.255** and
   stays inside the local broadcast domain. DHCP Discover uses a
   limited broadcast because the client has no IP address yet and does
   not know the IP addresses of any DHCP servers.  

5. Which type of packet is sent by DHCP server after receiving a DHCP
   Discover message?  
   Ans: DHCPOFFER  

6. What is the advantage of using DHCP to assign addresses to mobile
   devices?  
   Ans: Address leases are temporary, so an address can be reused by
   another device after the lease expires or the client releases it.  

7. Which type of server dynamically assigns an IP address to a host?  
   Ans: DHCP  

8. Which three statements describe a DHCP Discover message?  
   Ans:  
   - The message comes from a client seeking an IP address.  
   - All hosts receive the message but only a DHCP server replies.  
   - The destination IP address is 255.255.255.255.  

9. A host is attempting to lease an address through DHCP. What message
   is sent by the server to let the client know it is able to use the
   provided IP information?  
   Ans: DHCPACK

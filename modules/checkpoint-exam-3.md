# Checkpoint Exam 3 — Modules 8–11

1. When IPv4 is configured for a computer on a network, what does the
   subnet mask identify?  
   Ans: The part of the IP address that identifies the network.  
   (Note: IPv4 addresses have a network part and a host part. The mask
   shows which part is which.)

2. How many bits make up an IPv4 address?  
   Ans: 32 bits. (Note: written as four octets.)

3. True or False? Every device on a network needs an IP address to
   identify itself and communicate on the network.  
   Ans: True. (Note: the IP address uniquely identifies the device on
   the network.)

4. What is the purpose of the subnet mask in conjunction with an IP
   address?  
   Ans: To determine the subnet to which the host belongs.  
   (Note: the mask plus the IP address tells the device which subnet
   it belongs to.)

5. What are two reasons a network administrator might want to create
   subnets? (Choose two.)  
   Ans: Improves network performance and easier to implement security
   policies.  
   (Note: subnets reduce broadcast traffic. They do not reduce the
   number of routers or switches, and they do not simplify the design.)

6. A student is helping a friend with a home computer that can no
   longer access the Internet. Upon investigation, the student
   discovers that the computer has been assigned the IP address
   169.254.100.88. What could cause a computer to get such an IP
   address?  
   Ans: An unreachable DHCP server.  
   (Note: 169.254.0.0/16 is the APIPA range. The computer assigns
   itself an address there when it cannot get one from DHCP.)

7. What are the three ranges of IP addresses that are reserved for
   internal private use? (Choose three.)  
   Ans: 10.0.0.0/8, 172.16.0.0/12, and 192.168.0.0/16.  
   (Note: 10.0.0.0/8 starts with 10; 172.16.0.0/12 covers
   172.16.0.0 through 172.31.255.255; 192.168.0.0/16 starts with
   192.168.)

8. Match each description with an appropriate IP address.  
   Ans: A link-local address: 169.254.1.5.  
   An experimental address: 240.2.6.255.  
   A private address: 172.19.20.5.  
   A loopback address: 127.0.0.1.  
   (Note: link-local is 169.254.0.0/16; experimental is the Class E
   range; private is 172.16.0.0/12; loopback is 127.0.0.0/8.)

9. What is one factor increasing the adoption of IPv6 network
   addresses?  
   Ans: IoT adds millions of network-ready sensors that need IP
   addresses.  
   (Note: other factors are the growing internet population, limited
   IPv4 address space, and issues with NAT.)

10. How many binary bits exist within an IPv6 address?  
    Ans: 128 bits.  
    (Note: IPv4 uses 32 bits, so IPv6 increases the address length from
    32 to 128 bits.)

11. When the IETF began development of IPv6, what was the goal of
    implementing this technology?  
    Ans: To relieve IPv4 address depletion.  
    (Note: IPv6 is the successor to IPv4, with a 128-bit address space
    that provides far more addresses.)

12. Three methods allow IPv6 and IPv4 to co-exist. Match each method
    with its description.  
    Ans: Translation: IPv6 packets are converted into IPv4 packets, and
    vice versa.  
    Tunneling: the IPv6 packet is transported inside an IPv4 packet.  
    Dual-stack: the IPv4 packet and IPv6 packets coexist in the same
    network.

13. What is the valid most compressed format possible of the IPv6
    address 2001:0DB8:0000:AB00:0000:0000:0000:1234?  
    Ans: 2001:DB8:0:AB00::1234.  
    (Note: remove leading zeros in each hextet. Replace one contiguous
    run of all-zero hextets with a single `::`. Only one `::` is allowed
    in an address. Here, `0DB8` becomes `DB8`, `0000` becomes `0`, and
    `0000:0000:0000` becomes `::`.)

14. Which DHCPv4 message will a client send to accept an IPv4 address
    that is offered by a DHCP server?  
    Ans: Broadcast DHCPREQUEST.  
    (Note: it tells the chosen server to bind the address, and it tells
    the other DHCP servers that their offers are declined.)

15. Which statement is true about DHCP operation?  
    Ans: When a device that is configured to use DHCP boots, the client
    broadcasts a DHCPDISCOVER message to identify any available DHCP
    servers on the network.  
    (Note: the server replies with DHCPOFFER. The client sends another
    DHCPREQUEST to renew before the lease expires, not after.)

16. What is the destination IP address when an IPv4 host sends a
    DHCPDISCOVER message?  
    Ans: 255.255.255.255.  
    (Note: the client has no valid IPv4 address yet, so it uses a
    limited broadcast to make initial contact with a DHCP server.)

17. A DHCP-enabled client PC has just booted. During which two steps
    will the client PC use broadcast messages when communicating with
    a DHCP server? (Choose two.)  
    Ans: DHCPDISCOVER and DHCPREQUEST.  
    (Note: those are the two messages sent by the client. DHCPOFFER,
    DHCPACK, and DHCPNAK come from the server.)

18. Which two types of devices are typically assigned static IP
    addresses? (Choose two.)  
    Ans: Web servers and printers.  
    (Note: servers and peripherals need predictable addresses. End-user
    devices usually use DHCP, and hubs do not need an IPv4 address.)

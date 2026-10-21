# IPv6 Addressing Formats and Rules

## IPv4 Issues

### RIR IPv4 Exhaustion Dates

When IETF began its development of a successor to IPv4, they used this
opportunity to fix limitations of IPv4 and include enhancements. IPv6
has a larger 128-bit address space providing 340 undecillion (i.e.,
340 followed by 36 zeroes) possible addresses. However, IPv6 is more
than just larger addresses. One example is Internet Control Message
Protocol version 6 (ICMPv6), which includes address resolution and
address autoconfiguration not found in ICMP for IPv4 (ICMPv4).

- **APNIC (Asia-Pacific Network Information Centre)**: April 2011
- **RIPE NCC (Réseaux IP Européens Network Coordination Centre)**:
  September 2012
- **ARIN (American Registry for Internet Numbers)**: July 2015
- **LACNIC (Latin America and Caribbean Network Information Centre)**:
  June 2014
- **AfriNIC (African Network Information Centre)**: 2020

**Note**: ARIN's full depletion is often dated September 2015; the
course uses July 2015, when large requests stopped.

IPv4 only has about 4.3 billion addresses. Private addresses and NAT
stretched that out, but NAT breaks a lot of stuff. It messes up
peer-to-peer, adds latency, and apps hate dealing with it. So everyone
is moving to IPv6. Phone companies lead the way, most of their traffic
is IPv6 now. Big sites like YouTube, Facebook, and Netflix are there
too, and some companies run IPv6-only inside their own walls. Then
there are all the **Internet of Things (IoT)** devices that need internet
as well. The sensor-equipped, internet-ready devices of tomorrow will
include everything from automobiles and biomedical devices to household
appliances and natural ecosystems.

Because of the increasing internet population, the time has come to
begin the transition to IPv6.

### Coexistence of IPv4 and IPv6

As of now there is no specific date to move to IPv6, so IPv4 and IPv6
will coexist in the near future and the transition will take several
years. The IETF has created various protocols and tools to help
network administrators migrate their networks to IPv6. The techniques
can be divided into three categories:

- **Dual Stack**: running both protocols at once on the same
  device or network. Uses IPv6 first and IPv4 as the fallback
  option. It is how the world transitions without flag days, old and
  new coexist on every wire until IPv4 finally retires.

- **Tunneling**: It is a method of transporting an IPv6 packet over an
  IPv4 network. The IPv6 packet is encapsulated inside an IPv4 packet,
  similar to other types of data.

- **Translation**: NAT64 lets IPv6 devices talk to IPv4 devices
  by translating packets both ways, like home NAT but between
  protocols. Last resort after dual-stack and tunneling.

**Note**: Tunneling and translation are for transitioning to native
IPv6 and should only be used where needed. The goal should be native
IPv6 communications from source to destination.

## IPv6 Addressing

### Hexadecimal Number System

IPv6 addresses are represented using hexadecimal numbers. The base
sixteen number system uses the digits 0 to 9 and the letters A to F:

```
0 1 2 3 4 5 6 7 8 9  A  B  C  D  E  F  
                    10 11 12 13 14 15  
```

Groups of four hex digits form hextets, which let us represent these
massive addresses in a much more readable format.

## IPv6 Addressing Formats

### 16-bit Segments or Hextets

IPv6 addresses are much larger than IPv4 addresses. IPv6 addresses are
128 bits in length and written as a string of hexadecimal
values. Every four bits is represented by a single hexadecimal digit;
for a total of 32 hexadecimal digits. IPv6 addresses are not
case-sensitive and can be written in either lowercase or uppercase.

```
x   :x   :x   :x   :x   :x   :x   :x   
0000 0000 0000 0000 0000 0000 0000 0000  
 to : to : to : to : to : to : to : to  
ffff ffff ffff ffff ffff ffff ffff ffff  

4 hexadecimal digits = 16 binary digits
       0000  
        to  
       ffff  
	    ||  
		VV  
0000 0000 0000 0000  
 to   to   to   to  
1111 1111 1111 1111  
```

### Preferred Format

The previous figure also shows that the preferred format for writing
an IPv6 address is x:x:x:x:x:x:x:x, with each "x" consisting of four
hexadecimal digits. An octet is eight bits (IPv4 uses four of them). In
IPv6, a hextet is the unofficial term used to refer to a segment of 16
bits, or four hexadecimal digits. Each "x" is a single hextet which is
16 bits or four hexadecimal digits.

Preferred format means that you write IPv6 address using all 32
hexadecimal digits. It does not necessarily mean that it is the ideal
method for representing the IPv6 address. There are two rules that
help to reduce the number of digits needed to represent address.

IPv6 addresses in the preferred format:

```
2001:0db8:0000:1111:0000:0000:0000:0200
2001:0db8:0000:00a3:abcd:0000:0000:1234
2001:0db8:000a:0001:c012:9aff:fe9a:19ac
2001:0db8:aaaa:0001:0000:0000:0000:0000
fe80:0000:0000:0000:0123:4567:89ab:cdef
fe80:0000:0000:0000:0000:0000:0000:0001
fe80:0000:0000:0000:c012:9aff:fe9a:19ac
0000:0000:0000:0000:0000:0000:0000:0001
```

## IPv6 Formatting Rules

### Rule 1: Omit Leading Zeroes

Omitting any leading 0s in any hextet will help to reduce the notation
of IPv6 addresses. As in:

- 01ab can be represented as 1ab  
- 09f0 can be represented as 9f0  
- 0a00 can be represented as a00  
- 00a0 can be represented as a0  

**Note**: This rule only applies to leading 0s, NOT to trailing 0s,
otherwise the address would be ambiguous and hard to represent.

### Rule 2: Double Colon

Double colon (::) can replace any single, contiguous string of one or
more 16-bit hextets consisting of all zeroes. As in:

- 2001:db8:cafe:1:0:0:0:1 could be represented as 2001:db8:cafe:1::1  

The double colon (::) can only be used once within an address,
otherwise there would be more than one possible resulting address. If
an address has more than one contiguous string of all-0 hextets, best
practice is to use the double colon (::) on the longest string. If the
strings are equal, the first string should use the double colon (::).

Preferred: 2001:**0**db8:**000**0:1111:**000**0:**000**0:**000**0:**0**200
Compressed: 2001:db8:0:1111::200

Preferred: 2001:**0**db8:**000**0:**000**0:**000**8:**000**0:**000**0:**000**7
Compressed: 2001:db8::8:0:0:7

## Assessment Questions

1. What is an advantage of using IPv6?  
   Ans: More addresses for networks and hosts.

2. What was the reason for the creation and implementation of IPv6?  
   Ans: To relieve IPv4 address depletion

3. Which letter represents the hexadecimal value of the decimal number
   15?  
   Ans: f

4. A PC is configured with both an IPv4 and IPv6 address on the same
   network adapter. What IPv4 and IPv6 coexistence strategy is
   implemented on the PC?  
   Ans: Dual stack

5. What are two methods that can be used to shorten the IPv6 address
   notation?  
   Ans: Omit all leading zeros from all hextets in the address and use
   of double colon (::) to represent a string of all zero hextets.

6. Which network migration technique encapsulates IPv6 packets inside
   IPv4 packets to carry them over IPv4 network infrastructures?  
   Ans: Tunneling

7. What does a double colon (::) represent in an IPv6 address
   notation?  
   Ans: A continuous string of one or more hextets that contain only
   zeros.

8. IPv6 increases the IP address size from 32 bits to how many bits?  
   Ans: 128 bits

9. Which technology enables devices in an IPv6-only network to
   communicate with devices in an IPv4-only network?  
   Ans: NAT64 (It is called NAT 64 because it is NAT between IPv6 and
   IPv4)

10. Which two statements are correct about IPv4 and IPv6 addresses?  
	Ans: IPv6 addresses are represented by hexadecimal numbers and
    IPv4 addresses are 32 bits in length.

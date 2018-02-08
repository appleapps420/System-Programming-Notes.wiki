**Internet Domain Sockets**
Internet domain stream sockets are implemented on top of TCP. They provide a reliable, bidirectional, byte-stream communication channel. 
Internet domain datagram sockets are implemented on top of UDP. UDP sockets are similar to their UNIX domain counterparts, but note the following differences: 
􀁺 UNIX domain datagram sockets are reliable, but UDP sockets are not—datagrams may be lost, duplicated, or arrive in a different order from that in which they were sent.
􀁺 Sending on a UNIX domain datagram socket will block if the queue of data for the receiving socket is full. By contrast, with UDP, if the incoming datagram would overflow the receiver’s queue, then the datagram is silently dropped.

**Network Byte Order**
little endian and big endian..
architectures that store integers with the most significant byte first (i.e., at the lowest memory address) are termed big endian; those that store the least significant byte first are termed little endian.
The byte ordering used on a particular machine is called the host byte order.
Since port numbers and IP addresses must be transmitted between, and understood by, all hosts on a network, a standard ordering must be used. This ordering is called network byte order, and happens to be big endian.

```c
include <arpa/inet.h>
uint16_t htons(uint16_t host_uint16);
Returns host_uint16 converted to network byte order
uint32_t htonl(uint32_t host_uint32);
Returns host_uint32 converted to network byte order
uint16_t ntohs(uint16_t net_uint16);
Returns net_uint16 converted to host byte order
uint32_t ntohl(uint32_t net_uint32);
Returns net_uint32 converted to host byte order
```
**Data Representation**
The process of putting data into a standard format for transmission across a network is referred to as marshalling. Various marshalling standards exist, such as XDR (External Data Representation, described in RFC 1014), ASN.1-BER (Abstract Syntax
Notation 1, http://www.asn1.org/), CORBA, and XML.
However, a simpler approach than marshalling is often employed: encode all transmitted data in text form, with separate data items delimited by a designated character, typically a newline character. One advantage of this approach is that we
can use telnet to debug an application.


**Internet Socket Addresses**
IPv4 socket addresses: struct sockaddr_in An IPv4 socket address is stored in a sockaddr_in structure, defined in <netinet/in.h> as follows:
```c
struct in_addr { /* IPv4 4-byte address */
in_addr_t s_addr; /* Unsigned 32-bit integer */
};
struct sockaddr_in { /* IPv4 socket address */
sa_family_t sin_family; /* Address family (AF_INET) */
in_port_t sin_port; /* Port number */
struct in_addr sin_addr; /* IPv4 address */
unsigned char __pad[X]; /* Pad to size of 'sockaddr'
structure (16 bytes) */
};
```
**IPv6 socket addresses:**
 **struct sockaddr_in6 **
Like an IPv4 address, an IPv6 socket address includes an IP address plus a port number. The difference is that an IPv6 address is 128 bits instead of 32 bits. An IPv6 socket address is stored in a sockaddr_in6 structure, defined in <netinet/in.h> as follows:
```c
struct in6_addr { /* IPv6 address structure */
uint8_t s6_addr[16]; /* 16 bytes == 128 bits */
};

struct sockaddr_in6 { /* IPv6 socket address */
sa_family_t sin6_family; /* Address family (AF_INET6) */
in_port_t sin6_port; /* Port number */
uint32_t sin6_flowinfo; /* IPv6 flow information */
struct in6_addr sin6_addr; /* IPv6 address */
uint32_t sin6_scope_id; /* Scope ID (new in kernel 2.4) */
};
```
IPv6 has equivalents of the IPv4 wildcard and loopback addresses. However, their use is complicated by the fact that an IPv6 address is stored in an array (rather than using a scalar type). We use the IPv6 wildcard address (0::0) to illustrate this point. The constant IN6ADDR_ANY_INIT is defined for this address as follows:
```c
#define IN6ADDR_ANY_INIT { { 0,0,0,0,0,0,0,0,0,0,0,0,0,0,0,0 } }
```
```c
const struct in6_addr in6addr_any = IN6ADDR_ANY_INIT;
Thus, we can initialize an IPv6 socket address structure using the wildcard address as follows:
struct sockaddr_in6 addr;
memset(&addr, 0, sizeof(struct sockaddr_in6));
addr.sin6_family = AF_INET6;
addr.sin6_addr = in6addr_any;
addr.sin6_port = htons(SOME_PORT_NUM);
```
The corresponding constant and variable for the IPv6 loopback address (::1) are IN6ADDR_LOOPBACK_INIT and in6addr_loopback.


**The sockaddr_storage structure**
With the IPv6 sockets API, the new generic sockaddr_storage structure was introduced. This structure is defined to be large enough to hold any type of socket address (i.e., any type of socket address structure can be cast and stored in it). In particular, this structure allows us to transparently store either an IPv4 or an IPv6 socket address, thus removing IP version dependencies from our code. The sockaddr_storage structure is defined on Linux as follows:
```c
#define __ss_aligntype uint32_t /* On 32-bit architectures */
struct sockaddr_storage {
sa_family_t ss_family;
__ss_aligntype __ss_align; /* Force alignment */
char __ss_padding[SS_PADSIZE]; /* Pad to 128 bytes */
};
```

**An Internet Domain Sockets Library**
Many of the functions in this library have similar arguments:
􀁺 The host argument is a string containing either a hostname or a numeric address (in IPv4 dotted-decimal, or IPv6 hex-string notation). Alternatively, host can be specified as a NULL pointer to indicate that the loopback IP address is to be used.
􀁺 The service argument is either a service name or a port number specified as a decimal string.
􀁺 The type argument is a socket type, specified as either SOCK_STREAM or SOCK_DGRAM.

```c++
#ifndef INET_SOCKETS_H
#define INET_SOCKETS_H /* Prevent accidental double inclusion */
#include <sys/socket.h>
#include <netdb.h>
```
The inetConnect() function creates a socket with the given socket type, and connects it to the address specified by host and service. This function is designed for TCP or UDP clients that need to connect their socket to a server socket.
```c
int inetConnect(const char *host, const char *service, int type);
```

The inetListen() function creates a listening stream (SOCK_STREAM) socket bound to the wildcard IP address on the TCP port specified by service. This function is designed for use by TCP servers
```c
int inetListen(const char *service, int backlog, socklen_t *addrlen);
```
If addrlen is specified as a non-NULL pointer, then the location it points to is used to return the size of the socket address structure corresponding to the returned file descriptor. This value allows us to allocate a socket address buffer of the appropriate size to be passed to a later accept() call if we want to obtain the address of a connecting
client.

The inetBind() function creates a socket of the given type, bound to the wildcard IP address on the port specified by service and type. (The socket type indicates whether this is a TCP or UDP service.) This function is designed (primarily) for UDP servers and clients to create a socket bound to a specific address.
```c
int inetBind(const char *service, int type, socklen_t *addrlen);
```
As with inetListen(), inetBind() returns the length of the associated socket address structure for this socket in the location pointed to by addrlen. This is useful if we want to allocate a buffer to pass to recvfrom() in order to obtain the address of the socket sending a datagram. (Many of the steps required for inetListen() and inetBind() are the same, and these steps are implemented within the library by a single function, inetPassiveSocket().)

The inetAddressStr() function converts an Internet socket address to printable form.
```c
char *inetAddressStr(const struct sockaddr *addr, socklen_t addrlen, char *addrStr, int addrStrLen);
```





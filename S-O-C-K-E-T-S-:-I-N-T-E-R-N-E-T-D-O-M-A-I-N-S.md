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
**Overview of Host and Service Conversion Functions**
**The inet_pton() and inet_ntop() Functions **
The inet_pton() and inet_ntop() functions allow conversion of both IPv4 and IPv6 addresses between binary form and dotted-decimal or hex-string notation. The p in the names of these functions stands for “presentation,” and the n stands for
“network.” The presentation form is a human-readable string, such as the following:
```c
int inet_pton(int domain, const char *src_str, void *addrptr);
Returns 1 on successful conversion, 0 if src_str is not in
presentation format, or –1 on error
const char *inet_ntop(int domain, const void *addrptr, char *dst_str, size_t len);
Returns pointer to dst_str on success, or NULL on error
```

􀁺 204.152.189.116 (IPv4 dotted-decimal address);
􀁺 ::1 (an IPv6 colon-separated hexadecimal address); or
􀁺 ::FFFF:204.152.189.116 (an IPv4-mapped IPv6 address).
The inet_pton() function converts the presentation string contained in src_str into a binary IP address in network byte order. The domain argument should be specified as either AF_INET or AF_INET6. The converted address is placed in the structure pointed to by addrptr, which should point to either an in_addr or an in6_addr structure, according to the value specified in domain.
```c
#define INET_ADDRSTRLEN 16 /* Maximum IPv4 dotted-decimal string */
#define INET6_ADDRSTRLEN 46 /* Maximum IPv6 hexadecimal string */
```
**CLIENT SERVER PROGRAM**
The client and server both employ the header file shown in Listing 59-2. This header file defines the server’s port number and the maximum size of messages that the client and server can exchange.
Listing 59-2: Header file used by i6d_ucase_sv.c and i6d_ucase_cl.c
```c
–––––––––––––––––––––––––––––––––––––––––––––––––––––– sockets/i6d_ucase.h
#include <netinet/in.h>
#include <arpa/inet.h>
#include <sys/socket.h>
#include <ctype.h>
#include "tlpi_hdr.h"
#define BUF_SIZE 10 /* Maximum size of messages exchanged
between client and server */
#define PORT_NUM 50002 /* Server port number */
```
Listing 59-3: IPv6 case-conversion server using datagram sockets
–––––––––––––––––––––––––––––––––––––––––––––––––––– sockets/i6d_ucase_sv.c
```c
#include "i6d_ucase.h"
int
main(int argc, char *argv[])
{
	struct sockaddr_in6 svaddr, claddr;
	int sfd, j;
	ssize_t numBytes;
	socklen_t len;
	char buf[BUF_SIZE];
	char claddrStr[INET6_ADDRSTRLEN];
	sfd = socket(AF_INET6, SOCK_DGRAM, 0);
	if (sfd == -1)
		errExit("socket");
	memset(&svaddr, 0, sizeof(struct sockaddr_in6));
	svaddr.sin6_family = AF_INET6;
	svaddr.sin6_addr = in6addr_any; /* Wildcard address */
	svaddr.sin6_port = htons(PORT_NUM);
	if (bind(sfd, (struct sockaddr *) &svaddr,
		sizeof(struct sockaddr_in6)) == -1)
		errExit("bind");
	/* Receive messages, convert to uppercase, and return to client */
	for (;;) {
		len = sizeof(struct sockaddr_in6);
		numBytes = recvfrom(sfd, buf, BUF_SIZE, 0,
			(struct sockaddr *) &claddr, &len);
		if (numBytes == -1)
			errExit("recvfrom");
		if (inet_ntop(AF_INET6, &claddr.sin6_addr, claddrStr,
			INET6_ADDRSTRLEN) == NULL)
			printf("Couldn't convert client address to string\n");
		else
			printf("Server received %ld bytes from (%s, %u)\n",
				(long)numBytes, claddrStr, ntohs(claddr.sin6_port));
		for (j = 0; j < numBytes; j++)
			buf[j] = toupper((unsigned char)buf[j]);
		if (sendto(sfd, buf, numBytes, 0, (struct sockaddr *) &claddr, len) !=
			numBytes)
			fatal("sendto");
	}
}
```
```c
#include "i6d_ucase.h"
int
main(int argc, char *argv[])
{
struct sockaddr_in6 svaddr;
int sfd, j;
size_t msgLen;
ssize_t numBytes;
char resp[BUF_SIZE];
if (argc < 3 || strcmp(argv[1], "--help") == 0)
usageErr("%s host-address msg...\n", argv[0]);
sfd = socket(AF_INET6, SOCK_DGRAM, 0); /* Create client socket */
if (sfd == -1)
errExit("socket");
memset(&svaddr, 0, sizeof(struct sockaddr_in6));
svaddr.sin6_family = AF_INET6;
svaddr.sin6_port = htons(PORT_NUM);
if (inet_pton(AF_INET6, argv[1], &svaddr.sin6_addr) <= 0)
fatal("inet_pton failed for address '%s'", argv[1]);
/* Send messages to server; echo responses on stdout */
for (j = 2; j < argc; j++) {
msgLen = strlen(argv[j]);
if (sendto(sfd, argv[j], msgLen, 0, (struct sockaddr *) &svaddr,
sizeof(struct sockaddr_in6)) != msgLen)
fatal("sendto");
numBytes = recvfrom(sfd, resp, BUF_SIZE, 0, NULL, NULL);
if (numBytes == -1)
errExit("recvfrom");
printf("Response %d: %.*s\n", j - 1, (int) numBytes, resp);
}
exit(EXIT_SUCCESS);
}
```
**Protocol-Independent Host and Service Conversion**
```c
#include <sys/socket.h>
#include <netdb.h>
int getaddrinfo(const char *host, const char *service,
const struct addrinfo *hints, struct addrinfo **result);
struct addrinfo {
int ai_flags; /* Input flags (AI_* constants) */
int ai_family; /* Address family */
int ai_socktype; /* Type: SOCK_STREAM, SOCK_DGRAM */
int ai_protocol; /* Socket protocol */
size_t ai_addrlen; /* Size of structure pointed to by ai_addr */
char *ai_canonname; /* Canonical name of host */
struct sockaddr *ai_addr; /* Pointer to socket address structure */
struct addrinfo *ai_next; /* Next structure in linked list */
};
```
The service argument contains either a service name or a decimal port number. The hints argument points to an addrinfo structure that specifies further criteria for selecting the socket address structures returned via result.
**hints structure**
The hints.ai_family field selects the domain for the returned socket address structures. It may be specified as AF_INET or AF_INET6 (or some other AF_* constant, if the implementation supports it). If we are interested in getting back all types of socket address structures, we can specify the value AF_UNSPEC for this field. The hints.ai_socktype field specifies the type of socket for which the returned address structure is to be used. If we specify this field as SOCK_DGRAM, then a lookup is performed for the UDP service, and a corresponding socket address structure is returned via result. If we specify SOCK_STREAM, a lookup for the TCP service is performed. If hints.ai_socktype is specified as 0, any socket type is acceptable.

**Freeing result struture**
```c
#include <sys/socket.h>
#include <netdb.h>
void freeaddrinfo(struct addrinfo *result);
```
```c
#include <sys/socket.h>
#include <netdb.h>
int getnameinfo(const struct sockaddr *addr, socklen_t addrlen, char *host,
size_t hostlen, char *service, size_t servlen, int flags);
Returns 0 on success, or nonzero on error
The addr argument is a pointer to the socket address structure that is to be converted.
The length of that structure is given in addrlen. Typically, the values for addr
and addrlen are obtained from a call to accept(), recvfrom(), getsockname(), or
getpeername().
```
**Client-Server Example (Stream Sockets)**
Server program
The server program shown in Listing 59-6 performs the following steps:
􀁺 Initialize the server’s sequence number either to 1 or to the value supplied in
the optional command-line argument q.
1220 Chapter 59
􀁺 Ignore the SIGPIPE signal w. This prevents the server from receiving the SIGPIPE
signal if it tries to write to a socket whose peer has been closed; instead, the
write() fails with the error EPIPE.
􀁺 Call getaddrinfo() r to obtain a set of socket address structures for a TCP socket
that uses the port number PORT_NUM. (Instead of using a hard-coded port number,
we would more typically use a service name.) We specify the AI_PASSIVE flag e so
that the resulting socket will be bound to the wildcard address (Section 58.5). As
a result, if the server is run on a multihomed host, it can accept connection
requests sent to any of the host’s network addresses.
􀁺 Enter a loop that iterates through the socket address structures returned by the
previous step t. The loop terminates when the program finds an address structure
that can be used to successfully create and bind a socket u.
􀁺 Set the SO_REUSEADDR option for the socket created in the previous step y. We
defer discussion of this option until Section 61.10, where we note that a TCP
server should usually set this option on its listening socket.
􀁺 Mark the socket as a listening socket i.
􀁺 Commence an infinite for loop o that services clients iteratively (Chapter 60).
Each client’s request is serviced before the next client’s request is accepted. For
each client, the server performs the following steps:
– Accept a new connection a. The server passes non-NULL pointers for the
second and third arguments to accept(), in order to obtain the address of
the client. The server displays the client’s address (IP address plus port
number) on standard output s.
– Read the client’s message d, which consists of a newline-terminated string
specifying how many sequence numbers the client wants. The server converts
this string to an integer and stores it in the variable reqLen f.
– Send the current value of the sequence number (seqNum) back to the client,
encoding it as a newline-terminated string g. The client can assume
that it has been allocated all of the sequence numbers in the range seqNum
to (seqNum + reqLen – 1).
– Update the value of the server’s sequence number by adding reqLen toseqNum h.
```c
Listing 59-6: An iterative server that uses a stream socket to communicate with clients
–––––––––––––––––––––––––––––––––––––––––––––––––––– sockets/is_seqnum_sv.c
#define _BSD_SOURCE /* To get definitions of NI_MAXHOST and
NI_MAXSERV from <netdb.h> */
#include <netdb.h>
#include "is_seqnum.h"
#define BACKLOG 50
int
main(int argc, char *argv[])
{
uint32_t seqNum;
char reqLenStr[INT_LEN]; /* Length of requested sequence */
char seqNumStr[INT_LEN]; /* Start of granted sequence */
struct sockaddr_storage claddr;
int lfd, cfd, optval, reqLen;
socklen_t addrlen;
struct addrinfo hints;
struct addrinfo *result, *rp;
#define ADDRSTRLEN (NI_MAXHOST + NI_MAXSERV + 10)
char addrStr[ADDRSTRLEN];
char host[NI_MAXHOST];
char service[NI_MAXSERV];
if (argc > 1 && strcmp(argv[1], "--help") == 0)
usageErr("%s [init-seq-num]\n", argv[0]);
q seqNum = (argc > 1) ? getInt(argv[1], 0, "init-seq-num") : 0;
w if (signal(SIGPIPE, SIG_IGN) == SIG_ERR)
errExit("signal");
/* Call getaddrinfo() to obtain a list of addresses that
we can try binding to */
memset(&hints, 0, sizeof(struct addrinfo));
hints.ai_canonname = NULL;
hints.ai_addr = NULL;
hints.ai_next = NULL;
hints.ai_socktype = SOCK_STREAM;
hints.ai_family = AF_UNSPEC; /* Allows IPv4 or IPv6 */
e hints.ai_flags = AI_PASSIVE | AI_NUMERICSERV;
/* Wildcard IP address; service name is numeric */
r if (getaddrinfo(NULL, PORT_NUM, &hints, &result) != 0)
errExit("getaddrinfo");
/* Walk through returned list until we find an address structure
that can be used to successfully create and bind a socket */
optval = 1;
t for (rp = result; rp != NULL; rp = rp->ai_next) {
lfd = socket(rp->ai_family, rp->ai_socktype, rp->ai_protocol);
if (lfd == -1)
continue; /* On error, try next address */
1222 Chapter 59
y if (setsockopt(lfd, SOL_SOCKET, SO_REUSEADDR, &optval, sizeof(optval))
== -1)
errExit("setsockopt");
u if (bind(lfd, rp->ai_addr, rp->ai_addrlen) == 0)
break; /* Success */
/* bind() failed: close this socket and try next address */
close(lfd);
}
if (rp == NULL)
fatal("Could not bind socket to any address");
i if (listen(lfd, BACKLOG) == -1)
errExit("listen");
freeaddrinfo(result);
o for (;;) { /* Handle clients iteratively */
/* Accept a client connection, obtaining client's address */
addrlen = sizeof(struct sockaddr_storage);
a cfd = accept(lfd, (struct sockaddr *) &claddr, &addrlen);
if (cfd == -1) {
errMsg("accept");
continue;
}
s if (getnameinfo((struct sockaddr *) &claddr, addrlen,
host, NI_MAXHOST, service, NI_MAXSERV, 0) == 0)
snprintf(addrStr, ADDRSTRLEN, "(%s, %s)", host, service);
else
snprintf(addrStr, ADDRSTRLEN, "(?UNKNOWN?)");
printf("Connection from %s\n", addrStr);
/* Read client request, send sequence number back */
d if (readLine(cfd, reqLenStr, INT_LEN) <= 0) {
close(cfd);
continue; /* Failed read; skip request */
}
f reqLen = atoi(reqLenStr);
if (reqLen <= 0) { /* Watch for misbehaving clients */
close(cfd);
continue; /* Bad request; skip it */
}
g snprintf(seqNumStr, INT_LEN, "%d\n", seqNum);
if (write(cfd, &seqNumStr, strlen(seqNumStr)) != strlen(seqNumStr))
fprintf(stderr, "Error on write");
Sockets: Internet Domains 1223
h seqNum += reqLen; /* Update sequence number */
if (close(cfd) == -1) /* Close connection */
errMsg("close");
}
}
–––––––––––––––––––––––––––––––––––––––––––––––––––– sockets/is_seqnum_sv.c
```
Client program
The client program is shown in Listing 59-7. This program accepts two arguments. The
first argument, which is the name of the host on which the server is running, is
mandatory. The optional second argument is the length of the sequence desired by
the client. The default length is 1. The client performs the following steps:
􀁺 Call getaddrinfo() to obtain a set of socket address structures suitable for connecting to a TCP server bound to the specified host q. For the port number, the client specifies PORT_NUM.
􀁺 Enter a loop w that iterates through the socket address structures returned by the previous step, until the client finds one that can be used to successfully create e and connect r a socket to the server. Since the client has not bound its socket, the connect() call causes the kernel to assign an ephemeral port to the socket.
􀁺 Send an integer specifying the length of the client’s desired sequence t. This integer is sent as a newline-terminated string. 
􀁺 Read the sequence number sent back by the server (which is likewise a newlineterminated string) y and print it on standard output u. When we run the server and the client on the same host, we see the following:
```c
$ ./is_seqnum_sv &
[1] 4075
$ ./is_seqnum_cl localhost Client 1: requests 1 sequence number
Connection from (localhost, 33273) Server displays client address + port
Sequence number: 0 Client displays returned sequence number
$ ./is_seqnum_cl localhost 10 Client 2: requests 10 sequence numbers
Connection from (localhost, 33274)
Sequence number: 1
$ ./is_seqnum_cl localhost Client 3: requests 1 sequence number
Connection from (localhost, 33275)
Sequence number: 11
Next, we demonstrate the use of telnet for debugging this application:
$ telnet localhost 50000 Our server uses this port number
Empty line printed by telnet
Trying 127.0..0.1...
Connection from (localhost, 33276)
Connected to localhost.
Escape character is '^]'.
1 Enter length of requested sequence
12 telnet displays sequence number and
Connection closed by foreign host. detects that server closed connection
```
```c
Listing 59-7: A client that uses stream sockets
–––––––––––––––––––––––––––––––––––––––––––––––––––– sockets/is_seqnum_cl.c
#include <netdb.h>
#include "is_seqnum.h"
int
main(int argc, char *argv[])
{
char *reqLenStr; /* Requested length of sequence */
char seqNumStr[INT_LEN]; /* Start of granted sequence */
int cfd;
ssize_t numRead;
struct addrinfo hints;
struct addrinfo *result, *rp;
if (argc < 2 || strcmp(argv[1], "--help") == 0)
usageErr("%s server-host [sequence-len]\n", argv[0]);
/* Call getaddrinfo() to obtain a list of addresses that
we can try connecting to */
memset(&hints, 0, sizeof(struct addrinfo));
hints.ai_canonname = NULL;
hints.ai_addr = NULL;
hints.ai_next = NULL;
hints.ai_family = AF_UNSPEC; /* Allows IPv4 or IPv6 */
hints.ai_socktype = SOCK_STREAM;
hints.ai_flags = AI_NUMERICSERV;
q if (getaddrinfo(argv[1], PORT_NUM, &hints, &result) != 0)
errExit("getaddrinfo");
/* Walk through returned list until we find an address structure
that can be used to successfully connect a socket */
w for (rp = result; rp != NULL; rp = rp->ai_next) {
e cfd = socket(rp->ai_family, rp->ai_socktype, rp->ai_protocol);
if (cfd == -1)
continue; /* On error, try next address */
r if (connect(cfd, rp->ai_addr, rp->ai_addrlen) != -1)
break; /* Success */
Sockets: Internet Domains 1225
/* Connect failed: close this socket and try next address */
close(cfd);
}
if (rp == NULL)
fatal("Could not connect socket to any address");
freeaddrinfo(result);
/* Send requested sequence length, with terminating newline */
t reqLenStr = (argc > 2) ? argv[2] : "1";
if (write(cfd, reqLenStr, strlen(reqLenStr)) != strlen(reqLenStr))
fatal("Partial/failed write (reqLenStr)");
if (write(cfd, "\n", 1) != 1)
fatal("Partial/failed write (newline)");
/* Read and display sequence number returned by server */
y numRead = readLine(cfd, seqNumStr, INT_LEN);
if (numRead == -1)
errExit("readLine");
if (numRead == 0)
fatal("Unexpected EOF from server");
u printf("Sequence number: %s", seqNumStr); /* Includes '\n' */
exit(EXIT_SUCCESS); /* Closes 'cfd' */
}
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
**59.13 Obsolete APIs for Host and Service Conversions**
```c
The inet_aton() (“ASCII to network”) function converts the dotted-decimal string
pointed to by str into an IPv4 address in network byte order, which is returned in the
in_addr structure pointed to by addr.
#include <arpa/inet.h>
int inet_aton(const char *str, struct in_addr *addr);
```
```c
Given an in_addr structure (a 32-bit IPv4 address in network byte order), inet_ntoa()
returns a pointer to a (statically allocated) string containing the address in dotteddecimal
notation.
Because the string returned by inet_ntoa() is statically allocated, it is overwritten
by successive calls.
#include <arpa/inet.h>
char *inet_ntoa(struct in_addr addr);
Returns pointer to (statically allocated) dotted-decimal string version of addr
```
**The gethostbyname() and gethostbyaddr() Functions**
```c
#include <netdb.h>
extern int h_errno;
struct hostent *gethostbyname(const char *name);
struct hostent *gethostbyaddr(const char *addr, socklen_t len, int type);
Both return pointer to (statically allocated) hostent structure on success, or NULL on error
struct hostent {
char *h_name; /* Official (canonical) name of host */
char **h_aliases; /* NULL-terminated array of pointers
to alias strings */
int h_addrtype; /* Address type (AF_INET or AF_INET6) */
int h_length; /* Length (in bytes) of addresses pointed
to by h_addr_list (4 bytes for AF_INET,
16 bytes for AF_INET6) */
char **h_addr_list; /* NULL-terminated array of pointers to
host IP addresses (in_addr or in6_addr
structures) in network byte order */
};
#define h_addr h_addr_list[0]

**program to convert hostname to IP address
Listing 59-10: Using gethostbyname() to retrieve host information
––––––––––––––––––––––––––––––––––––––––––––––––– sockets/t_gethostbyname.c
#define _BSD_SOURCE /* To get hstrerror() declaration from <netdb.h> */
#include <netdb.h>
#include <netinet/in.h>
#include <arpa/inet.h>
#include "tlpi_hdr.h"
int
main(int argc, char *argv[])
{
struct hostent *h;
char **pp;
char str[INET6_ADDRSTRLEN];
for (argv++; *argv != NULL; argv++) {
h = gethostbyname(*argv);
if (h == NULL) {
fprintf(stderr, "gethostbyname() failed for '%s': %s\n",
*argv, hstrerror(h_errno));
continue;
}
printf("Canonical name: %s\n", h->h_name);
printf(" alias(es): ");
for (pp = h->h_aliases; *pp != NULL; pp++)
printf(" %s", *pp);
printf("\n");
#define _BSD_SOURCE /* Or _SVID_SOURCE or _GNU_SOURCE */
#include <netdb.h>
void herror(const char *str);
const char *hstrerror(int err);
Returns pointer to h_errno error string corresponding to err
1234 Chapter 59
printf(" address type: %s\n",
(h->h_addrtype == AF_INET) ? "AF_INET" :
(h->h_addrtype == AF_INET6) ? "AF_INET6" : "???");
if (h->h_addrtype == AF_INET || h->h_addrtype == AF_INET6) {
printf(" address(es): ");
for (pp = h->h_addr_list; *pp != NULL; pp++)
printf(" %s", inet_ntop(h->h_addrtype, *pp,
str, INET6_ADDRSTRLEN));
printf("\n");
}
}
exit(EXIT_SUCCESS);
}
```
**The getservbyname() and getservbyport() Functions**
```c 
#include <netdb.h>
struct servent *getservbyname(const char *name, const char *proto);
struct servent *getservbyport(int port, const char *proto);
struct servent {
char *s_name; /* Official service name */
char **s_aliases; /* Pointers to aliases (NULL-terminated) */
int s_port; /* Port number (in network byte order) */
char *s_proto; /* Protocol */
};

```






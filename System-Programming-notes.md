Welcome to the System-Programming-Notes wiki!

We now present a simple client-server application that uses stream sockets in the
UNIX domain. The client program (Listing 57-4) connects to the server, and uses
the connection to transfer data from its standard input to the server. The server
program (Listing 57-3) accepts client connections, and transfers all data sent on the
connection by the client to standard output. The server is a simple example of an
iterative server—a server that handles one client at a time before proceeding to the
next client. (We consider server design in more detail in Chapter 60.)
Listing 57-2 is the header file used by both of these programs.


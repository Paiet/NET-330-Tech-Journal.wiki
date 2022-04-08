## IPSEC and VPNs Overview
We use TLS to protect packets at layer 6
  - we're encrypting the data portion of the communication
    - protects against spoofed webservers
    - provides confidentiality
## IPsec (layer 3) protocol suite in 1995 by IETF
-   IPsec
        -   Open standard for building a secure tunnel
        -   Multiple modes/two main
            -   Transport Mode
              - encrypts payload but docent modify IP header
            -   Tunnel Mode
              - encrypts and encapsulates the packet, authenticates, adding new headers
        - security association (SA)
           - includes modes , algos for IPsec sessions
           - both sides need to negotiate to get it to work
        -   Excellent for interoperability
      - host-to-host
          - d
      - host-to-firewall/concentrator
          - d
      - firewall/concentrator 
          - d
## Has two main wire-level protocols
- AH
  - ah authentication header: integrity, and nonrepudiation 
  - authenticates but docent encrypt data
- ESP
  - encrypts data/payload


## AH and ESP 
- Header added to IP packet
- Includes:
  - Security Parameters Index 9SPI(: 32-bit identifier to tell recipient which IPsec "conversation" this packet belongs
  - Integrity Check Value (ICV): The output (Messages Digest) from a hash function (MD5 Sha-2...) performed on the IP packet to tell if the packet was modified in transit 

### Encapsulating Security Payload (ESP):
- Users agreed upon encryption algos and keys to encrypt the payload
  - Transport Mode encrypts layers 4-7 of the original packet
    - layer 3 header: sources and dest IP stay the same
  - Tunnel Mode encrypts layers 3-7 of the original packet
    - layer 3 header: the IP source and destination address will be that of the concentrators/routers IP by encapsulating it
- Authentication is optional
  - Uses Integrity Check Value (ICV) just like AH 

## OSI layers for VPN
-   Layer 5 - Session
    -   Responsible for setting up, managing, and tearing down\
        sessions between Presentation Layer entities
    -   Protocols at layer 5
        -   NetBIOS
        -   Network File System (NFS)
        -   Server Message Block (SMB)
-   Layer 6 - Presentation
    -   Presents data to the Application layer and is Responsible for data translation and code formatting
        -   Translation ensures that both sending and receiving nodes are able to read and understand the data being transferred
    -   Formatting
        -   Responsible for formatting the data in a way that is usable by the Application layer
            -   Compression/decompression
                -   JPEG
                -   MP3
                -   MPEG
                -   HTML*
                    -   HTML works on both layer 6 and 7
                    -   It recognizes the formatting at layer 6 and presents it using layer 7
            -   Encryption/decryption
                -   TLS/SSL
-   Layer 7 - Application
    -   Creates a way for computer applications to access and interface with a network (send and receive data)
    -   Programs that reside at layer 7
        -   SMTP
        -   FTP
        -   TELNET
        -   HTTP
        -   DNS

## Layers 3 and 4:
-   Layer 3 - Network
    -   Responsible for defining and connecting networks through logical addressing
        -   IP version 4
        -   IP version 6
    -   Data encapsulated at this level are called PACKETS
        -   Encapsulates data with layer 3 header for transmission by layer 3 devices
        -   *Fragmentation* is the process of breaking down data into packets small enough for transmission using layer\
            2 protocols
        -   Data packets are then reassembled after being received
    -   Internet Protocol addressing
        -   Defines networks and hosts on the network
    -   Routing/Routers
        -   Use layer 3 protocols for delivering data
            -   OSPF
            -   BGP
            -   MPLS
-   Layer 4 - Transport
    -   Responsible for end-to-end communications over a network
    -   Data at this layer is referred to as SEGMENTS
    -   Transport Control Protocol (TCP)
        -   Connection-oriented protocol
            -   Implements a 3-way handshake to verify a properly established connection before sending data
                -   SYN: Synchronization bit is set and sent to the destination host
                -   SYN/ACK: Both Synchronization and Acknowledgement bits are set and sent back to the source host
                -   ACK: Acknowledgement is sent to the destination host, and the connection is established
                -   DIAGRAM
            -   Flow Control
                -   Ensures data integrity
                -   Receiving host sets limit on how much data the sending host can transmit at one time as to avoid congestion and data loss
                -   Uses sequencing numbers and acknowledgments to check for errors in delivery and then correct them
            -   Windowing
                -   The amount of data that can be sent to the receiving host's buffer while processing already received data
    -   User Datagram Protocol
        -   Connectionless protocol
        -   Fast delivery
        -   Basically none of the features of TCP
IPSEC and VPNs
We use TLS to protect packets at layer 6
  - we're encrypting the data portion of the communication
    - protects against spoofed webservers
    - provides confidentiality
- IPSEC (layer 3) protocol suite in 1995 by IETF
-   IPSec
        -   Open standard for building a secure tunnel
        -   Multiple modes
            -   Transport Mode
            -   Tunnel Mode
        -   Excellent for interoperability
      - host-to-host
          - d
      - host-to-firewall/concentrator
          - d
      - firewall/concentrator 
          - d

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

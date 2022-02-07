## The Internet
#### College Board 
Internet, Word Wide Web, Local Area Network, HTTP, DNS, TCP, UDP, IP.   Discusses focuses on Letters and Jig Saw puzzles as analogy for Source, Destination, Packets.

#### Web browsers and servers use TCP/IP protocols to connect to the Internet. Common TCP/IP protocols are:

* HTTP - Hyper Text Transfer Protocol, HTTPS - Secure HTTP

    * HTTP takes care of the communication between a web server and the clients web browser. HTTP is used for sending **requests** from a web client to receive a **response** from the server.  Response could be HTML or JSON.

    * HTTPS takes care of secure communication between a web server and a web browser.  In our deployment process we used **certbot** to make HTTP communication secure all the time.

* TCP/IP - Transmission Control Protocol, Internet Protocol

    * TPC/IP messages are broken up into small independent "packets" and sent between computers via the Internet. 

    * IP is responsible for "routing" each packet to the correct destination.  When an IP packet is sent from a computer, it arrives at an IP router. The IP router is responsible for "routing" the packet to the correct destination, directly or via another router.

* Network Layer - The wireless and physical layers that move bits and bytes "11010001" across the internet.

![http](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/httpstack.png)


## Fault Tolerence
#### College Board
Know how to determine if vertex of graph has more than one connection.  Multiple connections, in reference to a computing device, could be  considered "Fault Tolerant".  Building "Fault Tolerant" systems makes the network or internet stronger.

* A Fault Tolerance clarification, with regards to College Board, is a Router is typically used to connect computers.   Fault tolerant "routing" on the internet is achieved by having multiple routes or routing paths between a computer and its destinations (server).   Networks become stronger because of many routes.  This illustration is very similar to the key components we have used in this class.

1. As we are at school, using an HTTP client we request a page via LAN or Campus Network.  This Network has a router and an ISP router that directs us to the public internet.
1. DNS is used to translate https://nighthawkcodinnsociety.com to an IP address.
1. This targets the Web Server, the request is directed through a router to the Server running Nginx, which intern directs request to Gunicorn application hosting the Flask Website.

![http](https://github.com/nighthawkcoders/nighthawk_csp/blob/master/static/assets/internetserver.png)

* The path the TCP/IP packet will follow might be different from other packets, for instance from the same HTTP communication. The routers in the network are responsible for the right addressing, depending on traffic volume, errors in the network, etc.  Since the Internet is Fault Tolerant, there are many paths to a destination, similar to Google Maps providing alternate paths when we travel.


<DNS Picture>
<Traceroute>


## Parallel and Distributed Computing

#### College Board
Single Core versus Multiple Cores allows allows parallel computing.  Using multiple Cores allows sequential job to be split up with minimum time being the length of longest job.  What is best time for 30 seconds, 50 seconds, 40 seconds jobs on a two core computer.


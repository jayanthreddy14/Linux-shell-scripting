# Networking Commands

1. **`ping google.com`** – Checks connectivity to a remote server.
2. **`ifconfig`** – Displays network interfaces (deprecated, use `ip`).
3. **`ip a`** – Shows IP addresses of network interfaces.
4. **`netstat -tulnp`** – Displays open network connections.
5. **`curl https://example.com`** – Fetches a webpage's content.
6. **`wget https://example.com/file.zip`** – Downloads a file from the internet.


The ping command sends small test packets to an address and reports whether each one came back:

ping -c 4 127.0.0.1

The -c 4 flag means send 4 packets and stop. Each line is one packet: its sequence number, its size, and how long the round trip took. The summary counts packets sent, packets received, and packet loss.

Every machine on a network needs an address, so packets know where to go. The most common kind is an IPv4 address. It is four numbers separated by dots, like 192.168.1.42. Each of the four numbers is between 0 and 255. Nothing else is a valid IPv4 address: 192.168.1.300 is invalid because 300 is over 255, and 10.1.2 is invalid because it has only three numbers.

Why 0 to 255
Under the surface an IPv4 address is 32 bits, split into four groups of 8 bits. Eight bits can hold a number from 0 to 255, and that is exactly the range each of the four parts can use. The dotted form exists only so humans can read it.


Private and public addresses
Lesson
In this lesson you will learn which IPv4 addresses are private, which are public, and how to tell them apart at a glance.

There are not enough IPv4 addresses for every device on Earth to own a unique one. The solution: some address ranges are marked private. Private addresses are free for anyone to use inside their own network, and they are never routed on the public internet. Public addresses are the rest: globally unique, and reachable from anywhere.

The three private ranges
Memorize these. You will see them every day:

10.0.0.0 to 10.255.255.255 - anything starting with 10.
172.16.0.0 to 172.31.255.255 - starts with 172., second number 16 through 31 only
192.168.0.0 to 192.168.255.255 - anything starting with 192.168.
The middle range is the tricky one. 172.20.1.1 is private, but 172.32.1.1 is public because 32 is outside 16 to 31. Likewise 192.169.5.5 is public: only 192.168. is private, not all of 192..


Many private devices, one public address
A home network shows how the two kinds work together. Every device gets a private address, and the router holds the single public address the whole home shares:

public 84.20.5.7

home network - private

laptop 192.168.1.10

phone 192.168.1.11

tv 192.168.1.12

router

internet

Millions of homes reuse 192.168.1.10 at the same time without conflict, because those addresses never appear on the internet.

Check your own machine: run the command from the earlier lesson and look at the eth0 address.

ip addr show eth0
---------------
The Python web server takes a --bind option that sets which address it listens on. Bound to loopback, it is invisible to the rest of the network:

bash


python3 -m http.server 8000 --bind 127.0.0.1 &
curl http://127.0.0.1:8000
text

<!DOCTYPE HTML>
<html lang="en">
<head>
<title>Directory listing for /</title>
...
The curl request works because it comes from the same machine. A request from any other machine would fail: the server is not listening on any address that the outside world can reach.

----------
IPv4 addresses are 32 bits, which allows about 4.3 billion addresses. The world has far more devices than that. Private ranges stretched the supply, but the real fix is IPv6: a newer address format with 128 bits. That is enough addresses to give every grain of sand on Earth billions of them. Shortage solved permanently.

What an IPv6 address looks like
IPv6 addresses use hexadecimal digits (0-9 and a-f) in eight groups separated by colons:

text

2001:0db8:0000:0000:0000:0000:0370:7334
Two shortening rules make them readable. Leading zeros in a group can be dropped, and one run of all-zero groups can be replaced with a double colon ::. The address above is usually written as:

text

2001:db8::370:7334
So the rule of thumb: dots mean IPv4, colons mean IPv6.

ping -c 4 ::1 > /root/answers/ipv6-ping.txt -> this will send 4 packets and saved to ping.txt

------------

What an interface is

An IP address does not float in the air. It is attached to a network interface: a connection point the operating system uses to send and receive packets. Think of a building. The building is the machine, and each door is an interface. Traffic can only enter or leave through a door, and each door has its own address posted on it.

Your machine has two interfaces you have already used without naming them:

lo is the loopback interface. It is an internal door that leads back inside the building. Packets to 127.0.0.1 and ::1 go through it and never leave the machine.
eth0 is the machine's connection to the outside network. Every packet you sent to the internet went through it.

Listing the doors
The ip command's link subcommand lists every interface, one numbered entry each:

bash

ip link
text

1: lo: <LOOPBACK,UP,LOWER_UP> mtu 65536 state UNKNOWN ...
2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP ...
Each entry names the interface and shows its state. UP means the interface is enabled and passing traffic. A DOWN interface is a closed door: its addresses stop answering. The loopback interface reports UNKNOWN instead of UP, which is normal for lo and nothing to worry about.

You have run this command before and picked out the address. Now read a full entry properly:

bash


ip addr show eth0
text

2: eth0: <BROADCAST,MULTICAST,UP,LOWER_UP> mtu 1500 state UP
    link/ether 06:a2:1f:44:9c:d1 brd ff:ff:ff:ff:ff:ff
    inet 172.16.0.2/24 brd 172.16.0.255 scope global eth0
    inet6 fe80::4a2:1fff:fe44:9cd1/64 scope link


The first line: name and state
2: is the interface's number, and eth0 is its name. The words in angle brackets are flags, and state UP is the one fact you check first: the interface is enabled and working.

The inet line: the IPv4 address
inet 172.16.0.2/24 is the interface's IPv4 address. The /24 after it is the prefix length. It describes how large the local network is, and the next topic is entirely about it. scope global means the address is meant for talking to other machines. On the lo entry you would see scope host instead: an address valid only inside this machine.

The other lines
link/ether shows the hardware (MAC) address of the network card, a lower-level address a later topic covers. The inet6 line is the interface's IPv6 address. One starting with fe80 is a link-local address that every IPv6 interface gives itself automatically.

One interface can also carry several inet lines at once, one per address. Machines hosting many services often answer on several addresses through a single interface.

Interfaces are not only hardware. Linux lets you create virtual interfaces with a command, and huge parts of modern infrastructure are built from them: container networking, VPNs, and bridges are all virtual interfaces underneath. The simplest type is the dummy interface. It connects to nothing. It is just a door that leads nowhere, but the machine treats it like any real interface: it can hold addresses, go up and down, and answer pings from its own machine.

The three commands
Create an interface with ip link add, naming it and giving its type:

bash


ip link add name test0 type dummy
Give it an address with ip addr add, writing the address with its prefix length:

bash


ip addr add 10.5.5.1/24 dev test0

New interfaces start in the DOWN state. Enable it with:

bash


ip link set test0 up
Now the machine answers on the new address:

bash


ping -c 2 10.5.5.1
text

64 bytes from 10.5.5.1: icmp_seq=1 ttl=64 time=0.028 ms
64 bytes from 10.5.5.1: icmp_seq=2 ttl=64 time=0.025 ms

To remove an interface, delete it with ip link del followed by the name. Deleting it removes its addresses with it.

CIDR notation replaces the mask with one number: how many bits, counted from the left, belong to the network part. The mask 255.255.255.0 is 24 one-bits, so it is written /24. That is exactly the number you saw after every address in ip addr output: 172.16.0.2/24 means address 172.16.0.2 with a 24-bit network part.

A bigger prefix means a smaller network. With prefix /p, there are 32 minus p host bits, so the network holds 2 to the power of (32 - p) addresses. Two of them are reserved (the next lessons explain which), so the usable host count is that power of two minus 2.

So a /24 holds 254 usable hosts, and a /16 holds 65,534.

Cloud work is full of these numbers. Every VPC, every subnet, every firewall rule is written in CIDR, and choosing /24 versus /26 decides how many servers fit in a subnet. A DevOps engineer reads /26 and thinks "62 hosts" without pausing.


The CIDR lesson said a /24 has 256 addresses but only 254 usable hosts. Here are the missing two. In every subnet, the first address and the last address are reserved.

The network address: the first one
The lowest address in the subnet, the one with all host bits set to zero, is the network address. It is the name of the subnet itself, not a machine. For 192.168.1.0/24 that is 192.168.1.0. You have been computing it since the netmask lesson: it is the "network part" answer. It appears in routing tables and firewall rules to mean "this whole subnet", so no host is allowed to use it.

The broadcast address: the last one
The highest address, with all host bits set to one, is the broadcast address. For 192.168.1.0/24 that is 192.168.1.255. A packet sent to it is delivered to every machine on the subnet at once. That is what broadcast means: one send, all receive. Machines use it for questions where the sender does not yet know who should answer, like "who on this network owns this address?". You will meet those messages in a later topic.

Everything in between is usable
So the usable hosts of 192.168.1.0/24 run from 192.168.1.1 (first usable) to 192.168.1.254 (last usable). The pattern holds for every prefix. For 10.7.0.0/16: network 10.7.0.0, broadcast 10.7.255.255, usable hosts 10.7.0.1 through 10.7.255.254. Note that 10.7.1.255 and 10.7.4.0 are perfectly usable hosts in a /16: only the very first and very last address of the whole subnet are reserved.

Asking before every packet would be slow, so the kernel keeps the answers in a cache called the neighbor table. The command ip neigh prints it:

bash


ip neigh
text

192.168.1.1 dev eth0 lladdr 52:54:00:aa:bb:cc REACHABLE


The arping command sends an ARP question for one IP and prints who answered:

bash


arping -c 2 192.168.1.1
text

ARPING 192.168.1.1
60 bytes from 52:54:00:aa:bb:cc (192.168.1.1): index=0 time=0.512 msec
When a machine can ping the internet but not its neighbor,

The four layers of TCP/IP
The model used on real networks has four layers. You have already met each one, you just did not have the names yet:

Link layer. Moves frames between cards on one local network. This is where MAC addresses and ARP live.
Internet layer. Moves packets between networks, hop by hop, to the right machine. This is where IP addresses, subnets, and routing live.
Transport layer. Delivers data to the right program on that machine, and can make delivery reliable. This is where TCP and ports live. You meet them properly in the next two topics.
Application layer. The actual conversation between programs: HTTP for web pages, DNS for name lookups, SSH for remote shells.
Notice the model was not invented first. People already had ethernet, IP, TCP, and applications. The four-layer model is simply named after what already existed, which is why it maps so cleanly onto real tools.

When you run curl against a website, curl writes a few lines of HTTP text, something like "GET / please". That text is the application layer's whole contribution. Everything after that is wrapping.

The transport layer takes the HTTP text and puts it inside a TCP segment, stamped with a port number so the far side knows which program it is for. The internet layer puts the TCP segment inside an IP packet, stamped with the source and destination IP addresses. The link layer puts the IP packet inside an ethernet frame, stamped with the MAC address of the next machine on the local network. Then the frame goes on the wire.

The far side unwraps in reverse
On the server the same thing happens upward. The network card receives the frame and strips the ethernet envelope. The IP code checks the destination address and strips the IP envelope. The TCP code reads the port number, strips its envelope, and hands the bytes to the program listening on that port. The web server finally sees exactly the HTTP text curl wrote. Four wraps down, four unwraps up, and neither program ever saw an envelope.


The mapping
ip link works at the link layer. It tells you whether the interface itself is up and what its MAC address is. If the card is down, nothing above it can work.
ping works at the internet layer. It asks one question: can IP packets travel to that machine and back? Ping says nothing about programs or ports, only about reachability.
ss works at the transport layer. It shows which programs are listening on which ports and which connections exist. You have not used it yet, it is the main tool of the next topic.
curl works at the application layer. It speaks real HTTP to a real server and shows you the actual answer, which is the only way to know the application itself is healthy.

One tool sits between layers: ip addr shows the IP addresses assigned to each interface, the meeting point of the link and internet layers.

The numbers to memorize
22 - ssh, remote shell access
25 - smtp, sending mail between servers
53 - dns, name lookups
80 - http, web traffic
443 - https, encrypted web traffic
3306 - mysql, a common database


In this lesson you will learn what a TCP connection is and why most network traffic is built on it.

So far you have talked about packets as single messages. But most services need more than single messages. A web page is thousands of packets, and they must all arrive, in the right order, with none missing. TCP is the transport protocol that makes this happen.

TCP works like a phone call, not like sending letters. Before any data moves, the two machines set up a connection: a two-way channel between one port on each side. Once the connection exists, either side can send a stream of bytes through it, and TCP promises two things about that stream: everything arrives, and it arrives in order. If a packet is lost on the way, TCP notices and resends it without either program knowing.

A connection is a pair of endpoints
One TCP connection is fully named by four numbers: source IP, source port, destination IP, destination port. That is why one server port can serve thousands of clients at once. Each client comes from a different IP and port pair, so every connection has its own unique name.

A tool to make raw connections
To experiment with TCP directly you need a tool simpler than curl, one that just opens a connection and does nothing else. That tool is nc (netcat). For now you need only two forms. This one connects to a port, like a client:

bash

nc <host> <port>
And this one listens on a port, like a server:

bash

nc -l <port>
Whatever you type on one side comes out on the other, one raw TCP connection with no protocol on top. Topic 10 covers nc fully. Here it is just our test instrument.

nc -l 9000 & -> will open a tcp connection

nc loclahost 9000 &

A connection cannot start with data. Before either side sends a byte, both must agree that a connection exists and that both directions work. TCP does this with an exchange of three small packets called the three-way handshake.

The client starts. It sends a packet with the SYN flag set, which means "I want to open a connection". The server, if a program is listening on that port, answers with SYN-ACK: "I accept, and I confirm I received your request". The client finishes with ACK: "confirmed, we are connected". Three packets, and the connection exists on both sides.

Why three and not two
Each side needs proof that both directions work. The SYN proves the client can reach the server. The SYN-ACK proves the server can reach the client. The final ACK proves the client received that answer. Only after all three does either side trust the channel enough to send data.

What each side sees
During the handshake the sockets move through states you can watch with ss. The server's listening socket sits in LISTEN. When the handshake completes, both ends show ESTAB. Those ESTAB lines you recorded in the last task were the direct result of a handshake that took a fraction of a millisecond.

The handshake is also where connections fail in the two most common ways. If nothing listens on the port, the server answers the SYN with a reset, and the client reports "connection refused" instantly. If the SYN gets no answer at all, the client waits and retries until it gives up. You will produce both failures on purpose later in this topic.

ss -tn -> shows active tcp connections

Every network tool you have used so far had a fixed job. curl is always a web client. nginx is always a web server. Netcat, the nc command, has no fixed job. It opens a raw TCP or UDP connection and moves bytes through it, in either direction, with no protocol on top. What those bytes mean is up to you.

The two modes
As a client, nc connects to a host and port. Whatever you type goes to the other side, and whatever the other side sends is printed on your screen:

bash

nc 127.0.0.1 9000
As a listener, the -l flag makes nc wait on a port for a client to connect. Once one does, the same rule applies in reverse: typed input goes out, received bytes are printed.

--------------

Every packet you have sent in this skill went to an IP address. Machines only understand numbers. But nobody types 93.184.215.14 into a browser, people type example.com. Something has to translate between the two, on every single request. That something is DNS, the Domain Name System.

DNS is a worldwide lookup service, like a phone book split across thousands of servers. You hand it a name, it hands you back the address registered for that name.

Every connection starts with a lookup
When you ran curl against example.com in the first topic, DNS had already done its job before the first TCP packet left. curl asked DNS for the address of example.com, got a number back, and only then opened the connection to that number. The name never travels in the TCP or IP headers. Only the address does.

This means DNS is a dependency of almost everything. If DNS is slow, every connection starts slow. If DNS gives a wrong answer, curl connects to the wrong machine and no amount of network debugging below it will explain why.

dig can send a query to any server you name, with the @ form before the name:

bash


dig @1.1.1.1 example.com
This ignores resolv.conf completely and asks the public resolver at 1.1.1.1 directly. The SERVER line at the bottom of the output confirms who answered.

Why would you ask two servers the same question? Because their answers can differ. A company resolver may hold internal names the public ones have never heard of. A misbehaving resolver may return stale or wrong answers. Comparing your configured resolver against a known public one is a standard move when resolution looks wrong: same answer means the name itself is the problem, different answers mean your resolver is.


for send get and post requests
mkdir -p /root/http
curl -s http://127.0.0.1:80/ > /root/http/get-response.txt
curl -s -d 'name=alice' http://127.0.0.1:9000/submit > /root/http/post-response.txt
cat /root/http/post-response.txt

Every response starts with a three digit status code. The first digit names the family, and the family alone tells you who to blame.

The four families
2xx success. The request worked.
3xx redirect. What you want is at another URL.
4xx client error. Your request was wrong.
5xx server error. Your request was fine, the server broke.
The dozen codes you will actually meet
200 OK, the normal success.
201 Created, success that made a new resource.
204 No Content, success with an empty body.
301 Moved Permanently, the URL changed for good.
302 Found, a temporary redirect.
304 Not Modified, your cached copy is still current.
400 Bad Request, the server could not parse your request.
401 Unauthorized, you did not prove who you are.
403 Forbidden, you are known but not allowed.
404 Not Found, that path does not exist.
500 Internal Server Error, the app crashed handling you.
502 Bad Gateway and 503 Service Unavailable, a proxy could not reach a healthy backend.

----------------

Everything you have sent with curl so far went across the network as readable text. The request line, the headers, the body, the response - all of it travels exactly as you typed it. If you send a password in a form over plain HTTP, the password crosses the internet as plain text.

Your traffic does not go straight to the server
A request from your machine to a server passes through many other machines: your wifi router, your internet provider's routers, and more routers between networks. You will count them yourself in the routing topic. Every one of those machines handles your packets, and with plain HTTP every one of them can read the full content. So can anyone else on the same wifi network running a packet capture tool.

Think of plain HTTP as a postcard. The mail still arrives, but every person who handles the postcard on the way can read the message. HTTPS puts the same message inside a sealed envelope.

What HTTPS changes
HTTPS is the same HTTP you already know, wrapped in a layer called TLS (Transport Layer Security). TLS does two jobs:

It encrypts the traffic, so machines on the path see only scrambled bytes. The request and response are unreadable to everyone except your machine and the server.
It proves the server's identity, so you know you are talking to the real server and not an attacker pretending to be it.
The port changes too. Plain HTTP uses port 80. HTTPS uses port 443. The URL scheme tells curl which one to use:

bash

curl https://example.com
text

<!doctype html>
<html>
...
The output looks the same as before. The difference is on the wire: this time the request and response crossed the internet encrypted, and curl checked the server's identity first.

Encryption alone is not enough. If an attacker sits between you and the server, they could encrypt traffic with you while pretending to be the server. You need proof that the machine on the other end really is example.com. That proof is the certificate.

What a certificate contains
A certificate is a small file the server sends you during the TLS setup. It contains:

the name of the site it is for (the subject, like example.com)
the server's public key, used to start the encryption
an expiry date - certificates are only valid for a limited time
a signature from a certificate authority
The certificate authority
Anyone can create a certificate file that says example.com. What makes a certificate trustworthy is who signed it. A certificate authority (CA) is a company whose job is to check that whoever requests a certificate for example.com really controls example.com, and then sign the certificate to vouch for it.

Your machine ships with a list of CAs it trusts. On this lab machine that list lives in the ca-certificates package. When a server presents its certificate, your machine checks the signature against that list. Signed by a known CA: trusted. Signed by nobody it knows: rejected with an error.

the chain of trust

signs

checked against

certificate authority

server certificate

trust store on your machine

A certificate works like a passport. The passport names you, but what makes it believable is the government stamp on it. Border control trusts the stamp, not your word. Your machine trusts the CA signature, not the name written in the certificate.


The TLS handshake
Lesson
In this lesson you will learn the four steps a client and server go through before any encrypted HTTP flows. This is called the TLS handshake.

When curl opens an https connection, it cannot just start sending encrypted data. Both sides first have to prove identity and agree on how to encrypt. That agreement is the handshake, and it happens at the start of every new TLS connection.

The four steps
This description is simplified on purpose. The real protocol has more messages, but these four steps are the mental model that matters:

Hello. The client says which TLS versions and ciphers it supports. The server picks one and answers.
Certificate. The server sends its certificate. The client checks the name and the CA signature against its trust store, exactly as the certificates lesson described.
Key agreement. Both sides use math on values they exchange to arrive at the same secret key. Anyone watching the exchange cannot compute that key.
Encrypted traffic. From here on, everything - the HTTP request, the response, all of it - is encrypted with the agreed key.

Where HTTP fits
Notice that HTTP appears only in step four. The GET line, the headers, the Host header, the body - none of it crosses the wire until the handshake is done. That is why a TLS problem always shows up before any HTTP output: if the certificate check in step two fails, curl stops right there and you never see a status code at all.

listen 443 ssl tells nginx to listen on port 443 and speak TLS on it. The ssl word matters: without it nginx would speak plain HTTP on 443 and every client would fail.
ssl_certificate points at the certificate file. This is what nginx sends to clients in handshake step two.
ssl_certificate_key points at the private key. nginx uses it during the key agreement. The key never leaves the server.

A reverse proxy is a server that receives requests from clients and passes them on to the real servers behind it. The client only ever sees one address - the proxy. The application servers, called backends, stay hidden behind it and never face clients directly.

hidden backends

app server 1

app server 2

app server 3

one public address

nginx reverse proxy

clients

Think of a restaurant. Customers only talk to the waiter. The kitchen may have one cook or ten, a cook may go on break or be replaced, and no customer notices, because the waiter is the single point of contact. The proxy is the waiter; the backends are the kitchen.

Why stacks are built this way
One machine running your application can only handle so much traffic, and when it dies, everything dies. Behind a proxy you can:

run several identical backends and spread requests across them, so load is shared,
take one backend down for a deploy while the others keep serving, so there is no downtime,
keep TLS certificates, logging, and access rules in one place instead of on every backend.
Clients keep one stable address through all of it.

here in config, we add the reverse proxy like to where this request should go

cat > /etc/nginx/conf.d/frontdoor.conf <<'EOF'
server {
    listen 8080;

    location / {
        proxy_pass http://127.0.0.1:8001;
    }
}
EOF
nginx -t
systemctl reload nginx

curl http://127.0.0.1:8080/
curl http://127.0.0.1:8001/


Upstreams and load balancing


With proxy_pass pointing at one address, nginx forwards but does not balance. To balance, you give the group of backends a name in an upstream block, then point proxy_pass at that name:

upstream app_servers {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002;
}

server {
    listen 8080;

    location / {
        proxy_pass http://app_servers;
    }
}

Round robin: taking turns
How does nginx choose a backend for each request? The default method is round robin: first request to the first server, second to the second, then back to the first, in a circle. Over time every backend receives about the same number of requests.

request 1, 3, 5

request 2, 4, 6

upstream app_servers

server 8001

server 8002

nginx

Round robin assumes equal machines. When one backend is bigger than the others, give it a weight:
upstream app_servers {
    server 127.0.0.1:8001;
    server 127.0.0.1:8002 weight=2;
}
Weight is a share of the turns. Here 8002 takes two turns for every one turn of 8001, so it receives about two thirds of the traffic. The default weight is 1.

This is the standard pattern for scaling a service: traffic grows, you add another identical backend, add one server line, reload nginx, done. Clients notice nothing - the address they call never changes.



In this lesson you will learn what nginx does when a backend in an upstream stops answering, and what clients experience while that happens.

Backends die. A deploy goes wrong, a process crashes, a machine reboots. The whole point of putting a load balancer in front is that one dead backend should not take the service down. Here is the mechanism that makes that true.

The first failed request
When nginx picks a backend and the connection fails - refused, or timed out - it does not return the error to the client. It tries the next server in the upstream, and the client simply gets a slightly slower successful answer. Most clients never notice a backend died.

Marking the backend as failed
nginx also remembers the failure. Two settings on each upstream server control this, and both have defaults:

max_fails (default 1): how many failures it takes before the server is considered down.
fail_timeout (default 10 seconds): how long the server is then skipped, and also the time window for counting the failures.
With the defaults, one failed connection removes a backend from the rotation for 10 seconds. All traffic flows to the remaining backends. After 10 seconds nginx lets a real request try the failed backend again: if it answers, it rejoins the rotation; if it fails, it sits out another 10 seconds.

What this looks like in practice
During a backend outage the healthy backends answer everything, and the nginx error log records lines like:

text

connect() failed (111: Connection refused) while connecting
to upstream, upstream: "http://127.0.0.1:8002/"
When every server in the upstream is marked down, there is nobody left to try, and clients receive 502 Bad Gateway from nginx - the proxy admitting it could not get an answer.

This behavior is why rolling deploys work: stop one backend, traffic shifts to the others within one failed connection, update it, start it, and nginx folds it back in on the next successful try. Nobody schedules downtime.


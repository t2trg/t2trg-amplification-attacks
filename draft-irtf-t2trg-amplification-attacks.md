---
title: "Amplification Attacks Using the Constrained Application Protocol (CoAP)"
abbrev: "CoAP Amplification Attacks"
category: info

docname: draft-irtf-t2trg-amplification-attacks-latest
submissiontype: IRTF  # also: "independent", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: "IRTF"
workgroup: "Thing-to-Thing"
keyword:
 - CoAP
 - amplification
 - denial of service
 - DDoS
 - Internet of Things
venue:
  group: "Thing-to-Thing"
  type: "Research Group"
  mail: "t2trg@irtf.org"
  arch: "https://mailarchive.ietf.org/arch/search/?email_list=t2trg"
  github: "t2trg/t2trg-amplification-attacks"
  latest: "https://t2trg.github.io/t2trg-amplification-attacks/draft-irtf-t2trg-amplification-attacks.html"

author:
- name: John Preuß Mattsson
  initials: J.
  surname: Preuß Mattsson
  org: Ericsson AB
  abbrev: Ericsson
  street: SE-164 80 Stockholm
  country: Sweden
  email: john.mattsson@ericsson.com
- name: Göran Selander
  surname: Selander
  org: Ericsson AB
  abbrev: Ericsson
  street: SE-164 80 Stockholm
  country: Sweden
  email: goran.selander@ericsson.com
- name: Christian Amsüss
  surname: Amsüss
  country: Austria
  email: christian@amsuess.com

normative:

informative:

  RFC2827:
  RFC3704:
  RFC7252:
  RFC7390:
  RFC7641:
  RFC7959:
  RFC7967:
  RFC8323:
  RFC8613:
  RFC8704:
  RFC9000:
  RFC9052:
  RFC9146:
  RFC9147:
  RFC9175:
  RFC9176:
  RFC9177:
  RFC9846:
  RFC9853:
  RFC10020:
  RFC10021:
  I-D.ietf-core-conditional-attributes:
  I-D.ietf-core-coap-pubsub:

  DDoS-Infra:
    target: https://www.darkreading.com/cyberattacks-data-breaches/critical-infrastructure-under-attack
    title: "Critical Infrastructure Under Attack"
    author:
      - name: Marc Wilczek
    seriesinfo:
      "Dark Reading"
    date: May 2021

--- abstract

Protecting Internet of Things (IoT) devices against attacks is not enough.
IoT deployments need to make sure that they are not used for
Distributed Denial-of-Service (DDoS) attacks. DDoS attacks are
typically done with compromised devices or with amplification attacks
using a spoofed source address. This document gives examples of different
theoretical amplification attacks using the Constrained Application Protocol
(CoAP). The goal with this document is to raise awareness and
to motivate generic and protocol-specific recommendations on the usage of
CoAP. For each type of attack, the document describes mitigations, such as
not using NoSec, validating the address of the peer with the Echo option
or a return routability check, and limiting what an unvalidated peer can
trigger.

--- middle

# Introduction

One important protocol used to interact with Internet of Things (IoT)
sensors and actuators is the Constrained Application Protocol (CoAP) {{RFC7252}}.
CoAP can be used without security in the so called NoSec mode but any
Internet-of-Things (IoT) deployment valuing security and privacy would use a
security protocol such as DTLS {{RFC9147}}, TLS {{RFC9846}}, or OSCORE {{RFC8613}}
to protect CoAP, where the choice of security protocol depends on the transport
protocol and the presence of intermediaries. The use of CoAP over UDP and DTLS is
specified in {{RFC7252}} and the use of CoAP over TCP and TLS is specified in {{RFC8323}}.
OSCORE protects CoAP end-to-end with the use of COSE {{RFC9052}} and the
OSCORE option {{RFC8613}} and can therefore be used over any
transport. Group OSCORE {{RFC10021}} can be used to
protect CoAP Group Communication {{RFC10020}}.

Protecting Internet of Things (IoT) devices against attacks is not enough.
IoT deployments need to make sure that they are not used for
Distributed Denial-of-Service (DDoS) attacks. DDoS attacks are
typically done with compromised devices or with amplification attacks
using a spoofed source address. DDoS attacks are a huge and
growing problem for services and critical infrastructure {{DDoS-Infra}}
and mitigations are costly.

The document gives examples of different theoretical amplification attacks using CoAP.
When transported over UDP, the CoAP NoSec mode is susceptible to source
IP address spoofing and as a single request can result in multiple responses
from multiple servers, CoAP can have very large amplification factors.
The goal with this document is to raise awareness and understanding of amplification
attacks and to motivate mitigations suitable for constrained devices and networks. The
intent is not to suggest that CoAP is more vulnerable to amplification attacks than
other protocols.

Mitigations are described together with each type of attack. Some of the
attacks can be mitigated by not using NoSec or by using the Echo option
{{RFC9175}}, while others require additional measures.

# Amplification Attacks using CoAP {#dos}

In a Denial-of-Service (DoS) attack, an attacker sends a large number of requests
or responses to a target endpoint. The denial-of-service might be caused by
the target endpoint receiving a large amount of data, sending a large amount
of data, doing heavy processing, or using too much memory, etc. In a Distributed
Denial-of-Service (DDoS) attack, the request or responses come from a large
number of sources.

In an amplification attack, the amplification factor is the ratio between the
total size of the data sent to the target and the total size of the data
received from the attacker. Note that in the presence of intermediaries, the
size of the data received by the target might be different than the size of
the data sent to the target and the size of the data received from the
attacker might be different than the size of the data sent from the attacker.

In the attacks described in this section, the attacker sends one or more requests,
and the target receives one or more responses. By spoofing the source IP address of
the targeted victim and requesting as much information as possible from several
servers an attacker can multiply the amount of traffic and create a distributed
denial-of-service attack on the target. When transported over UDP, the CoAP NoSec
mode is susceptible to source IP address spoofing.

The amplification factor and the bandwidth depend on the layer in the protocol stack that
is used for the calculation. The amplification factor and bandwidth can e.g., be calculated
using whole IP packets, UDP payloads, or CoAP payloads. The bandwidth decreases and the
amplification factor typically increases higher up in the protocol stack. The bandwidth
should be calculated using the layer that is considered to be under attack.

The following sections give examples of different theoretical amplification attacks using CoAP.

## Simple Amplification Attacks

An amplification attack using a single response is illustrated in {{ampsingle}}.
If the response is c times larger than the request, the amplification factor is c.

~~~~ aasvg
Victim   Foe   Server
   |      |      |
   |      +----->|      Code: 0.01 (GET)
   |      | GET  |  Uri-Path: random quote
   |      |      |
   |<------------+      Code: 2.05 (Content)
   |      | 2.05 |   Payload: "just because you own half the county
   |      |      |             doesn't mean that you have the power
   |      |      |             to run the rest of us. For twenty-
   |      |      |             three years, I've been dying to tell
   |      |      |             you what I thought of you! And now...
   |      |      |             well, being a Christian woman, I can't
   |      |      |             say it!"
~~~~
{: #ampsingle title='Amplification attack using a single response' artwork-align="center"}

An attacker can increase the bandwidth by sending several GET requests. If the server supports
PUT/POST and doesn't limit the payload size, an attacker may be able to increase the amplification factor
by creating or updating a resource. By creating new resources, an attacker may also increase the
size of /.well-known/core. An amplification attack where the attacker influences the amplification factor
is illustrated in {{ampmulti_post}}.


~~~~ aasvg
Victim   Foe   Server
   |      |      |
   |      +----->|      Code: 0.02 (POST)
   |      | POST |  Uri-Path: member
   |      |      |   Payload: hampsterdance.hevc
   |      |      |
     ....   ....
   |      |      |
   |      +----->|      Code: 0.01 (GET)
   |      | GET  |  Uri-Path: member
   |      |      |
   |<------------+      Code: 2.05 (Content)
   |      | 2.05 |   Payload: hampsterdance.hevc
   |      |      |
   |      +----->|      Code: 0.01 (GET)
   |      | GET  |  Uri-Path: member
   |      |      |
   |<------------+      Code: 2.05 (Content)
   |      | 2.05 |   Payload: hampsterdance.hevc
     ....   ....
~~~~
{: #ampmulti_post title='Amplification attack using several requests and a chosen amplification factor' artwork-align="center"}

### Mitigations {#mit-simple}

The root cause is that a server replies to an unvalidated source address
with a response that is larger than the request. Validating the address
before sending a large response mitigates the attack.

When CoAP is used over TCP or TLS {{RFC8323}}, the address is validated by
the TCP handshake. When DTLS is used, the address is validated by the DTLS
handshake, and the server should use the stateless cookie exchange
(HelloVerifyRequest in DTLS 1.2, HelloRetryRequest in DTLS 1.3 {{RFC9147}})
so that the handshake itself cannot be used for amplification.
{{RFC9147}} says that servers should perform the cookie exchange and
should not send more than three times the data received from a client
before its address is validated. Note that
this only validates the address used at the time of the handshake: DTLS
with Connection ID allows the address to change later, and OSCORE
{{RFC8613}} is not bound to an address at all, see {{mitm}}.

In NoSec mode, and with OSCORE, the address can be validated with the Echo
option {{RFC9175}}: the server first replies with a small 4.01
(Unauthorized) response containing an Echo option and sends the large
response only after the client has echoed the value back. The challenge is
itself sent to the unvalidated address and therefore needs to be small; the
server can then still be used as a reflector, but not as an amplifier.
{{RFC9175}} requires the challenge to be sent as a piggybacked or
Non-confirmable response, as a separate Confirmable response would be
retransmitted. The validation only needs to be done once per endpoint and
limits the potential targets to endpoints that have previously been in
contact with the server.

Until the address is validated, the response can be kept to a small
multiple of the request size. {{RFC9175}} refers to the factor of three in
{{RFC9000}} as acceptable for unconstrained applications and gives 136
bytes as a safe default for the size of initial responses when no further
context is available. Block-wise transfer
{{RFC7959}} bounds the size of each response, see {{other}}. For the
chosen-factor variant, requiring authorization for PUT and POST, limiting
accepted payload sizes, and limiting the size of aggregated resources such
as /.well-known/core reduce the amplification factor.

## Amplification Attacks using Observe

Amplification factors can be significantly worse when combined with observe {{RFC7641}}. As a single request can result in multiple responses from the server, the amplification factors can be very large.

An amplification attack using observe is illustrated in
{{ampmulti_obs}}. If each notification response is c times larger than the registration
request and each request results in n notifications, the amplification factor is c {{{⋅}}} n.

~~~~ aasvg
Victim   Foe   Server
   |      |      |
   |      +----->|       Code: 0.01 (GET)
   |      | GET  |      Token: 0x83
   |      |      |    Observe: 0
   |      |      |   Uri-Path: ozone
   |      |      |
     ....   ....
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x83
   |      |      |    Observe: 80085
   |      |      |    Payload: "21.4 ppbv"
   |      |      |
     ....   ....
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x83
   |      |      |    Observe: 80086
   |      |      |    Payload: "21.5 ppbv"
     ....   ....
~~~~
{: #ampmulti_obs title='Amplification attack using observe' artwork-align="center"}

A more advanced amplification attack using observe is illustrated in
{{ampmulti_nk}}. By registering the same client several times using different Tokens or port numbers,
the bandwidth can be increased. By updating the observed resource, the attacker
may trigger notifications and increase the size of the notifications.

If the server supports the c.pmax conditional query parameter {{I-D.ietf-core-conditional-attributes}} an attacker may
increase the frequency of notifications and therefore the amplification factor. The maximum period parameter c.pmax
indicates the maximum time, in seconds, between two consecutive notifications (whether or not the
resource state has changed). Servers should enforce a lower bound on the c.pmax values they accept.

If it is predictable when notifications are sent as confirmable and which Message IDs
are used, the acknowledgements may be spoofed.

~~~~ aasvg
Victim   Foe   Server
   |      |      |
   |      +----->|       Code: 0.01 (GET)
   |      | GET  |      Token: 0x83
   |      |      |    Observe: 0
   |      |      |   Uri-Path: temperature
   |      |      |  Uri-Query: c.pmax=0.1
   |      |      |
   |      +----->|       Code: 0.01 (GET)
   |      | GET  |      Token: 0x84
   |      |      |    Observe: 0
   |      |      |   Uri-Path: temperature
   |      |      |  Uri-Query: c.pmax=0.1
   |      |      |
     ....   ....
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x83
   |      |      |    Observe: 217362
   |      |      |    Payload: "299.7 K"
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x84
   |      |      |    Observe: 217362
   |      |      |    Payload: "299.7 K"
   |      |      |
     ....   ....
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x83
   |      |      |    Observe: 217363
   |      |      |    Payload: "299.7 K"
   |      |      |
   |<------------+       Code: 2.05 (Content)
   |      | 2.05 |      Token: 0x84
   |      |      |    Observe: 217363
   |      |      |    Payload: "299.7 K"
     ....   ....
~~~~
{: #ampmulti_nk title='Amplification attack using observe, registering the same client several times, and requesting notifications at least 10 times every second' artwork-align="center"}

### Mitigations {#mit-observe}

Since one registration can trigger many notifications, validating the
source address before establishing the observation is more important than
for a single response. The mechanisms in {{mit-simple}} apply; in NoSec
mode the registration request can be challenged with the Echo option
{{RFC9175}}.

Validation at registration time does not show that the client remains
reachable and interested. Sending the first notification as a separate
Confirmable (CON) message and withholding further notifications until it
is acknowledged confirms reachability before any amplification occurs.
Sending a notification as CON after a bounded time, number of
notifications, or amount of data, and cancelling the observation when the
notification is not acknowledged or is answered with a Reset, limits the
total. Without client authentication, {{RFC7641}} requires the server to
strictly limit the number of notifications it sends between
acknowledgements, but it does not say how many. The only concrete bound
is a confirmable notification at least every 24 hours, which is far too
long for this purpose.

An attacker can try to spoof the acknowledgements. Unpredictable Message
IDs make this harder, but as the Message ID is only 16 bits, an attacker
can send acknowledgements for all possible values. Unpredictable Message
IDs therefore increase the cost for the attacker and lower the
amplification factor, but they do not validate the address.

{{RFC7641}} does not allow a client to register more than once for the
same resource, so a server can refuse or replace registrations from the
same endpoint that differ only in Token. Registrations that differ in
source port come from different endpoints and cannot be identified as
duplicates; servers should therefore also limit the number of concurrent
observations per IP address or prefix.

Servers should enforce a lower bound on accepted c.pmax values
{{I-D.ietf-core-conditional-attributes}} and limit the rate of
notifications irrespective of how often the resource changes. The
congestion control in {{RFC7641}} already says that a server should not
send more than one non-confirmable notification per round-trip time, or
every 3 seconds if it has no round-trip time estimate, and {{RFC7252}}
limits the average data rate towards an endpoint that does not respond to
PROBING_RATE. Following these limits bounds the bandwidth of each
observation; the notification rate in {{ampmulti_nk}} is only possible if
the server ignores them.

## Amplification Attacks using Group Requests

Amplification factors can be significantly worse when combined with group requests {{RFC10020}}. As a single request can result in responses from multiple servers, the amplification factors can be very large.

As the group request is sent over multicast or broadcast the request has to be sent by a node on the local network. An attacker on a local network (e.g., a compromised node) might use local CoAP servers to attack targets on the Internet or on the local network. The servers might also be accessible through a gateway (GW) that transforms unicast requests into multicast request. In such architectures, amplification attacks using group requests might be possible to launch from the Internet.

An amplification attack using a group request is illustrated in
{{ampmulti_m}}. A single unicast request is transformed into
a multicast group request by the gateway and results in m responses
from m different servers. If each response is c times larger than the request,
the amplification factor is c {{{⋅}}} m. Note that the servers usually do not know
the variable m.

~~~~ aasvg
Victim   Foe    GW    Servers
   |      |      |      |  |
   |      +--------+--->|  |      Code: 0.01 (GET)
   |      |      |  '----->|     Token: 0x69
   |      |      | GET  |  |  Uri-Path: </c>
   |      |      |      |  |
   |<-------------------+  |      Code: 2.05 (Content)
   |      |      | 2.05 |  |     Token: 0x69
   |      |      |      |  |   Payload: { 1721 : { ...
   |      |      |      |  |
   |<----------------------+      Code: 2.05 (Content)
   |      |      | 2.05 |  |     Token: 0x69
   |      |      |      |  |   Payload: { 1721 : { ...
   |      |      |      |  |
     ....   ....
~~~~
{: #ampmulti_m title='Amplification attack using multicast' artwork-align="center"}

Even higher amplification factors can be achieved when combining group requests
{{RFC10020}} and observe {{RFC7641}}. In this case a single
request can result in multiple responses from multiple servers.

An amplification attack using a multicast request and observe is
illustrated in {{ampmulti_mn}}. In this case a single request results
in n responses each from m different servers giving a total of n {{{⋅}}} m
responses. If each response is c times larger than the request,
the amplification factor is c {{{⋅}}} n {{{⋅}}} m.

~~~~ aasvg
Victim   Foe    GW    Servers
   |      |      |      |  |
   |      +--------+--->|  |      Code: 0.01 (GET)
   |      |      |  '----->|     Token: 0x44
   |      |      | GET  |  |   Observe: 0
   |      |      |      |  |  Uri-Path: temperature
   |      |      |      |  |
   |<-------------------+  |       Code: 2.05 (Content)
   |      |      | 2.05 |  |      Token: 0x44
   |      |      |      |  |    Observe: 217
   |      |      |      |  |    Payload: "301.2 K"
   |      |      |      |  |
   |<----------------------+       Code: 2.05 (Content)
   |      |      | 2.05 |  |      Token: 0x44
   |      |      |      |  |    Observe: 363
   |      |      |      |  |    Payload: "293.4 K"
   |      |      |      |  |
   | ....          ....
   |      |      |      |  |
   |<-------------------+  |       Code: 2.05 (Content)
   |      |      | 2.05 |  |      Token: 0x44
   |      |      |      |  |    Observe: 218
   |      |      |      |  |    Payload: "301.3 K"
   |      |      |      |  |
   |<----------------------+       Code: 2.05 (Content)
   |      |      | 2.05 |  |      Token: 0x44
   |      |      |      |  |    Observe: 364
   |      |      |      |  |    Payload: "293.3 K"
   |      |      |      |  |
     ....   ....
~~~~
{: #ampmulti_mn title='Amplification attack using multicast and observe' artwork-align="center"}

An attacker can use the same techniques as in {{ampmulti_nk}} to increase the number of notifications.

### Mitigations {#mit-group}

A server cannot bound the amplification on its own, as the amplification
comes from the number of responding servers m, which is typically unknown
to each server. Even if every server only replies with a small Echo
challenge, the target receives m responses. Mitigation therefore has to
happen both in how servers respond to group requests and where the fan-out
is created.

Servers can limit their contribution by not responding to unprotected
group requests with more than a minimal response, by suppressing responses
where the application permits (e.g., error responses), and by challenging
the client with the Echo option {{RFC9175}} before sending a large response
or accepting an observe registration. {{RFC10020}}
requires group communication to be protected with Group OSCORE except for
specific, well-defined unsecured steps such as early discovery, and
requires that a server is not accessible for group communication in NoSec
mode through the public Internet. It also says that servers should
suppress error responses to group requests, should not accept group
requests that cannot be authenticated, and should reply to clients whose
address has not been validated with a 4.01 (Unauthorized) response
containing an Echo option, also when Group OSCORE is used. It further
notes that the No-Response option {{RFC7967}} can be misused in NoSec mode
to make servers send responses they would otherwise suppress, and that a
server should only let an authenticated client relax response suppression
in this way.

A gateway that turns unicast requests into multicast requests is the
amplification point: authenticating the requester, validating its source
address, limiting the resources reachable over multicast, and rate-limiting
emitted requests all help, and such gateways are best not exposed to
untrusted networks.

Protecting group requests with Group OSCORE
{{RFC10021}} prevents an attacker that is not a
member of the group from triggering group responses. It does not prevent a
group member (e.g., a compromised node) from sending a valid group request
with a spoofed source address, as the address is not protected. Address
validation with Echo is still needed in that case.

Restricting the scope of the multicast addresses used and filtering
multicast at network borders limit who can send group requests. When group
requests are combined with observe, the mitigations in {{mit-observe}}
also apply.

## On-Path Amplification Attacks {#mitm}

TLS and DTLS without Connection ID {{RFC9146}}{{RFC9147}} validate the IP address and port of the other peer, bind them to the connection, and do not allow them to change. DTLS with Connection ID allows the IP address and port to change at any time. As the source address is not protected, an on-path attacker can change the address. Note that an on-path attacker is a more capable attacker than an attacker just spoofing the source address. It can be discussed if and how much such an attack is reasonable for DDoS, but DTLS 1.3 states that "This attack is of concern when there is a large asymmetry of request/response message sizes." {{RFC9147}}. Unlike the attacks in the previous sections, which an attacker can launch at any time, an on-path attacker cannot create valid records and has to wait for the legitimate peer to send one. This makes the attack opportunistic and less attractive.

DTLS 1.2 with Connection ID {{RFC9146}} requires that "the receiver MUST NOT replace the address" unless "there is a strategy for ensuring that the new peer address is able to receive and process DTLS records" but does not give more details than that. It seems like the receiver can start using the new peer address and test that it is able to receive and process DTLS records at some later point. DTLS 1.3 with Connection ID {{RFC9147}} requires that "implementations MUST NOT update the address" unless "they first perform some reachability test" but does not give more details than that. OSCORE {{RFC8613}} does not discuss address updates, but it can be assumed that most servers send responses to the address it received the request from without any reachability test. A difference between (D)TLS and OSCORE is that in DTLS the updated address is used for all future records, while in OSCORE a new address is only used for responses to a specific request. In practice the difference depends on the roles and the implementation: a CoAP server using DTLS typically also only sends responses to the source address of the most recent request, and many clients do not update the server's address at all. The Return Routability Check (RRC) {{RFC9853}} specifies the reachability test that {{RFC9146}} and {{RFC9147}} leave open.

An on-path amplification attack updating the client's source address in an observe registration is illustrated in {{amp_mitm_client}}. This attack is possible in OSCORE and DTLS with Connection ID. The server will send notifications to the Victim until it requires an acknowledgement, which {{RFC7641}} only mandates at least every 24 hours. In DTLS 1.2 without RRC the reachability test might be done at a later point. In OSCORE a reachability test is likely not done.

~~~~ aasvg
Client  Victim  Foe   Server
   |      |      |      |
   +-----------> S----->|      Code: 0.01 (GET)
   | GET  |      |      |   Observe: 0
   |      |      |      |  Uri-Path: humidity
   |      |      |      |
   |<------------D <----+  Reachability test (DTLS)
   +-----------> S----->|
   |      |      |      |
     ....   ....   ....
   |      |      |      |
   |      |<------------+      Code: 2.05 (Content)
   |      |      | 2.05 |   Observe: 263712
   |      |      |      |   Payload: "68 %"
   |      |      |      |
   |      |<------------+      Code: 2.05 (Content)
   |      |      | 2.05 |   Observe: 263713
   |      |      |      |   Payload: "69 %"
     ....   ....   ....
~~~~
{: #amp_mitm_client title="On-path amplification attack by updating the client's source address in an observe registration request" artwork-align="center"}

Where 'S' means the on-path attacker is changing the source address of the message and 'D' means the on-path attacker is changing the destination address of the message.

An on-path amplification attack updating the server's source address is illustrated in {{amp_mitm_server}}. This attack is possible in DTLS with Connection ID. In DTLS 1.2 without RRC the reachability test might be done at a later point.

~~~~ aasvg
Client   Foe  Victim  Server
   |      |      |      |
   +------------------->|      Code: 0.02 (POST)
   | POST |      |      |  Uri-Path: video
   |      |      |      |
   |<-----S <-----------|      Code: 2.01 (Created)
   |      |      | 2.01 |
   |      |      |      |
   +----> D------------>|  Reachability test (DTLS)
   |<-----S <-----------+
   |      |      |      |
     ....   ....   ....
   |      |      |      |
   +------------>|      |      Code: 0.02 (POST)
   | POST |      |      |  Uri-Path: video
   |      |      |      |   Payload: surveillance_1139.hevc
   |      |      |      |
   +------------>|      |      Code: 0.02 (POST)
   | POST |      |      |  Uri-Path: video
   |      |      |      |   Payload: surveillance_1140.hevc
     ....   ....   ....
~~~~
{: #amp_mitm_server title="On-path amplification attack by updating the server's source address in a response" artwork-align="center"}

### Mitigations {#mit-mitm}

These attacks depend on an endpoint sending to a new peer address that has
not been shown to be an address of the peer.

For DTLS with Connection ID, RRC {{RFC9853}} provides the reachability
test. With RRC, an endpoint that observes a change of the peer's address
stops sending, or limits the data it sends to the new address to three
times the data received from it, until the check has completed, and only
then updates the address. {{RFC9853}} also allows an application-specific
mechanism such as the Echo option {{RFC9175}} to be used instead of RRC.
Not enabling the Connection ID {{RFC9146}}{{RFC9147}} where peer address
changes are not needed removes the attack.

For OSCORE, a server that receives a request from a new address can
challenge it with the Echo option {{RFC9175}} before sending a large
response or accepting an observe registration. This is especially
relevant as the common behavior is to reply to whatever address a request
arrived from.

A reachability test only shows that someone who is able to receive packets
sent to the new address took part in the exchange. It stops an attacker
that can change the source address of packets from the peer but cannot
intercept packets sent to the victim. It does not stop the attacker in
{{amp_mitm_client}}, which also redirects the test to the peer; this
limitation is also stated in {{RFC9147}} and {{RFC9853}}. Against
such an attacker the damage can only be bounded: by an anti-amplification
limit, by repeating the test, and, for observe, by the mitigations in
{{mit-observe}}.

## Amplification Attacks using Other CoAP Mechanisms {#other}

Block-wise transfer: With the Block2 option {{RFC7959}}, each request
results in at most one block, and the block size is at most 1024 bytes. A
server that uses block-wise transfer for large representations therefore
bounds the amplification factor of each request, and block-wise transfer
is a mitigation rather than an attack vector. {{RFC7959}} itself describes
offering large representations only in relatively small blocks as a way
to reduce amplification. A client can ask for a block size of up to 1024
bytes, but the server is free to use a smaller size and should do so
towards an address that has not been validated. When Block2 is combined
with observe, each notification carries only the first block. The Block1 option can be used
to upload a large representation in the chosen-factor attack in
{{ampmulti_post}} even when the server limits the size of individual
requests. With the Q-Block2 option {{RFC9177}}, a single request can
ask for the entire body, and the server sends the blocks as a series of
non-confirmable messages without waiting for further requests. If the
client does not respond, the blocks are sent in sets of MAX_PAYLOADS
(default 10) with a delay of a few seconds between the sets, and the
transfer is subject to PROBING_RATE. The amplification is then similar to
observe: if each block is c times larger than the request and the body
consists of n blocks, the amplification factor is c {{{⋅}}} n. When
Q-Block2 is combined with observe, every notification is sent as a
complete body. {{RFC9177}} does not recommend the use of the Q-Block
options in NoSec mode and requires servers to ignore multicast requests
that contain the Q-Block2 option. Where the options are used, validating
the address before starting a transfer is as important as for observe.

Resource Directory: The lookup interface of a Resource Directory
{{RFC9176}} returns lists of links that can be significantly larger than
the request, and {{RFC9176}} notes that Resource Directories are prone to
amplification for this reason. If registration is open, an attacker can
increase the size by registering endpoints and links, as in the
chosen-factor attack in {{ampmulti_post}}. A lookup can also be observed,
in which case the attacks using observe apply and the attacker can trigger
notifications by registering. Lookups are subject to the mitigations in
{{mit-simple}} and {{mit-observe}}, and registration should require
authorization. In simple registration, the registrant sends a POST
request without payload, and the Resource Directory then sends a GET
request for /.well-known/core to the source address of that request. A
simple registration request with a spoofed source address therefore makes
the Resource Directory send a request to the target. This gives little
amplification but hides the attacker. {{RFC9176}} describes verifying the
source address of the simple registration request with the Echo option,
which also prevents this.

Publish-subscribe: Subscribing to a topic at a broker
{{I-D.ietf-core-coap-pubsub}} is an observe registration on the topic-data
resource, and publishing is a PUT request to the same resource. The
attacks using observe therefore apply to the broker, and an attacker that
is allowed to publish controls both the rate and the size of the
notifications. {{I-D.ietf-core-coap-pubsub}} requires communication
between clients and the broker to be secured, so attacks with a spoofed
source address only apply to brokers that do not follow this, but the
attacks in {{mitm}} remain. The mitigations in {{mit-observe}} apply. The
broker can in addition enforce access control for publication and
subscription, limit the number of subscribers per topic, limit the rate of
publications, and configure how often notifications are sent as
confirmable messages.

Group membership configuration: {{RFC7390}} defines an optional interface
where a client configures a CoAP endpoint to join an IP multicast group
with a unicast request. An attacker that is allowed to use this interface
on a target makes the network deliver all traffic sent to the group to the
target for as long as the membership lasts, without spoofing any address,
and adds the target to the m servers that respond to group requests.
{{RFC7390}} recommends that only authorized controllers are allowed to
configure group membership. {{RFC10020}} obsoletes {{RFC7390}} and notes
that this interface has not been considered for deployment, so the attack
mainly concerns other interfaces with the same function. Endpoints that
implement such an interface should not offer it without authorization.

## Deployment and Network Mitigations {#mit-general}

All the attacks except those in {{mitm}} rely on a spoofed source address.
Network ingress filtering {{RFC2827}} {{RFC3704}} {{RFC8704}} in the networks where
attackers are located prevents the spoofing of addresses outside the
prefixes of that network, and operators of IoT networks
should deploy it so that their own compromised nodes cannot spoof
the addresses of victims in other networks. It does not prevent a node
from spoofing the address of another node within the same permitted
prefix. Ingress filtering is also outside the control of the server
that is used for amplification, and cannot be relied on.

CoAP servers and gateways that support NoSec should not be reachable from
the Internet unless this is needed, and when it is needed, the resources
available without address validation should be restricted. Limiting the
total outgoing bandwidth of a server limits its contribution to an attack,
but as discussed in {{summary}} it is not sufficient on its own.

# Summary {#summary}

CoAP has always considered amplification attacks, but most of the requirements in
{{RFC7252}}, {{RFC7641}}, and {{RFC9175}} are "SHOULD" instead of "MUST" and
in some cases the "SHOULD" level is further softened by "If possible".
{{RFC7252}} does not define what a "large amplification factor" is;
{{RFC9175}} refers to the factor of three in {{RFC9000}} as acceptable for
unconstrained applications but does not make it a requirement. {{RFC7641}}
requires servers to strictly limit the number of notifications sent
between acknowledgements but does not specify how many notifications that
can be sent before a potentially spoofable acknowledgement must be sent
(only that a confirmable notification is sent at least every 24 hours).
{{RFC10020}} is stricter for group communication: it requires
Group OSCORE except for specific, well-defined unsecured steps and forbids
servers from being accessible for group communication in NoSec mode
through the public Internet. Its requirements to not accept
unauthenticated group requests, to not provide large amplification
factors, and to use the Echo option are however still "SHOULD".
{{I-D.ietf-core-conditional-attributes}} notes that a server may refuse an
observation that uses c.pmax or c.epmax values below an
implementation-specific threshold, but does not give any values.

QUIC {{RFC9000}} mandates that "an endpoint MUST limit the amount of data it sends
to the unvalidated address to three times the amount of data received from that
address". The requirement is unconditional for an endpoint that responds to packets from an unvalidated address. This approach should be seen as current best practice
for non-constrained devices.

While it is clear when a QUIC implementation violates the requirement in {{RFC9000}}, it
is not clear when a CoAP implementation violates the requirement in {{RFC7252}},
{{RFC7641}}, {{RFC9175}}, and {{RFC10020}}.

In CoAP, an address can be validated by the handshake of a security protocol, by RRC {{RFC9853}}, or by using the Echo Option {{RFC9175}}. DTLS with Connection ID and OSCORE do not by themselves validate an address that has changed, see {{mitm}}. Restricting the bandwidth per server is not enough as the number of servers the attacker can use is typically unknown. For multicast requests, anti-amplification limits and the Echo Option only bound the contribution of each server and do not bound the total unless the number of servers sending responses is known. Even if the responses have the same size as the request, the amplification factor from m servers is m, where m is typically unknown. While DoS attacks from CoAP servers accessible over the Internet pose the largest threat, an attacker on a local network (e.g., a compromised node) might use local CoAP servers to attack targets on the Internet or on the local network.

This document describes mitigations for each type of attack in
{{mit-simple}}, {{mit-observe}}, {{mit-group}}, {{other}}, {{mit-mitm}},
and {{mit-general}}. The common elements are to validate the address of
the peer before sending more than a small multiple of what was received,
to validate it again when the address changes or after a bounded amount of
unacknowledged data, to limit the parameters an unvalidated peer can
control (payload sizes, number of observations, notification frequency),
and to authenticate requesters where a single request is fanned out to
several servers.

# Security Considerations

The whole document can be seen as security considerations for CoAP.


# IANA Considerations

This document has no actions for IANA.

--- back

# Acknowledgements
{: numbered="false"}

The authors would like to thank
{{{Sultan Alshehri}}},
{{{Carsten Bormann}}},
{{{Klaus Hartke}}},
{{{Jaime Jiménez}}},
{{{Ari Keränen}}},
{{{Matthias Kovatsch}}},
{{{Achim Kraus}}},
{{{Sandeep Kumar}}},
{{{András Méhes}}},
{{{Michael Richardson}}},
and
{{{Mohit Sethi}}}
for their valuable comments and feedback.

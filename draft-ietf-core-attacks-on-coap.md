---
stand_alone: true
ipr: trust200902
docname: draft-ietf-core-attacks-on-coap-latest
cat: info
submissiontype: IETF
pi:
  strict: 'yes'
  toc: 'yes'
  tocdepth: '3'
  symrefs: 'yes'
  sortrefs: 'yes'
  compact: 'yes'
  subcompact: 'no'
  iprnotified: 'no'
title: Attacks on the Constrained Application Protocol (CoAP)
abbrev: Attacks on CoAP
area: WIT
wg: CoRE Working Group
kw:
- CoAP
- security
- attacks
- freshness
- block-wise
- Echo
- Request-Tag
consensus: true
author:
- name: John Preuß Mattsson
  initials: J.
  surname: Preuß Mattsson
  org: Ericsson AB
  abbrev: Ericsson
  country: Sweden
  email: john.mattsson@ericsson.com
- name: John Fornehed
  surname: Fornehed
  org: Ericsson AB
  abbrev: Ericsson
  country: Sweden
  email: john.fornehed@ericsson.com
- name: Göran Selander
  surname: Selander
  org: Ericsson AB
  abbrev: Ericsson
  country: Sweden
  email: goran.selander@ericsson.com
- name: Francesca Palombini
  surname: Palombini
  org: Ericsson AB
  abbrev: Ericsson
  country: Sweden
  email: francesca.palombini@ericsson.com
- name: Christian Amsüss
  surname: Amsüss
  email: christian@amsuess.com
normative:
  RFC7252:
  RFC7959:
  RFC9175:
informative:
  RFC6347:
  RFC7641:
  RFC8132:
  RFC8323:
  RFC8613:
  RFC9052:
  RFC9147:
  RFC9177:
  RFC9846:
  RFC9528:
  RFC10020:
  RFC10021:
  I-D.irtf-t2trg-amplification-attacks:

  NIST-ZT:
    target: https://doi.org/10.6028/NIST.SP.800-207
    title: "Zero Trust Architecture"
    author:
      - ins: S. Rose
      - ins: O. Borchert
      - ins: S. Mitchell
      - ins: S. Connelly
    seriesinfo:
      NIST: Special Publication 800-207
      DOI: 10.6028/NIST.SP.800-207
    date: 2020-08

venue:
  group: Constrained RESTful Environments (CoRE)
  mail: core@ietf.org
  github: core-wg/attacks-on-coap


--- abstract

Securely retrieving information from sensors and securely controlling actuators are key requirements for Constrained Application Protocol (CoAP) deployments. To that end, a security
protocol (e.g., DTLS, TLS, or OSCORE) can be enabled to ensure secure CoAP operation, including protection against many attacks.
This document identifies a set of known CoAP attacks and shows that simply using CoAP with a security protocol is not
always enough for secure operation. Several of the identified attacks can be mitigated
with a security protocol providing confidentiality and integrity combined with the solutions specified in RFC 9175.

--- middle

# Introduction

Being able to securely read information from sensors and to securely control actuators
is essential in a world of connected and networked things interacting with
the physical world. One protocol used to interact with sensors and actuators
is the Constrained Application Protocol (CoAP) {{RFC7252}}. Any
Internet of Things (IoT) deployment valuing security and privacy already
uses a security protocol such as DTLS {{RFC9147}}, TLS {{RFC9846}}, or
OSCORE {{RFC8613}} to protect CoAP, where the choice of security
protocol depends on the transport protocol and the presence of intermediaries.
The use of CoAP over UDP and DTLS is specified in {{RFC7252}} and the
use of CoAP over TCP and TLS is specified in {{RFC8323}}. OSCORE
protects CoAP end-to-end with the use of COSE {{RFC9052}} and the CoAP
OSCORE option {{RFC8613}}, and can therefore be used over any
transport. Using a security protocol to protect CoAP is a requirement
for secure operation and protects against many attacks. The CoAP NoSec
mode does not provide any security as an attacker can easily eavesdrop on all
messages and forge false requests and responses.

The four properties traditionally provided by security protocols are:

* Data confidentiality

* Data origin authentication

* Data integrity protection

* Data replay protection

These four properties should be seen as requirements for IoT
deployments. To achieve this, a cipher suite offering encryption is
required. Without encryption, home deployments typically leak
privacy-sensitive information. Zero trust principles {{NIST-ZT}} call for
all traffic to be encrypted, including traffic inside enterprise networks.
The CoAP NoSec
mode is therefore not appropriate for enterprise or home deployments.

The assumption in this document is that a security protocol providing the four
properties above is always used. This document shows that this is
not always enough to securely control actuators (and in
many cases sensors) and that secure operation often demands more than
the four properties traditionally provided by security protocols. It describes
several serious attacks that any on-path attacker (i.e., not only "trusted intermediaries")
can perform and discusses stricter requirements and mechanisms to mitigate the
attacks. In general, secure operation also requires these four
properties:

* Availability

* Data-to-data binding

* Data-to-space binding

* Data-to-time binding

Availability means that services and information must be available when needed.
"Data-to-data binding" is, e.g., the binding of responses to a request or the binding
of data fragments to each other. "Data-to-space binding" is the binding of
data to an absolute or relative point in space (i.e., a location) and may
in the relative case be referred to as proximity. "Data-to-time binding"
is the binding of data to an absolute or relative point in time and may in
the relative case be referred to as freshness. The last two properties may
be bundled together as "Data-to-spacetime binding".

Freshness (as defined in {{RFC9175}}) is a measure of when a message was sent on a timescale of
the recipient.  A client or server that receives a message can either
verify that the message is fresh or determine that it cannot be
verified that the message is fresh.  What is considered fresh is
application dependent.  Freshness is completely different from replay
protection, but most replay protection mechanisms use a sequence
number.  Assuming the client is well-behaved, such a sequence number
can be used by the server as a relative measure of when a
message was sent on a timescale of the sender.  Replay protection is
mandatory in TLS and OSCORE and optional in DTLS.  DTLS and TLS
use sequence numbers for both requests and responses. In TLS the
sequence numbers are implicit and not sent in the record.
OSCORE uses sequence numbers for requests and some responses.
Most OSCORE responses are bound to the request and therefore
enable the client to determine whether the response is fresh or not.

The attacks are described in {{attacks}}.
Some of them, such as the selective blocking attack, the request delay
attack, and the relay attack, are not specific to CoAP.

The goal of this document is to motivate generic
and protocol-specific recommendations on the usage of CoAP.
Several of the discussed attacks can be mitigated
with a security protocol offering confidentiality and integrity
such as DTLS, TLS, or OSCORE combined with the solutions in {{RFC9175}}.

This document is a companion document to {{RFC9175}},
giving more information on the attacks motivating the mechanisms
specified there. It does not define any new protocol mechanisms.
Denial-of-service using amplification attacks and how to mitigate them
are discussed in {{I-D.irtf-t2trg-amplification-attacks}} and are out of
scope of this document, as are attacks that are specific to group
communication, i.e., CoAP over multicast {{RFC10020}} and Group OSCORE
{{RFC10021}}.

# Attacks on CoAP {#attacks}

All attacks in this section assume that CoAP is protected with a security
protocol such as DTLS, TLS, or OSCORE and that the attacker does not know
the keys used. Each attack is described together with the security
protocols it applies to and its remedy.

##  The Selective Blocking Attack {#blocking}

An on-path attacker can block the delivery of selectively chosen requests or responses
while letting through others. The selective blocking attack is not specific to
CoAP but is especially important to consider for actuators and is an important
building block for the other attacks described in this document
that block or delay selected messages.

The selective blocking attack is possible even if a security protocol like DTLS, TLS, or OSCORE
is used. Encryption makes selective blocking of messages harder, but not
impossible or even infeasible. With DTLS and TLS, proxies that terminate
the security association can read the complete CoAP message, and with OSCORE, the CoAP header and several CoAP
options are not encrypted. In all three security protocols, the IP addresses,
ports, and CoAP message lengths are available to all on-path attackers, which
may be enough to determine the server, resource, and command.  The blocking
attack is illustrated in Figures {{blockreq}}{: format="counter"} and {{blockres}}{: format="counter"}.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-----> X       |      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x47
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 1 (Lock)
   |       |       |
~~~~
{: #blockreq title='Blocking a request' artwork-align="center"}

Where 'X' means the attacker is blocking delivery of the message.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x47
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 1 (Lock)
   |       |       |
   |       X <-----+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x47
   |       |       |
~~~~
{: #blockres title='Blocking a response' artwork-align="center"}

The selective blocking attack is an attack on availability.  While blocking requests
to, or responses from, a sensor is just a denial-of-service attack,
blocking a request to, or a response from, an actuator
results in the client losing information about the server's status. If the
actuator is, e.g., a lock (door, car, etc.), the attack results in the client
not knowing (except by using out-of-band information) whether the lock is
unlocked or locked, just like the observer in the famous {{{Schrödinger’s}}} cat
thought experiment. Due to the nature of the attack, the client cannot distinguish
the attack from connectivity problems, offline servers, or unexpected behavior
from middleboxes such as NATs and firewalls.

Applicability: The attack applies to DTLS, TLS, and OSCORE, as well as
to any other security protocol, as it does not depend on the content of
the messages.

Remedy: The attack cannot be prevented by the endpoints, only detected.
Any IoT deployment of actuators where synchronized state is important needs to
use Confirmable messages, which are retransmitted and acknowledged at the
message layer. An acknowledgement only confirms that the server received the
message, so it is the response that tells the client the outcome of the
operation. When no response is
received, the client needs to treat the state of the actuator as unknown
rather than assume that the request was, or was not, executed. To
resynchronize, the client can read the state with a new request once
connectivity is restored; a response that is bound to that request ({{resdelay}})
then reflects a state that is not older than the request. Until then, the
application needs to act on the fact that the state is unknown, e.g., by
informing the user, instead of presenting the requested state (e.g., "locked") as
the actual state.



##  The Request Delay Attack {#reqdelay}

An on-path attacker may not only block packets, but can also delay the delivery
of a selectively chosen packet (request or response) by a chosen amount of time. If CoAP is
used over a reliable and ordered transport such as TCP with TLS or OSCORE (with
TLS-like sequence number handling, i.e., a server that only accepts the
next sequence number as described in {{Section 7.4 of RFC8613}}), no messages can be delivered before the
delayed message. If CoAP is used
over an unreliable and unordered transport such as UDP with DTLS or OSCORE,
other messages can be delivered before the delayed message as long as the
delayed packet is delivered inside the replay window. When CoAP is used over
UDP, both DTLS and OSCORE allow out-of-order delivery and use sequence numbers
together with a replay window to protect against replay attacks against requests.
The replay window has a default length of 64 in DTLS 1.2 {{RFC6347}} and 32 in OSCORE {{RFC8613}}.
DTLS 1.3 {{RFC9147}} does not specify a default length; the receiver is expected to pick a window
large enough to handle any plausible reordering. The attacker
can influence the replay window state by blocking and delaying packets. By first
delaying a request, and then later, after delivery, blocking the response
to the request, the client is not made aware of the delayed delivery except
by the missing response. In general, the server has no way of knowing that
the request was delayed and will therefore process the request.
Note that delays can also happen for reasons other than a malicious attacker.

If some wireless low-level protocol is used, the attack can also be performed
by the attacker simultaneously recording what the client transmits while
at the same time jamming the server. The request delay attack is illustrated
in {{delayreq}}.


~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-----> @       |      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x9c
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
     .....   .....
   |       |       |
   |       @------>|      Code: 0.03 (PUT)
   |       |  PUT  |     Token: 0x9c
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   |       X <-----+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x9c
   |       |       |
~~~~
{: #delayreq title='Delaying a request' artwork-align="center"}

Where '@' means the attacker is storing and later forwarding the message
(@ may alternatively be seen as a wormhole connecting two points in time).

While an attacker selectively delaying a request to a sensor is often not a security
problem, an attacker selectively delaying a request to an actuator performing an action
is often a serious problem. A request to an actuator (for example a request
to unlock a lock) is often only meant to be valid for a short time frame,
and if the request does not reach the actuator during this short time frame,
the request should not be fulfilled. In the unlock example, if the client
does not get any response and does not physically see the lock opening, the
user is likely to walk away, calling the locksmith (or the IT support).

If a non-zero replay window is used (the default when CoAP is used
over UDP), the attacker can let the client interact with the actuator
before delivering the delayed request to the server (illustrated in
{{delayreqreorder}}).  In the lock example, the attacker may store the
first "unlock" request for later use.  The client will likely resend
the request with the same Token.  If DTLS is used, the resent packet
will have a different sequence number and the attacker can forward
it. If OSCORE is used, resent packets will have the same sequence
number (as the CoAP messaging layer retransmits the same
OSCORE-protected message) and the attacker must block them all until the client sends a
new message with a new sequence number (not shown in
{{delayreqreorder}}). After a while when the client has locked the
door again, the attacker can deliver the delayed "unlock" message to
the door, which is a very serious attack.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-----> @       |      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x9c
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   +-------------->|      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x9c
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   |<--------------+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x9c
   |       |       |
     .....   .....
   |       |       |
   +-------------->|      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x7a
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 1 (Lock)
   |       |       |
   |<--------------+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x7a
   |       |       |
   |       @------>|      Code: 0.03 (PUT)
   |       |  PUT  |     Token: 0x9c
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   |       X <-----+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x9c
   |       |       |
~~~~
{: #delayreqreorder title='Delaying request with reordering' artwork-align="center"}

The second attack ({{delayreqreorder}}) requires out-of-order delivery and
therefore does not occur with TLS. Elsewhere it can be mitigated by only
accepting messages in the order of their sequence numbers, i.e., by using a
replay window of length zero. {{Section 7.4 of RFC8613}} describes this for
OSCORE over reliable transports; over an unreliable transport it makes the
receiver discard messages that were merely reordered, and it is not the
behavior specified for DTLS 1.2, which requires support for a window
of at least 32 {{RFC6347}}. The first attack ({{delayreq}})
cannot be mitigated in this way. A solution must enable the server to verify that the request
was received within a certain time frame after it was sent or enable
the server to securely determine an absolute point in time when the
request is to be executed. This can be accomplished with
a challenge-response pattern, by exchanging timestamps between client
and server, or by only allowing requests for a short period after client
authentication.

Requiring a fresh client authentication (such as a new TLS/DTLS handshake
or an EDHOC key exchange {{RFC9528}}) for each time-sensitive request mitigates the
problem, but requires larger messages and more processing
than a dedicated solution. Security solutions based on exchanging timestamps
require exactly synchronized time between client and server, and this may
be hard to control with complications such as time zones and daylight saving.
Wall clock time is not monotonic, may reveal that the endpoints will accept
expired certificates, or reveal the endpoint's
location. Use of non-monotonic clocks is problematic as the server will accept
requests if the clock is moved backward and reject requests if the clock
is moved forward. Even if the clocks are synchronized at one point in time,
they may easily get out-of-sync and an attacker may even be able to affect
the client or the server time in various ways such as setting up a fake NTP
server, broadcasting false time signals to radio-controlled clocks, or exposing
one of them to a strong gravity field. As soon as the client falsely believes
it is time synchronized with the server, delay attacks are possible. A
challenge-response mechanism where the server does not need to synchronize its time
with the client is easier to analyze but requires more round trips. The challenges,
responses, and timestamps may be sent in a CoAP option or in the CoAP payload.

Applicability: The attack applies to DTLS, TLS, and OSCORE. The variant
in which other messages are delivered before the delayed request
({{delayreqreorder}}) requires an unordered transport and a non-zero
replay window, and therefore does not apply to TCP with TLS or to OSCORE
with TLS-like sequence number handling.

Remedy: Any IoT deployment of actuators where freshness is important should use
the Echo option specified in {{Section 2 of RFC9175}} unless another
application-specific challenge-response or timestamp mechanism is used.







##  Blocking and Delaying Notifications {#observe}

With the Observe option {{RFC7641}}, a client registers its interest in a
resource once, and the server then notifies the client when the state
of the resource changes. The selective blocking attack and the delay attack
are particularly effective against notifications: unlike the response to a
request it has just sent, the client does not expect a notification at any
particular time. If the attacker blocks a notification, the client is not
alerted by a missing message and continues to act on the last state
it received until the Max-Age of that state expires. This is illustrated
in {{blocknotif}}, where the client is
not informed that an observed lock has been unlocked. If the blocked
notification was sent in a Confirmable message and the attacker also
blocks its retransmissions, the server in addition removes the client from the
list of observers ({{Section 4.5 of RFC7641}}) and stops sending
notifications, without the client being informed.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.01 (GET)
   | GET   |       |     Token: 0x4a
   |       |       |   Observe: 0 (register)
   |       |       |  Uri-Path: lock
   |       |       |
   |<--------------+      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x4a
   |       |       |   Observe: 12
   |       |       |   Max-Age: 60
   |       |       |   Payload: 1 (Locked)
   |       |       |
     .....   .....
   |       |       |
   |       X <-----+      Code: 2.05 (Content)
   |       |  2.05 |     Token: 0x4a
   |       |       |   Observe: 44
   |       |       |   Max-Age: 60
   |       |       |   Payload: 0 (Unlocked)
   |       |       |
~~~~
{: #blocknotif title='Blocking a notification' artwork-align="center"}

An attacker can also delay a notification and deliver it at a later time of
its choosing. The client cannot tell when a notification was sent and
counts its age from the time it was received. The client therefore takes a
delayed notification to describe the current state, and keeps doing so
until its Max-Age expires, although it describes an earlier state.
As all notifications are responses to the same registration request, the
binding of a response to its request does not show how old a notification
is; {{Section 7.3 of RFC8613}} notes that the freshness of notifications
gets weaker with time.

Whether a delayed notification can even replace a newer one that the
client has already received depends on the security protocol. With OSCORE,
the client considers the notification with the highest Partial IV the
freshest, regardless of the order of arrival
({{Section 4.1.3.5.2 of RFC8613}}), and over a reliable transport,
notifications are delivered in the order in which they were sent
({{Section 7.1 of RFC8323}}); in both cases, an older notification cannot
replace a newer one. With DTLS, the client orders notifications by the
value of the Observe option as specified in {{Section 3.4 of RFC7641}}.
According to these rules, a notification that arrives more than 128
seconds after the freshest notification received so far is considered to
be newer, whatever the value of its Observe option. An attacker that
withholds a notification, blocks the messages to the client for more than
128 seconds, and then delivers the withheld notification while its DTLS
record is still accepted (i.e., it is inside the replay window and belongs
to the current epoch) makes the client replace a newer state with an older
one. The attack is illustrated in {{replacenotif}}, where the client ends
up believing that the lock is locked while it is in fact unlocked.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.01 (GET)
   | GET   |       |     Token: 0x4a
   |       |       |   Observe: 0 (register)
   |       |       |  Uri-Path: lock
   |       |       |
   |<--------------+      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x4a
   |       |       |   Observe: 12
   |       |       |   Payload: 0 (Unlocked)
   |       |       |
   |       @ <-----+      Code: 2.05 (Content)
   |       |  2.05 |     Token: 0x4a
   |       |       |   Observe: 44
   |       |       |   Payload: 1 (Locked)
   |       |       |
   |<--------------+      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x4a
   |       |       |   Observe: 45
   |       |       |   Payload: 0 (Unlocked)
   |       |       |
     ..... more than 128 seconds .....
   |       |       |
   |<------@       |      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x4a
   |       |       |   Observe: 44
   |       |       |   Payload: 1 (Locked)
   |       |       |
~~~~
{: #replacenotif title='Replacing a newer notification with an older one' artwork-align="center"}

Applicability: Blocking and delaying notifications applies to DTLS, TLS,
and OSCORE. Replacing a newer notification with an older one applies to
DTLS only.

Remedy: {{RFC7641}} requires the server to indicate with the Max-Age option
for how long it is acceptable that the observed state and the actual state
differ, and requires the client not to use a notification after its Max-Age
expires. Max-Age thus limits the time during which a blocked notification
goes unnoticed, and the server needs to choose a value that is not longer
than the time for which the application can tolerate acting on an old
state. When the Max-Age expires without a new notification, the client
needs to treat the state as unknown, as described in {{blocking}}, and can
register again; over reliable transports, the client can instead check the
connection with a Ping ({{Section 7.3 of RFC8323}}). Max-Age does not help
against delayed notifications, as the client cannot tell when a
notification was sent. What limits their effect is a new request: a
response that is bound to its request ({{resdelay}}) is not older than that
request, which is why {{Section 7.3 of RFC8613}} recommends that a client
registers again at regular intervals. With DTLS, a client that registers
again with the same Token still accepts withheld notifications from before
the new registration. Such a client can exclude them by registering with a
new Token and no longer accepting notifications with the old one, or by
establishing a new DTLS session, when it has not received a notification
for more than 128 seconds.

##  The Response Delay and Mismatch Attack {#resdelay}

The following attack can be performed if a CoAP implementation
that does not follow the updated client Token processing specified in {{Section 4.2 of RFC9175}} is
used with a security protocol where the response is not bound to the request
in any way except by the CoAP Token. This would include most general security protocols, such
as DTLS, TLS, and IPsec, but not OSCORE. CoAP {{RFC7252}} uses a
client-generated Token that the server echoes to match responses to
requests, but does not give any guidelines for the use of Tokens with DTLS
and TLS; it only recommends, rather than requires, that the Tokens
currently "in use" be unique. In HTTP/1.1 over TLS, this type of binding is assured by the ordered
and reliable delivery, together with the requirement that the server sends
responses in the same order that the requests were received.

The attacker performs the attack by delaying delivery of a response
until the client sends a request with the same Token; the response will then be
accepted by the client as a valid response to the later request. If CoAP
is used over a reliable and ordered transport such as TCP with TLS, no messages
can be delivered before the delayed message. If CoAP is used over an unreliable
and unordered transport such as UDP with DTLS, other messages can be delivered
before the delayed message as long as the delayed packet is delivered inside
the replay window. Note that mismatches can also happen for reasons
other than a malicious attacker, e.g., delayed delivery or a server sending notifications
to an uninterested client.

The attack can be performed by an attacker on the wire, or an attacker simultaneously
recording what the server transmits while at the same time jamming the client.
As (D)TLS encrypts the Token, the attacker needs to predict when the Token is reused.
How hard that is depends on the CoAP library, but some implementations are known
to use the zero-length Token as much as possible and others let the application choose the
Token. If the response is a "piggybacked response", the client may additionally check
the Message ID and drop the response on mismatch. That does not make the attack impossible,
but lowers the probability of success.

The response delay and mismatch attack is illustrated in {{delayresPUT}}.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x77
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   |       @ <-----+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x77
   |       |       |
     .....   .....
   |       |       |
   +-----> X       |      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x77
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 1 (Lock)
   |       |       |
   |<------@       |      Code: 2.04 (Changed)
   |  2.04 |       |     Token: 0x77
   |       |       |
~~~~
{: #delayresPUT title='Delaying and mismatching response to PUT' artwork-align="center"}

Taking a lock as an example once again, the security consequences may
be severe, as the client receives a response message likely to be interpreted
as confirmation of a locked door, while the received response message is
in fact confirming an earlier unlock of the door. As the client is likely
to leave the (believed to be locked) door unattended, the attacker may enter
the home, enterprise, or car protected by the lock.

The same attack may be performed on sensors. As illustrated in {{delayresGET}}, an attacker may convince the client
that the lock is locked, when it in fact is not. The "Unlock" request
may also be sent by another client authorized to control the lock.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.01 (GET)
   | GET   |       |     Token: 0x77
   |       |       |  Uri-Path: lock
   |       |       |
   |       @ <-----+      Code: 2.05 (Content)
   |       |  2.05 |     Token: 0x77
   |       |       |   Payload: 1 (Locked)
   |       |       |
   +-------------->|      Code: 0.03 (PUT)
   | PUT   |       |     Token: 0x34
   |       |       |  Uri-Path: lock
   |       |       |   Payload: 0 (Unlock)
   |       |       |
   |       X <-----+      Code: 2.04 (Changed)
   |       |  2.04 |     Token: 0x34
   |       |       |
   +-----> X       |      Code: 0.01 (GET)
   | GET   |       |     Token: 0x77
   |       |       |  Uri-Path: lock
   |       |       |
   |<------@       |      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x77
   |       |       |   Payload: 1 (Locked)
   |       |       |
~~~~
{: #delayresGET title='Delaying and mismatching response to GET' artwork-align="center"}

As illustrated in {{delayresother}}, an attacker may even mix
responses from different resources as long as the two resources share
the same (D)TLS connection on some part of the path towards the
client. This can happen if the resources are located behind a common
gateway, or are served by the same CoAP proxy. An on-path attacker
(not necessarily a (D)TLS endpoint such as a proxy) may, e.g., deceive a
client that the living room is on fire by responding with an earlier
delayed response from the oven (temperatures in degrees Celsius).

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|      Code: 0.01 (GET)
   | GET   |       |     Token: 0x77
   |       |       |  Uri-Path: oven/temperature
   |       |       |
   |       @ <-----+      Code: 2.05 (Content)
   |       |  2.05 |     Token: 0x77
   |       |       |   Payload: 225
   |       |       |
     .....   .....
   |       |       |
   +-----> X       |      Code: 0.01 (GET)
   | GET   |       |     Token: 0x77
   |       |       |  Uri-Path: livingroom/temperature
   |       |       |
   |<------@       |      Code: 2.05 (Content)
   |  2.05 |       |     Token: 0x77
   |       |       |   Payload: 225
   |       |       |
~~~~
{: #delayresother title='Delaying and mismatching response from other resource' artwork-align="center"}

Applicability: The attack applies to DTLS and TLS, and to other security
protocols that do not bind a response to its request, such as IPsec. It
does not apply to OSCORE, which cryptographically binds each response to
its request.

Remedy: {{Section 4.2 of RFC9175}} formally updates the client Token processing for CoAP {{RFC7252}}.
Using a CoAP implementation that follows the updated processing completely mitigates the attack.





## The Request Fragment Rearrangement Attack {#fragment}

The attack scenarios in this section show that the request delay and selective blocking attacks can
be
used against block-wise transfers {{RFC7959}} to cause unauthorized operations to be
performed on the server, and responses to unauthorized operations to be
mistaken for responses to authorized operations.
The combination of these attacks is described as a separate attack because
it makes the request delay attack
relevant to systems that are otherwise not time-dependent and
could therefore otherwise disregard the request delay attack.

This attack works even if the individual request/response pairs are encrypted,
authenticated, and protected against the response delay and mismatch attack,
provided the attacker is on the network path and can correctly guess which
operations the respective packets belong to.

Applicability: The attacks can be performed on any security protocol where the attacker can
delay the delivery of a message unnoticed. This includes DTLS, IPsec, and most OSCORE
configurations. The attacks do not work on TCP with TLS or OSCORE (with
TLS-like sequence number handling) as in these cases no messages can be
delivered before the delayed message.

This section primarily concerns itself with the regular block-wise mechanism defined in {{RFC7959}}.
The special-purpose Q-Block mechanism of {{RFC9177}}
already mandates the corresponding mitigations: a client using the Q-Block1 option has to include a Request-Tag option
({{Section 4.3 of RFC9177}}), and all payloads of a Q-Block2 response body carry the same ETag ({{Section 4.4 of RFC9177}}).

### Completing an Operation with an Earlier Final Block {#fragment-earlierfinal}

In this scenario (illustrated in {{promotevaljean}}), blocks from two
operations on a POST-accepting resource are combined to make the
server execute an action that was not intended by the authorized
client. This works only if the client attempts a second operation
after the first operation failed (due to what the attacker made appear
like a network outage) within the replay window. The client does not
receive a confirmation of the second operation either, but, by the
time the client acts on that, the server has already executed the
unauthorized action.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-------------->|    POST "incarcerate" (Block1: 0, more to come)
   |       |       |
   |<--------------+    2.31 Continue (Block1: 0 received, send more)
   |       |       |
   +-----> @       |    POST "valjean" (Block1: 1, last block)
   |       |       |
   +-----> X       |    All retransmissions dropped
   |       |       |

(Client: Odd, but let's go on and promote Javert)

   |       |       |
   +-------------->|    POST "promote" (Block1: 0, more to come)
   |       |       |
   |       X <-----+    2.31 Continue (Block1: 0 received, send more)
   |       |       |
   |       @------>|    POST "valjean" (Block1: 1, last block)
   |       |       |
   |       X <-----+    2.04 Valjean Promoted
   |       |       |
~~~~
{: #promotevaljean title='Completing an operation with an earlier final block'}

Remedy: If a client starts new block-wise operations on a security
context that has lost packets, it needs to label the fragments in
such a way that the server will not mix them up.

A mechanism to that effect is described as Request-Tag
{{RFC9175}}. Had it been in place in the
example and used for body integrity protection ({{Section 3.5.1 of RFC9175}}), the client would have
set the Request-Tag option in the "promote" request.
Depending on the server's capabilities and setup, one of three
outcomes could have occurred:

1. The server could have processed the reinjected POST "valjean" as belonging
   to the original "incarcerate" block; that is the expected case when the server
   can handle simultaneous block transfers.

1. The server could respond 5.03 (Service Unavailable), including a Max-Age option
   indicating how
   long it prefers not to take any requests that force it to overwrite the state
   kept for the "incarcerate" request.

1. The server could decide to drop the state kept for the
   "incarcerate" request and process the "promote"
   request. The reinjected POST "valjean" will then fail with 4.08
   (Request Entity Incomplete), indicating that the server does not have
   the start of the operation anymore.

In none of these cases is the reinjected block combined with the "promote"
operation. As the Request-Tag option is elective, no fourth outcome in which
the server rejects the option needs to be considered: a server that does not
implement the option treats operations with differing Request-Tag values as
unmatchable ({{Section 3.6 of RFC9175}}).



### Injecting a Withheld First Block

If the first block of a request is withheld by the attacker for later use,
it can be used to have the server process a different request body than
intended by the client. Unlike in the previous scenario, it will return a
response based on that body to the client.

Again, a first operation (that would go like "Girl stole
apple. What shall we do with her?" – "Set her free.") is aborted by
the attacker, and a part of that operation is later used in a different
operation to prime the server for responding leniently to another
operation that would originally have been "Evil Queen poisoned apple. What
shall we do with her?" – "Lock her up." The attack is illustrated in
{{freethequeen}}.


~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-----> @       |    POST "Girl stole apple. Wh"
   |       |       |        (Block1: 0, more to come)

(Client: We'll try that one later again; for now, we have something
more urgent:)

   |       |       |
   +-------------->|    POST "Evil Queen poisoned apple. Wh"
   |       |       |        (Block1: 0, more to come)
   |       |       |
   |       @ <-----+    2.31 Continue (Block1: 0 received, send more)
   |       |       |
   |       @------>|    POST "Girl stole apple. Wh"
   |       |       |        (Block1: 0, more to come)
   |       |       |
   |       X <-----+    2.31 Continue (Block1: 0 received, send more)
   |       |       |
   |<------@       |    2.31 Continue (Block1: 0 received, send more)
   |       |       |
   +-------------->|    POST "at shall we do with her?"
   |       |       |        (Block1: 1, last block)
   |       |       |
   |<--------------+    2.04 "Set her free."
   |       |       |        (Block1: 1 received, this is the result)
~~~~
{: #freethequeen title='Injecting a withheld first block'}

The remedy described in {{fragment-earlierfinal}} also works for this case.
Note that merely requiring that blocks of an operation should have incrementing sequence numbers
would be insufficient to remedy this attack.

### Attack Difficulty

The success of any fragment rearrangement attack has multiple prerequisites:

* A client sends different block-wise requests that are only distinguished by their content.

  This is generally rare in typical CoRE applications,
  but can happen when the bodies of FETCH requests {{RFC8132}} exceed the fragmentation threshold,
  or when SOAP patterns are emulated.

* A client starts later block-wise operations after an earlier one has failed.

  This happens regularly as a consequence of operating in a low-power and lossy network:
  Losses can cause operations to fail (especially when the network is unavailable for a time exceeding the "few expected round-trip times" that server state may be limited to per {{Section 1 of RFC7959}}),
  and the cost of reestablishing a security context is an incentive to continue using the existing one after such a failure.

* The attacker needs to be able to determine which packets contain which fragments.

  This can be achieved by an on-path attacker by observing request timing,
  or simply by observing request sizes in the case when a body is split into precisely two blocks.

It is *not* a prerequisite that the resulting misassembled request body is syntactically correct:
As the server erroneously expects the body to be integrity protected from an authorized source,
it might be using a parser not suitable for untrusted input.
Such a parser might crash the server in extreme cases,
but might also produce a valid but incorrect response to the request the client associates the response with.
Note that many constrained applications aim to minimize traffic and thus employ compact data formats;
that compactness leaves little room for syntactically invalid messages.

The attack is easier if the attacker has control over the request bodies
(which would be the case when a trusted proxy validates the attacker's authorization to perform two given requests,
and an attacker on the path between the proxy and the server recombines the blocks to a semantically different request).
Attacks of that shape can easily result in reassembled bodies chosen by the attacker,
but no services are currently known that operate in this way.

Summarizing,
it is unlikely that an attacker can perform any of the fragment rearrangement attacks on any given system --
but given the diversity of applications built on CoAP, it is easy to imagine that individual applications would be vulnerable.
As block-wise transfer is a basic feature of CoAP and its details are sometimes hidden behind abstractions or proxies,
application authors cannot be expected to design their applications with these attacks in mind,
and mitigation on the protocol level is prudent.

##  The Response Block Mixing Attack {#block2}

The request fragment rearrangement attack ({{fragment}}) concerns request bodies transferred using the Block1
option. A related attack is possible on response bodies transferred
using the Block2 option; unlike the request fragment rearrangement attack,
it does not require that the requests themselves are sent block-wise. As specified in {{Section 2.4 of RFC7959}}, a client retrieves
the remaining blocks of a response by sending further requests with the
same options as the initial request and a Block2 option; these further
requests do not carry the request payload (see the examples in
{{Section 3.3 of RFC7959}}). {{RFC7959}} notes that the Block2 option
provides no way for a single endpoint to perform multiple concurrently
proceeding block-wise response transfers on the same resource, and that a
server may identify a sequence of requests by the requesting endpoint and
the URI. If a server holds block-wise
responses to two requests that were sent to the same resource with the
same options and that differ only in their request payload (e.g., two
FETCH or POST requests), it has no means to determine which of the two
responses a request for a subsequent block refers to.

A client can avoid this situation by not sending such requests
concurrently. However, an on-path attacker that delays a request can make
two requests that the client sent one after the other be processed by
the server in reverse order, as illustrated in {{block2mix}}. The client
has given up on its first request (A) and expects only the response to
its second request (B). The attack requires that the server answer the request
for the next block from the response to A, which a server does if it keeps only
the state of the request it processed last. The client
then assembles a response body from blocks of two different responses.
Like the request fragment rearrangement attack, this requires that the delayed request is
delivered inside the replay window and that the client continues to use
the security context after a request has failed.

~~~~ aasvg
Client    Foe    Server
   |       |       |
   +-----> @       |    FETCH "A" (Token: 0x01)
   |       |       |
   +-----> X       |    All retransmissions dropped
   |       |       |

(Client: Request A failed; let's go on with request B)

   |       |       |
   +-------------->|    FETCH "B" (Token: 0x02)
   |       |       |
   |<--------------+    2.05 (Token: 0x02, Block2: 0, more to come)
   |       |       |        first block of response to B
   |       |       |
   |       @------>|    FETCH "A" (Token: 0x01)
   |       |       |
   |       X <-----+    2.05 (Token: 0x01, Block2: 0, more to come)
   |       |       |        first block of response to A
   |       |       |
   +-------------->|    FETCH (Token: 0x03, Block2: 1)
   |       |       |
   |<--------------+    2.05 (Token: 0x03, Block2: 1, last block)
   |       |       |        second block of response to A
~~~~
{: #block2mix title='Mixing blocks of responses to two requests'}

Applicability: The attack applies to DTLS and most OSCORE
configurations. It does not apply to TCP with TLS or to OSCORE with
TLS-like sequence number handling, as in these cases no messages can be
delivered before the delayed message.

Remedy: {{Section 2.4 of RFC7959}} recommends that a server include an
ETag option in each response of a block-wise transfer of a changing
resource and requires a client to compare the ETag options of the blocks
it reassembles. {{Section 3.8 of RFC9175}} strengthens this: a server that
uses the Block2 option is required to also use the ETag option and not to
use the same ETag value for different representations. When the two response bodies carry
different ETag values, the client can detect that a block does not belong to the
response it is assembling, and fails the operation instead of delivering
a mixed body to the application. This detects the mix-up but does not
enable the server to select the right response. Requests that
are sent using the Block1 option are distinguished by their Request-Tag,
which is carried over into the Block2 phase ({{Section 3.4 of RFC9175}}).
For concurrent transfers, {{Section 2.4 of RFC7959}} suggests as a
workaround that the client vary the cache key, e.g., by varying a
proxy-safe elective option. The Request-Tag option has these properties,
but {{RFC9175}} describes its use only for block-wise request operations,
and a client cannot in
general know in advance whether the response to a request that fits into
a single message will be block-wise. A client
that cannot rule this out can refrain from issuing further requests of
this kind on the same security context until the failed request can no
longer be delivered, e.g., because it has left the replay window; as
described in {{Appendix B of RFC9175}} for the Request-Tag option, this
can be achieved by advancing the OSCORE sequence number, which takes effect
once a request carrying the increased sequence number has been processed by
the server, or by establishing a new DTLS session.

##  The Relay Attack {#relay-attack}

Yet another type of attack can be performed in deployments where actuator
actions are triggered automatically based on proximity and without any user
interaction, e.g., a car (the client) constantly polling for the car key (the
server) and unlocking both doors and engine as soon as the car key responds.
An attacker (or pair of attackers) may simply relay the CoAP messages out-of-band,
using, for example, some other radio technology. By doing this, the actuator
(i.e., the car) believes that the server (i.e., the car key) is close by and performs actions
based on that false assumption. The attack is illustrated in
{{relay}}. In this example, the car is using an application-specific
challenge-response mechanism transferred as CoAP payloads. Note that
the attacker does not need to break the security protocol or the
challenge-response mechanism; all messages are authentic and fresh.


~~~~ aasvg
Client    Foe        Foe    Server
   |       |          |       |
   +------>| ........ +------>|      Code: 0.02 (POST)
   | POST  |          | POST  |     Token: 0x3a
   |       |          |       |  Uri-Path: lock
   |       |          |       |   Payload: JwePR2iCe8b0ux (Challenge)
   |       |          |       |
   |<------+ ........ |<------+      Code: 2.04 (Changed)
   |  2.04 |          |  2.04 |     Token: 0x3a
   |       |          |       |   Payload: RM8i13G8D5vfXK (Response)
   |       |          |       |
~~~~
{: #relay title='Relay attack (the client is the actuator)' artwork-align="center"}

The consequences may be severe and, in the case of a car, lead to the attacker
unlocking and driving away with the car, an attack that unfortunately
happens in practice.

Applicability: The attack applies to DTLS, TLS, and OSCORE, as well as to
any other security protocol; it is not specific to CoAP.

Remedy: Getting a response over a short-range radio cannot be taken as
proof of proximity and can therefore not be used to take actions based on
such proximity. Any automatically triggered mechanism relying on proximity
needs to use other, stronger mechanisms to establish proximity. The round-trip
time can be used to bound the distance to the other endpoint based on the speed
of light, but only if it is measured with sufficient precision at a layer where
the processing delay is bounded; at the application layer, the processing delay
and its variation are typically far larger than the time of flight. A short
nominal radio range, such as NFC, does not by itself establish proximity, as an
attacker can relay the exchange using its own antennas. Another option is to
include geographical coordinates (from, e.g., GPS) in the messages and calculate
proximity based on these, but in this case the location measurements need to be
very precise and the system needs to make sure that an attacker cannot
influence the location estimation. Some types of global navigation satellite
system (GNSS) receivers are vulnerable to spoofing attacks.


# Security Considerations

The whole document can be seen as security considerations for CoAP.
It does not specify any new protocol mechanisms and therefore does not
introduce any new security considerations beyond those of the
specifications it discusses; the security considerations of
{{RFC7252}}, {{RFC7959}}, {{RFC8613}}, and {{RFC9175}} apply.

The attacks described in this document assume that CoAP is protected by a
security protocol and that the attacker does not know the keys used. They
show that confidentiality, data origin authentication, integrity
protection, and replay protection do not by themselves provide
availability or the binding of data to other data, to space, or to time.
The remedies are only effective if they are actually deployed. In
particular, the Echo and Request-Tag options are not used by default,
and an application needs to determine which of its requests require
freshness or body integrity. The list of attacks in this document is not
exhaustive; other attacks, such as traffic analysis based on message
sizes and timing or the amplification attacks discussed in
{{I-D.irtf-t2trg-amplification-attacks}}, also need to be considered when
deploying CoAP.


# IANA Considerations

This document has no actions for IANA.

--- back

# Change log
{: removeInRFC="true"}

Changes from -06 to -07:

* Corrected "four outcomes" to "three outcomes" in the Request-Tag discussion and explained why a rejection of the option is not a fourth outcome (addresses issue #10).
* Added a section on the response block mixing attack on block-wise responses (Block2) (addresses issue #3).
* The updated client Token processing is specified in RFC 9175, not RFC 7252.
* The request fragment rearrangement attack is not applicable to TLS; aligned the Introduction with the attack description.
* In the relay attack, the car (client) is deceived about the proximity of the key (server), not of the client.
* RFC 7252, RFC 7959, and RFC 9175 are now normative references (PR #12).
* Added a section on blocking and delaying Observe notifications, including the replacement of a newer notification by an older one with DTLS, with figures for both.
* Clarified that only accepting messages in order (a replay window of length zero) is not the specified behavior for DTLS 1.2.
* Each attack now states its applicability and remedy in the same form.
* Expanded the remedy for the selective blocking attack, noting that an acknowledgement confirms reception and not the outcome of the operation.
* Stated the server behavior that the response block mixing attack requires, and that advancing the OSCORE sequence number takes effect only once a request carrying the increased number has been processed.
* Stated that amplification attacks and group communication are out of scope.
* Corrected the proximity mechanisms in the remedy for the relay attack: a short nominal radio range such as NFC does not establish proximity, and a round-trip time bounds the distance only if measured where the processing delay is bounded.
* Clarified that only proxies terminating the security association can read the complete CoAP message.
* Shortened the Abstract and the opening of the Attacks section.
* Expanded the Security Considerations.
* Use section-specific references to RFC 9175 and RFC 9177.
* The default replay window length of 64 applies to DTLS 1.2 (RFC 6347); DTLS 1.3 (RFC 9147) leaves the window size to the receiver. Added RFC 6347 as a reference.
* Grounded the response block mixing attack in RFC 7959 (Sections 2.4 and 3.3) and corrected the quotation from RFC 7959.
* Clarified "TLS-like sequence number handling" for OSCORE with a reference to Section 7.4 of RFC 8613.
* Updated the TLS 1.3 reference from RFC 8446 to RFC 9846, which obsoletes it.
* In the "withheld first block" figure, the response to the POST request is 2.04, not 2.05.
* Added RFC 8132 (FETCH) as a reference and completed the NIST SP 800-207 reference.
* The ordering argument for HTTP applies to HTTP/1.1.
* Shortened the authors' postal addresses to the country.
* Set working group, area, and keywords.
* Editorial changes.

Changes from -05 to -06:

* Keep alive

Changes from -04 to -05:

* Updated reference to EDHOC which is now RFC 9528

Changes from -03 to -04:

* Rewritten abstract

Changes from -02 to -03:

* Renamed "Blocking Attack" to "Selective Blocking Attack", and clarified.
* Emphasize selectiveness of delay attack.
* Acknowledge that response-delay-and-mismatch is mitigated with the new token processing rules.
* Acknowledge that fragment rearrangement is mitigated with Request-Tag option, as mandatory for Q-Block.
* Point to DoS mitigation in t2trg-amplification-attacks.
* Point to NIST requirements on zero trust principles (NIST-ZT).
* Update acknowledgements.
* Editorial changes.

# Acknowledgements
{: numbered="false"}

The authors would like to thank
{{{Carsten Bormann}}},
{{{Mohamed Boucadair}}},
{{{Klaus Hartke}}},
{{{Jaime Jiménez}}},
{{{Ari Keränen}}},
{{{Matthias Kovatsch}}},
{{{Achim Kraus}}},
{{{Sandeep Kumar}}},
{{{András Méhes}}},
and
{{{Jon Shallow}}}
for their valuable comments and feedback.

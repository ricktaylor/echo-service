---

title: BPv7 Echo Service
abbrev: BPEcho
category: std
ipr: trust200902

docname: draft-ietf-dtn-echo-service-latest
submissiontype: IETF  # also: "independent", "editorial", "IAB", or "IRTF"
number:
date:
consensus: true
v: 3
area: Internet
workgroup: Delay/Disruption Tolerant Networking
keyword:

- DTN
- BPv7
- Bundle Protocol
- Echo
venue:
  group: Delay/Disruption Tolerant Networking
  type: Working Group
  mail: dtn@ietf.org
  arch: https://mailarchive.ietf.org/arch/browse/dtn/
  github: ricktaylor/echo-service
  latest: https://ricktaylor.github.io/echo-service/draft-ietf-dtn-echo-service.html

author:

- fullname: Rick Taylor
  organization: Aalyria Technologies
  email: rtaylor@aalyria.com

normative:

informative:

--- abstract

An echo service receives bundles at a well-known endpoint and replies with a response bundle that returns the payload to the originator, letting operators verify end-to-end connectivity and measure round-trip time in Bundle Protocol Version 7 (BPv7) networks. Echo services are already widely deployed, but existing implementations differ in detail and answer on different service numbers. This document specifies the behavior they share, gives operational and security guidance for deploying an echo service, offers guidance for the ping clients that use it, and requests IANA registration of a well-known ipn service number.

--- middle

# Introduction

Delay-Tolerant Networks (DTNs) present unique challenges for network diagnostics. Unlike traditional IP networks, where ICMP Echo (ping) {{?RFC792}} provides immediate feedback, DTN bundles might traverse store-and-forward paths with significant delays. Nevertheless, the ability to verify end-to-end connectivity and measure round-trip time remains essential for network operators.

Echo services meet that need in Bundle Protocol Version 7 {{!RFC9171}} networks today. They have been implemented independently and interoperate in practice, but they answer on differing service numbers and differ in detail, so a diagnostic tool cannot rely on finding the same behavior at a given endpoint.

This document specifies the behavior that those echo services share. An echo service receives bundles at a well-known endpoint and replies to each with a single response bundle that returns the payload to the originator, unless the rules in {{when-a-response-is-sent}} or local policy say otherwise. Since such a service answers anyone who can reach it, the document also covers how to operate one and how to keep it from being misused. It requests IANA registration of a well-known service number, so that diagnostic tools such as ping clients can expect to find the same service, behaving the same way, on any node.

The echo service is intentionally simple: it does not interpret requests and performs no special processing beyond returning each one to its originator. Defining the response bundle as a wire contract rather than an internal mechanism lets independent implementations interoperate regardless of whether the echo service is built into the Bundle Protocol Agent (BPA) or runs as an ordinary application.

This document does not set out to design a new diagnostic protocol. Some limitations of existing echo services are therefore documented, with mitigations, rather than removed. In particular, an echo service can recognize a response only by its source, so loops between echo services cannot be ruled out entirely ({{reflection-and-amplification}}).

# Conventions and Terminology

{::boilerplate bcp14-tagged}

This document uses terminology from the Bundle Protocol Version 7 specification {{!RFC9171}}.

Echo Service:
: A Bundle Protocol service that returns each request to its originator as a response.

Request:
: An application data unit (ADU) delivered ({{!RFC9171, Section 3.1}}) to an echo service at one of its echo service endpoints.

Request Bundle:
: The bundle that carries a request as its payload, addressed to an echo service endpoint.

Response:
: The ADU that an echo service sends in reply to a request: a byte-for-byte copy of that request ({{payload-block}}).

Response Bundle:
: The new bundle, sourced by the echo service's BPA, that carries a response as its payload; {{response-bundle}} defines its content.

Requests and responses are the units of the echo service's behavior; request bundles and response bundles are named where the content or processing of the bundle itself matters. The source or destination of a request or response is that of the bundle that carries it.

# Echo Service Specification

## Service Endpoint

An echo service registers to receive requests at one or more endpoint identifiers. The well-known endpoint is ipn-scheme service number TBD1 ({{iana-considerations}}) on any node; for example, `ipn:977000.2.TBD1` represents the echo service on node number 2 of allocator 977000.

An implementation MUST support registering the echo service at the well-known endpoint, where its node has an ipn-scheme node ID, and SHOULD register it there by default, so that clients can reach it without out-of-band configuration. It MAY also support private or alternative endpoints, which clients must learn of by other means.

## Request Delivery {#request-delivery}

A request bundle is received and processed by the echo service's local BPA like any other bundle destined for one of its endpoints: the BPA processes its extension blocks, applies local security policy, reassembles it if it arrived as fragments, and delivers the request to the echo service ({{!RFC9171, Section 5.7}}).

Where the echo service is built into the BPA, or receives request bundles whole, it can perform some of this processing itself: for example, it can act on behalf of its BPA as the security acceptor ({{!RFC9172, Section 1.4}}) for a Block Confidentiality Block (BCB) that protects the request bundle's payload. The request it acts on is the same either way.

The echo service therefore receives the request, together with delivery metadata from the request bundle ({{!RFC9171, Section 3.1}}): its source node ID and destination EID, and, as far as the BPA makes them available, its bundle processing control flags, lifetime, age, and report-to EID. The echo service uses this metadata only to decide whether to respond ({{when-a-response-is-sent}}) and to set the primary block of the response bundle ({{primary-block}}). It has no other use for the request bundle, and in particular none for its extension blocks.

To apply the rules in {{when-a-response-is-sent}}, the echo service needs at least the request bundle's source node ID and destination EID, and whether the request is an administrative record. Where the BPA does not make the last of these available to the echo service, the BPA applies that check itself, and does not deliver an administrative record to an echo service endpoint.

## The Response Bundle {#response-bundle}

When an echo service receives a request, it responds as specified in this section. When it responds ({{when-a-response-is-sent}}), it MUST request transmission of exactly one response bundle conforming to these rules ({{!RFC9171, Section 5.2}}), and MUST NOT emit more than one response per request.

The response bundle is a new bundle, sourced by the echo service's BPA, whether the echo service runs as an application or is built into the BPA. It is constructed and processed under {{!RFC9171}} (and, where security is applied, {{!RFC9172}}) like any other bundle that BPA sources, and this document does not restate those rules. The rules in this section constrain only what the echo service supplies for that new bundle: the values of certain primary block fields, which it takes from the delivery metadata of the request ({{request-delivery}}), and its payload, which is the response.

### When a Response Is Sent {#when-a-response-is-sent}

An echo service MUST NOT respond to a request whose source is the null endpoint ID, as no return path exists ({{!RFC9171, Section 4.2.3}}).

An echo service MUST NOT respond to a request that is an administrative record (that is, when the request bundle's "ADU is an administrative record" flag is set), to avoid reflecting status reports and the bundle loops that could result.

An echo service MUST NOT respond to a request whose source is an echo service endpoint. For this purpose, it MUST treat as an echo service endpoint any ipn-scheme EID with the well-known echo service number ({{iana-considerations}}), any EID at any node whose service number or demux is that of an endpoint at which the echo service is itself registered, and any EID that it is configured to recognize as an echo service endpoint, such as service number 7 where legacy echo services are deployed.

Only an echo service sources bundles from an echo service endpoint, and then only response bundles, so a request from one is really a response, usually elicited by a request whose source was forged. Answering it would set the two echo services exchanging responses with each other indefinitely. Recognizing an echo service's own service numbers and demuxes stops such an exchange, with no configuration, between echo services that share a number, as echo services across the nodes of a deployment commonly do.

Unless configured otherwise, an echo service SHOULD NOT respond to a request whose request bundle's payload was protected by a BCB: the response would return the decrypted request under only the BPA's own outbound policy, and could be used to decrypt captured bundles ({{sec-bpsec}}). Where the echo service cannot tell whether the request bundle's payload was protected, the BPA can apply this rule before delivery ({{ops-policy}}).

An echo service MAY also decline to respond to a request as a matter of local policy, for example to enforce access restrictions or rate limits ({{ops-policy}}).

An echo service MUST NOT generate bundles other than response bundles. Other services registered with the same BPA MUST NOT use an echo service endpoint as the source of bundles they originate.

### Primary Block {#primary-block}

The primary block of the response bundle MUST be set as follows. Where these rules take a value from the request bundle, it is from the delivery metadata ({{request-delivery}}); this is the only respect in which the response bundle depends on the request bundle.

Destination:
: MUST be set to the source node ID of the request bundle.

Source:
: If the request bundle was addressed to a singleton endpoint, MUST be set to that echo service endpoint ID; where the echo service is registered at more than one endpoint (for example, both an `ipn` and a `dtn` endpoint), this is the specific endpoint to which the request bundle was addressed. If the request bundle was addressed to a non-singleton endpoint, which cannot serve as the source of a bundle, MUST be set to the responding node's well-known echo service endpoint: the ipn-scheme EID with the well-known echo service number ({{iana-considerations}}) at that node ({{ops-non-singleton}}).

Creation Timestamp:
: An echo service MUST NOT reuse the request bundle's creation timestamp; the response bundle is assigned its own, as for any other bundle the BPA sources.

Lifetime:
: The response bundle SHOULD be assigned a lifetime that gives it a reasonable opportunity to reach the originator. Like any other bundle the BPA sources, it is subject to the BPA's local lifetime policy, which bounds the retention cost of response bundles even when a request bundle asserts a very long lifetime. Within that bound, an echo service MAY set the response bundle's lifetime by reusing the request bundle's lifetime value, or by deriving it from the request bundle's observed transit time (its age on reception). A lifetime derived from observed transit time limits retention, but can underestimate the requirement of a return path slower than the forward path, and so benefits from a generous margin.

Report-To:
: If the response bundle requests status reports, typically because the echo service mirrors the request bundle's status-report-request flags ({{flags}}), the echo service SHOULD set the response bundle's report-to EID to that of the request bundle, so that status reports for both legs of the exchange reach the same observer. Because the request bundle and response bundle are distinct bundles, each report is then attributable to its leg by the source EID of its subject bundle. Otherwise, the report-to EID is set as for any other bundle the BPA sources.

#### Bundle Processing Control Flags {#flags}

The response bundle's bundle processing control flags are set as for any other bundle the BPA sources, except as follows.

"ADU is an administrative record":
: MUST NOT be set. The response is a copy of the request, which is not an administrative record ({{when-a-response-is-sent}}).

"Bundle must not be fragmented":
: SHOULD be copied from the request bundle, unless local policy requires otherwise. A client that sets this flag is typically measuring round-trip time or probing the largest bundle a path will carry ({{size-probing}}), and either measurement is undermined if the response bundle is fragmented on the return path.

"Acknowledgement by application is requested":
: MUST NOT be set. The response does not solicit an application acknowledgement.

Status-report-request flags ("Request reporting of bundle reception", "Request reporting of bundle forwarding", "Request reporting of bundle delivery", and "Request reporting of bundle deletion"):
: MAY be set, typically by mirroring the request bundle's flags, so that an observer can follow both legs of the exchange. These take effect together with the report-to EID (see the Report-To field above).

"Status time requested in reports":
: MAY be set, typically by mirroring the request bundle's value when the echo service mirrors the status-report-request flags, so that reports for the response bundle carry the time of the reported event whenever the requester asked for that detail.

### Payload Block

The response, carried in the payload block of the response bundle, MUST be identical, byte for byte, to the request as the echo service received it ({{request-delivery}}). An echo service MUST NOT alter, truncate, reorder, or append to the request in forming the response. Only the request is guaranteed to survive the round trip, which lets a client verify round-trip integrity by comparing the response with the request it sent.

### Extension Blocks {#extension-blocks}

The response bundle carries the extension blocks that the BPA's normal outbound bundle processing and local security policy add to any bundle it sources — for example a Bundle Age Block, Hop Count Block, Previous Node Block, or Bundle Protocol Security (BPSec) {{!RFC9172}} block — and no others. The extension blocks of the request bundle are processed by the BPA on reception and are not part of what the echo service receives ({{request-delivery}}); none of them is carried into the response bundle.

## Client Considerations

While this specification focuses primarily on the echo service, certain requirements apply to clients to ensure correct operation. This section defines those normative requirements.

### Session Disambiguation {#session-disambiguation}

When multiple clients run concurrently on the same node, each session must be distinguishable so that responses are delivered to the correct client. Multiple concurrent clients on the same node MUST use distinct source endpoint identifiers. Registration is a node's membership in an endpoint, and how applications share registrations is an implementation matter ({{!RFC9171, Section 3.3}}). Giving each concurrent client its own source endpoint lets the BPA deliver each response, by its destination, to the right client, without any session identifier in the request.

### Response Authenticity

A response bundle is an independently sourced bundle: its primary block is that of the echo service, and it is not cryptographically bound to the request bundle. A client therefore cannot use a Bundle Integrity Block (BIB) it placed on the request bundle to authenticate the response, because the response bundle is a new bundle and carries no extension block from the request bundle (see {{extension-blocks}}).

A client that requires assurance of a response's origin relies instead on the BPSec {{!RFC9172}} policy that the echo service's BPA applies to the response bundle, for example a BIB whose security source identifies the echo service's node. Such a BIB attests to the response bundle's origin, not to its content ({{sec-bpsec}}).

Alternatively, because each response is identical to its request, a client can detect modified responses, and responses forged by an attacker that has not seen the request, by validating each response against state it retained locally when sending the request; see {{payload-format}}.

### Fragmentation {#fragmentation}

Diagnostic clients SHOULD set the "bundle must not be fragmented" flag in request bundles, unless they intend to exercise fragmentation itself. Fragmentation complicates round-trip time measurement and response verification: fragments might take different paths, arrive out of order, or be lost independently. Setting this flag ensures the request bundle either traverses the network intact or is dropped, providing cleaner diagnostic results. An echo service normally copies the flag to the response bundle ({{flags}}), so the same holds for the return path. Setting the flag also makes it possible to probe the largest bundle a path will carry; see {{size-probing}}.

# Operational Considerations {#ops}

An echo service is a diagnostic tool, and whether a given request should be answered depends on the network in which it operates: the same request can be a legitimate connectivity check in one deployment and reconnaissance or a reflection attempt in another. This document therefore does not enumerate the conditions under which an echo service responds. Instead, it requires that those conditions be under the control of the operator, and describes the considerations an operator weighs.

## Enabling and Restricting the Echo Service {#ops-policy}

An implementation MUST provide a means for the operator to disable the echo service, and a means to limit the responses it sends, both by restricting which requests it answers and by rate ({{rate-limiting}}). It MUST also let the operator choose whether requests whose request bundle's payload was protected by a BCB are answered ({{when-a-response-is-sent}}, {{sec-bpsec}}), and, where the echo service propagates status-report settings onto response bundles ({{response-bundle}}), let the operator turn that propagation off.

These means can be provided by the echo service itself, by the BPA from which it receives requests, or by both. A request that the echo service declines to answer is consumed without a response ({{when-a-response-is-sent}}).

Policy can be applied at different points and at different granularities. The BPA can apply it before delivery, so that unwanted requests never reach the echo service, and the BPA is also where policy can act on the extension blocks of a request bundle, for example by discarding request bundles that carry blocks of types the BPA does not expect.

Requests can be selected by source node ID, or by a set of source EIDs, perhaps expressed as EID patterns {{?I-D.ietf-dtn-eid-pattern}}; by whether the request bundle carries a BPSec {{!RFC9172}} integrity block whose security source the BPA trusts; by the node from which the request bundle was received, where the convergence layer or a Previous Node Block identifies it; or by the echo service endpoint at which the request arrived.

Control over whether the echo service propagates the request bundle's report-to EID and status-report-request flags onto the response bundle matters because propagation lets a requester direct status reports from every node on the return path to an EID of its choosing.

Whether and how an operator applies these limits is a deployment decision. Answering every request received maximizes the diagnostic value of a well-known endpoint and simplifies interoperability testing, but exposes the echo service to the concerns described in {{security-considerations}}. In a network whose bundle sources are not otherwise authenticated, restricting the echo service to requests whose source is authenticated or otherwise trusted is particularly effective against reflection, which relies on forged sources.

## Rate Limiting {#rate-limiting}

In this document, rate limiting means declining to respond to some requests, as described in {{ops-policy}}, rather than delaying responses: a delayed response consumes storage at the echo service's BPA, and to the client it is indistinguishable from a slow return path. An echo service sends no indication to the requester that a response was withheld, because any such indication would itself be a bundle directed at a possibly spoofed source.

The limit, and how it is measured, are matters of local policy. A limit applied per source node ID bounds the traffic the echo service can direct at any one destination; a limit applied per previous node bounds the load any one neighbor can impose. Where the BPA, rather than the echo service, discards request bundles before delivery, it deletes them as specified in {{!RFC9171, Section 5.10}}; any deletion status report it generates (for example, with reason code "Traffic pared") is subject to the BPA's status-reporting policy and raises the same reflection concern.

## Missing and Multiple Responses {#ops-missing}

Because an echo service sends nothing when it declines a request, a client that receives fewer responses than it sent requests cannot tell, from the responses alone, whether a request or response was lost or expired in transit, whether a request was declined by policy or rate limiting, or whether no echo service is present at all. Loss figures reported by ping clients ({{ping-clients}}) therefore count unanswered requests, whatever the cause, not only path loss.

Status reports can narrow the ambiguity where they are available: a delivery report for a request bundle with no corresponding response indicates that the request was delivered to the echo service, and that the response was then declined or lost on the return path.

Conversely, a client can receive more than one response to a single request, and the extra responses can arise in three quite different ways. Where a request is addressed to a non-singleton endpoint, each member that answers sends its own response in its own response bundle, with its own source and creation timestamp ({{ops-non-singleton}}). These are different bundles, so duplicate suppression on the return path does not remove them, and their sources identify the responders.

Routing can also replicate the request bundle on the forward path. {{!RFC9171}} does not require a BPA to suppress duplicate bundles, so the echo service can receive more than one copy. Each copy it receives is a request in its own right, and gets its own response bundle: from the same source, but with its own creation timestamp.

Finally, the network can replicate a single response bundle on the return path, producing copies that share its source node ID and creation timestamp, which the client's BPA might or might not suppress.

In every case, each response is identical to its request, so a client matches responses to requests by content ({{payload-format}}). A ping client typically takes the round-trip time from the first response to arrive, counts the request as answered once, and reports any further responses separately.

A client that can see the source node ID and creation timestamp of each response bundle can also tell the three cases apart. Responses from different sources come from different members of a non-singleton endpoint. Responses from the same source with different creation timestamps show that the request bundle was duplicated on the forward path, and copies with the same source and creation timestamp show that a response bundle was duplicated on the return path. This makes an echo service a simple way to detect duplication along a path.

## Non-Singleton Endpoints {#ops-non-singleton}

Every ipn-scheme EID identifies a singleton endpoint ({{!RFC9758, Section 5.1}}), but other EIDs, such as dtn-scheme EIDs whose demux begins with '~' ({{!RFC9171, Section 4.2.5.1.1}}), can identify endpoints with many members. If an echo service is registered in such an endpoint, a single request elicits a response from every member that receives it. Each echo service still emits at most one response, but the number of responses in the network scales with the membership of the endpoint, reintroducing the count amplification that {{reflection-and-amplification}} otherwise rules out.

An echo service SHOULD NOT answer requests addressed to a non-singleton endpoint unless the operator has explicitly configured it to do so. When it does, the response bundle cannot be sourced from the non-singleton EID to which the request bundle was addressed, because the source of a bundle is a node ID ({{!RFC9171, Section 4.2.5.2}}).

Its source is instead the responding node's well-known echo service endpoint ({{primary-block}}). That source identifies the member that answered, which nothing else in the response bundle does; keeps the response bundles of different members distinct, since a bundle is identified by its source node ID and creation timestamp; and is recognized as an echo service endpoint by every echo service that follows this document, so a response is not itself answered ({{when-a-response-is-sent}}).

An echo service that is not also registered at its node's well-known echo service endpoint, for example because the node has no ipn-scheme node ID, SHOULD NOT answer requests addressed to non-singleton endpoints.

A client that addresses a non-singleton endpoint should therefore expect zero, one, or many responses to each request, each sourced from the well-known echo service endpoint of a responding node rather than from the EID the client addressed. Such a client matches responses to requests by content ({{payload-format}}), not by source.

## Endpoint Configuration {#ops-endpoint-config}

The well-known service number requested in {{iana-considerations}} is a default, not a requirement: as {{!RFC9758, Section 5.6}} describes, it lets a client sensibly assume where the service is operating unless configuration says otherwise. Existing deployments answer echo requests on a variety of service numbers.

Implementations SHOULD therefore allow the operator to configure the endpoints at which the echo service is registered, for example service number 7 where legacy echo services are deployed, and ping clients SHOULD allow the target endpoint to be specified in full.

For the same reason, implementations SHOULD allow the operator to configure additional EIDs that the echo service treats as echo service endpoints ({{when-a-response-is-sent}}), such as the service numbers of legacy echo services in the deployment; this limits loops between echo services that would not otherwise recognize each other ({{reflection-and-amplification}}).

## Client Source Endpoints

Ping clients need a distinct source endpoint for each concurrent session ({{session-disambiguation}}), usually for the lifetime of that session only. This document does not reserve service numbers for such transient use; a BPA that supports transient registrations can allocate them from a Private Use range of {{!RFC9758}}.

A ping client SHOULD NOT use as its source an EID that an echo service might treat as an echo service endpoint ({{when-a-response-is-sent}}): one with the well-known echo service number, with the service number or demux of the echo service it is targeting, or with a service number that legacy echo services commonly use, such as 7. Requests from such a source go unanswered.

Choosing source service numbers from the Private Use range 256 to 32767 (0x0100 to 0x7FFF) avoids the well-known number and the low Private Use range in which many legacy echo services sit, though not every legacy number; for example, 2047 ({{iana-considerations}}) lies within it.

Because responses can arrive long after a session has ended, it is good practice for a BPA not to reassign a recently released source endpoint to a different application promptly, and for a client to discard responses that do not match a request it sent.

# Security Considerations

This section discusses security issues relevant to the echo service and potential mitigations.

## Reflection and Amplification

Like any echo or reflection service, an echo service can be abused to direct traffic at a victim. Because the source of a bundle is not authenticated by default, an attacker can send requests whose source is set to a victim's endpoint, causing the echo service to send responses to that victim. The echo service thereby launders the attacker's traffic and conceals its origin.

The volume amplification factor of the responses themselves is close to one: each response is identical to its request, and the requirement to emit at most one response per request (see {{response-bundle}}) prevents count amplification. Where routing replicates a request bundle and the echo service receives several copies, each copy is answered ({{ops-missing}}), but the extra responses only match the duplication that the network itself performed. The principal risk is therefore reflection toward, and concentration of traffic on, a chosen victim rather than bandwidth amplification. Operators can reduce this risk by rate-limiting responses, particularly to or from previously unseen endpoints ({{rate-limiting}}); by restricting responses to authenticated or otherwise trusted requesters, for example using Bundle Protocol Security {{!RFC9172}} ({{ops-policy}}); and by watching for unusual traffic patterns that might indicate abuse.

An echo service that propagates the request bundle's report-to EID and status-report-request flags onto the response bundle ({{response-bundle}}) extends this reflection surface to the status reports generated for the response bundle. A single response bundle can elicit a report from every node on the return path, sent to a report-to EID of the requester's choosing. This is the general hazard of status reporting that {{!RFC9171, Section 8}} describes, and the reason {{!RFC9171, Section 5.1}} requires status reporting to be disabled by default; it applies to any bundle that requests reports, not only to response bundles. The same mitigations apply, and an operator can also disable propagation ({{ops-policy}}).

Registering an echo service in a non-singleton endpoint reintroduces count amplification, since every member that receives a request answers it; see {{ops-non-singleton}}.

Two echo services can be set exchanging responses with each other indefinitely if one of them receives, as a request, a bundle sourced from the other's echo service endpoint. Echo services originate nothing but responses, so this happens only through misconfiguration or a forged source.

Misconfiguration means another application, such as a ping client, sending bundles from an echo service endpoint, which {{when-a-response-is-sent}} and {{client-source-endpoints}} say not to do. A forged source is the general problem of unauthenticated bundle sources, and is addressed by the same means as other reflection: authenticating the sources of requests, filtering by the node from which a request bundle was received, and rate limiting ({{ops-policy}}).

Unlike other reflection, though, a single forged request is enough: nothing in the Bundle Protocol ends such an exchange, because each response is a new bundle with its own lifetime and hop count, so neither the lifetime nor the hop limit that the requester chose for the original request bounds the exchange.

As a backstop, an echo service does not answer a request whose source it recognizes as an echo service endpoint ({{when-a-response-is-sent}}). This costs a comparison and catches the common cases, such as echo services that share a service number, but it cannot catch them all: two echo services that do not recognize each other's endpoints, for example an echo service that follows this document and a legacy one that does not apply the rule, can still be set exchanging responses.

Configuring echo services to recognize the service numbers that other echo services in the deployment use, including legacy ones, narrows the gap ({{ops-endpoint-config}}), and rate limiting at either end bounds what remains ({{rate-limiting}}).

Because an echo service originates nothing but responses, a bundle whose source is an echo service endpoint is, unless an application is misconfigured, a response bundle. A receiver can use this to recognize reflected traffic: a bundle from an echo service endpoint that does not correspond to a request the destination application sent, for example one received by an application that is not a ping client, indicates that the destination's endpoint has been forged as the source of requests elsewhere.

An application or BPA MAY discard such bundles, and a BPA MAY apply rate limits or other policy to bundles whose source is a well-known echo service endpoint.

Source EIDs are not authenticated by default, so these checks help discard reflected traffic but do not authenticate genuine responses; see {{response-authenticity}}.

## Information Disclosure

Echo responses inherently confirm the existence and reachability of the echo service endpoint. Additionally, round-trip time measurements might reveal information about network topology, path characteristics, and store-and-forward delays that could be useful to an adversary mapping a network.

Extension blocks on request bundles can also reveal how nodes on the forward path process bundles, and so which block types they support, how they apply security policy, and potentially which implementations they run ({{block-probing}}).

Most of this comes from status reports rather than from the echo service: a block that no node processes, marked "Transmit status report if block can't be processed", elicits a report from every node that receives it where status reporting is enabled, sent to a report-to EID of the requester's choosing. The same is true of a bundle sent to any destination, and the exposure is limited in the same way, by leaving status reporting disabled, as {{!RFC9171, Section 5.1}} requires by default, or by filtering bundles at the edge of the network.

The echo service adds only whether a response returns, and none of the request bundle's extension blocks are carried into the response bundle ({{extension-blocks}}), so the return path is not exposed. Such probing is also a legitimate diagnostic, which this document does not prohibit.

In sensitive environments where this disclosure is a concern, operators can restrict access to the echo service to authenticated requesters using BPSec, or discard request bundles that carry unexpected extension blocks before they are delivered ({{ops-policy}}). They can also disable the echo service on nodes where diagnostics are not needed ({{ops-policy}}), or deploy it only on designated diagnostic nodes rather than throughout the network.

## Interaction with BPSec {#sec-bpsec}

An echo service returns content chosen by the requester in a bundle sourced by its own BPA, and that BPA's outbound BPSec {{!RFC9172}} policy applies to that bundle as to any other. The echo service can therefore act as an oracle: it lets any requester have a security operation that the BPA controls applied to content of the requester's choosing, or removed from it.

The first case concerns integrity. Where the BPA's policy adds a BIB to response bundles, for example so that clients can authenticate responses ({{response-authenticity}}), any requester can obtain content of its choosing carrying an integrity signature from the echo service's node. Such a BIB attests only that the echo service sent the response bundle, from its echo service endpoint, to the requester; it does not mean that the signer created, vouches for, or authorizes the content.

With the default integrity scope of the security contexts in {{?RFC9173, Section 3.3.3}}, the BIB also covers the response bundle's primary block, so a verifier that checks the bundle's source EID can recognize a response bundle for what it is. The content becomes usable in another context only where a verifier accepts the BIB's security source, a node ID, as authority for content without checking the source EID, or where local policy removes the primary block from the integrity scope.

Where integrity is applied to response bundles, the primary block SHOULD be included in its scope, and the keys used ought not to confer authority in any other context.

The second concerns confidentiality. A request bundle whose payload is protected by a BCB is decrypted at its destination, which is the security acceptor for it ({{!RFC9172, Section 1.4}}): by the BPA before the echo service receives the request, or by an echo service that receives the request bundle whole ({{request-delivery}}).

If the payload cannot be decrypted, for example because no suitable key is available, the request bundle is discarded ({{!RFC9172, Section 5.1.1}}) and no response is sent. Otherwise, the response is identical to the decrypted request, but the response bundle is subject only to the BPA's own outbound policy, so unless that policy applies equivalent confidentiality, the response crosses the return path in cleartext.

Moreover, where local policy leaves the primary block out of a BCB's additional authenticated data (the default scope, {{?RFC9173, Section 4.3.4}}, includes it), an attacker that has captured a bundle whose payload is protected for some other service registered with the same BPA could change its destination to the echo service endpoint and its source to the attacker's own endpoint, and receive the decrypted payload in the response bundle.

For these reasons, an echo service by default does not answer such requests ({{when-a-response-is-sent}}). A deployment that does answer them, for example to test confidentiality along a path, needs outbound policy that applies confidentiality to the response bundles at least as strong as that of the request bundles.

## Resource Exhaustion

An attacker could attempt to exhaust echo service resources by sending a large volume of requests or very large requests. Since the echo service must construct and transmit a response for each request, this creates both memory and bandwidth pressure. Limiting the maximum size of request accepted, limiting the rate of requests answered ({{rate-limiting}}), and monitoring resource usage so that requests can be declined under stress are all RECOMMENDED.

These protections need not be implemented by the echo service itself. Where the echo service runs as an application on a BPA, the BPA can provide them before requests are delivered, for example by limiting the size of bundles it accepts, the rate at which bundles are delivered to the echo service endpoint, or the storage allotted to such bundles. What matters is that the deployment as a whole provides them, under the operator's control ({{ops-policy}}).

# IANA Considerations

## Well-Known Service Registration

This document requests IANA to register the following entry in the "'ipn' Scheme URI Well-Known Service Numbers for BPv7" registry established by {{!RFC9758}}, assigning the next available value in the Standards Action range (128-255):

| Value | Description  | Reference       |
|-------|--------------|-----------------|
| TBD1  | Echo Service | (this document) |
{: #iana-echo-service align="left" title="Echo Service Registration"}

RFC Editor: please replace TBD1 throughout this document with the value assigned by IANA, and remove this note.

Note: Existing implementations do not agree on a service number for echo. Several use 7 by convention, mirroring the well-known UDP port for the Echo Protocol {{?RFC862}}, while others use different values (for example, 2047). All of these lie within ranges designated Private Use by {{!RFC9758}} and so cannot be reserved. This document requests a value from the Standards Action range to provide a single registered value; see also {{ops-endpoint-config}}.

--- back

# Ping Clients

This appendix provides non-normative guidance for implementing ping clients that use the echo service. While the body of this document defines the echo service behavior, effective ping clients require careful attention to timing, session management, and request design.

## Round-Trip Time Calculation {#rtt-calculation}

Accurate round-trip time (RTT) measurement is the primary purpose of most ping implementations. Ping clients should calculate RTT using locally stored timestamps rather than timestamps embedded in the request:

~~~ pseudocode
RTT = response_receive_time - request_sent_times[sequence_number]
~~~

This approach requires no clock synchronization between nodes, needs only the sequence number to survive the round trip, and keeps serialization out of the timing path.

The client should maintain a map from sequence number to sent timestamp. It should populate the map when each request is transmitted and consult it when each response arrives. Entries should be removed after a configurable timeout to prevent unbounded memory growth.

## Endpoint Selection

As required by {{session-disambiguation}}, multiple concurrent clients on the same node use distinct source endpoint identifiers.

For example, if two concurrent ping sessions on node `ipn:977000.1.0` target `ipn:977000.2.TBD1`, they should use distinct source endpoints such as `ipn:977000.1.1001` and `ipn:977000.1.1002`. The BPA then delivers each response to the correct session based on the destination of its response bundle.

A ping client avoids source endpoints that an echo service would treat as echo service endpoints, such as service number TBD1 or the service number of the echo service it is targeting, because an echo service does not answer requests from them ({{when-a-response-is-sent}}, {{client-source-endpoints}}).

## Request Format {#payload-format}

Because each response is identical to its request, the format of requests is entirely at the discretion of the ping client; the echo service neither parses nor interprets them. This document defines no request format.

A client need only place a sequence number in each request, so that it can match each response to the request that produced it. Everything else it needs can be kept in local state, keyed by that sequence number: the time the request was sent, for the round-trip time calculation of {{rtt-calculation}}, so that timestamps need not travel in the request; and, optionally, whatever lets the client confirm that a response is an unmodified echo of its own request, such as a copy of each request it sent to compare against the response.

Alongside the sequence number, a client should include a value that it does not reuse across sessions and that an off-path attacker cannot predict, such as a random nonce. This lets the client reject responses belonging to an earlier session that used the same source endpoint, and responses forged by an attacker able to guess sequence numbers; see also {{ops-missing}}.

Because the whole request returns unchanged, a client can match and validate responses with no agreed wire format and without relying on Bundle Protocol Security in the network. Authenticating the responder itself is a separate matter, addressed by the BPSec policy that the echo service's BPA applies to the response bundle ({{response-authenticity}}).

A client may also pad the request with additional bytes to reach a chosen request bundle size, for example to probe the largest bundle a path will carry ({{size-probing}}).

## Interpreting Status Reports {#status-reports}

A client may request status reports on its request bundles in the usual way, by setting the relevant bundle processing control flags and a report-to EID. Such reports concern the request bundle's own progress toward the echo service and carry the client's endpoint as the source EID of the subject bundle.

By setting status-report-request flags and a report-to EID on its request bundle, a ping client asks to observe the exchange end-to-end. An echo service can honor this by propagating those settings onto the response bundle (see {{response-bundle}}).

Where it does, the designated observer receives status reports for both legs of the exchange and can attribute each report to its leg from the source EID of the report's subject bundle: the client's endpoint for the request bundle, and an echo service endpoint for the response bundle: the one addressed or, where the request was addressed to a non-singleton endpoint, the responding node's well-known echo service endpoint (see {{ops-non-singleton}}).

Because not every echo service does so, and status reporting is optional in any case, a client should not rely on receiving reports for the return leg.

Note also that a client can tie a request-leg report to a specific request, because it knows that bundle's identifier, but cannot in general tie a response-leg report to a specific request: the response bundle's creation timestamp is assigned by the echo service and is not predictable by the client. Round-trip completion for a given request is instead confirmed by the response, which carries the sequence number (see {{rtt-calculation}}).

Status reports on the request bundle can still aid diagnosis. For example, a "Forwarded" report with no corresponding response suggests the request bundle was lost between an intermediate node and the echo service. Note that status reporting is optional per {{!RFC9171}} and many BPA implementations disable it by default; clients should not rely on receiving status reports for correct operation.

## Path Probing {#path-probing}

A response confirms more than reachability: it shows that the request bundle, as the client constructed it, was delivered to the echo service and that a response bundle came back. By varying how it constructs request bundles, a ping client can use this to test how a path treats particular bundles before an application relies on them. This section describes two such probes: varying the extension blocks on request bundles, and varying their size.

### Extension Block Probing {#block-probing}

A request bundle is an ordinary bundle sourced by the client's BPA, so the client can attach extension blocks to it, and set their block processing control flags ({{!RFC9171, Section 4.2.4}}), as for any bundle it sources. A response then shows that a request bundle carrying those blocks was received, processed, and forwarded by every node on the forward path, and delivered to the echo service. A client can use this to test, for example, whether the nodes on a path support a new extension block type, or accept a BPSec {{!RFC9172}} block with a particular security context.

The block attached can be of a type whose support is under test, or of a type that no node on the path is expected to process, such as one from the private and experimental range ({{!RFC9171, Section 4.3.2}}), in which case it serves purely as a signal.

Either way, the client sets "Transmit status report if block can't be processed" on the block and a report-to EID that it monitors. Each node that receives the request bundle and cannot process the block then generates a reception status report with reason code "Block unsupported", where status reporting is enabled ({{!RFC9171, Section 5.6}}); nodes that can process the block do not.

What happens next depends on the block's other flags. If neither "Delete bundle if block can't be processed" nor "Discard block if it can't be processed" is set, the request bundle carries on with the block intact, so every node on the forward path that cannot process the block reports it. A block that no node processes then draws a report from each node in turn, and the response still confirms the path end to end.

If "Discard block if it can't be processed" is set, the first node that cannot process the block reports and removes it, and the request bundle continues without it; that single report shows where support for the block ends, and the response is unaffected.

If "Delete bundle if block can't be processed" is set, the first such node reports and deletes the request bundle, so no response returns. A response therefore shows that every node on the forward path, up to and including the one that delivered it to the echo service, processed the block, even where status reporting is disabled.

A Hop Count Block ({{!RFC9171, Section 4.4.3}}) can be used in a similar way to bound how far a request bundle travels: a request bundle whose hop count exceeds its hop limit is normally deleted for the reason "Hop limit exceeded" ({{!RFC9171, Section 4.4.3}} recommends this but does not require it), and a deletion status report, where requested and generated, identifies the node at which this happened.

Such probes test only the forward path. The response bundle is a new bundle that carries none of the request bundle's extension blocks ({{extension-blocks}}), so the return path is not tested; testing it needs a request sent in the opposite direction.

A request can also go unanswered for reasons unrelated to the block under test ({{ops-missing}}), including policy at the echo service's BPA that discards request bundles carrying unexpected extension blocks ({{ops-policy}}). A missing response is therefore best interpreted against a control: a request bundle without the block under test, sent along the same path at about the same time. A response to the control but not to the probe points to the block; no response to either says nothing about it. Status reports add detail where they are available, but are often disabled ({{status-reports}}).

Attaching extension blocks to a request bundle depends on the interface that the client's BPA offers to applications. A client that can only submit ADUs for transmission might be unable to do so, so this kind of probing is better suited to diagnostic tools with lower-level access to their BPA.

### Bundle Size Probing {#size-probing}

A client can probe the largest bundle that a path will carry without fragmentation by sending request bundles of increasing size, padding the request ({{payload-format}}), with "Bundle must not be fragmented" set ({{fragmentation}}). Because a response is identical to its request, the response bundle carries the same data on the return path, so unlike extension block probes, a size probe tests both directions: a response shows that the forward path carried the request bundle, and the return path the response bundle, each unfragmented.

This resembles packetization layer path MTU discovery {{?RFC8899}} rather than ICMP-based path MTU discovery. {{!RFC9171}} defines no status report reason code indicating that a bundle was too large to forward unfragmented; a node that cannot forward such a bundle might retain it until a sufficiently long contact, or delete it for another reason, such as "No timely contact with next node on route". A client therefore learns only from success, and its results need some care.

The limit is not a fixed property of the path. It depends on convergence-layer limits, such as the TCPCL Transfer MRU {{?RFC9174}}, and on the volume of upcoming contacts and the storage available at each node ({{!RFC9171, Section 5.8}}), so it can change over time.

The client also controls only the size of the request bundle as it leaves its own node. Nodes on the path can add extension blocks, and the response bundle carries its own primary block and whatever extension blocks the echo service's BPA adds ({{extension-blocks}}), so it can be larger or smaller than the request bundle, and a result is accurate only to within the size of those blocks.

An echo service or its BPA can also limit the size of request it accepts ({{resource-exhaustion}}), which caps the size that can be probed, and a missing response cannot by itself be told apart from loss or rate limiting ({{ops-missing}}). Interleaving small control requests helps to separate a size limit from other causes, and a delivery status report for a large request bundle, where one is available, shows that the forward path carried it and so places the limit on the return path.

## Statistics

Ping clients should track and report standard statistics consistent with traditional IP ping:

- Requests transmitted
- Responses received
- Loss percentage
- RTT minimum, average, maximum, and standard deviation

These statistics provide a quick assessment of network health and help identify routing problems, congestion, or intermittent connectivity.

Example output format following ICMP ping conventions:

~~~ text
--- ipn:977000.2.TBD1 ping statistics ---
5 requests transmitted, 4 received, 20% loss
rtt min/avg/max/stddev = 1.234/2.567/4.891/1.203 s
~~~

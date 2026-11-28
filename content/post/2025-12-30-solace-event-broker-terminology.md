---
title: "Solace Event Broker Terminology: A Quick Reference"
subtitle: "The Solace event broker terms worth knowing, one picture each"
description: "A Solace glossary: message VPNs, client usernames, ACL profiles, queues, topic endpoints, DMQs, replay, DMR, bridges and more, each with a diagram and key points."
date: 2025-12-30T09:00:00-05:00
author: "Dishant Langayan"
image: "/img/posts/solace-event-broker-terminology/header.svg"
tags: ["solace", "event-broker", "event-mesh", "messaging", "message-queues", "pub-sub"]
categories: ["eda-design-patterns"]
draft: false
---

> **TL;DR**
> - A **message VPN** is a virtual broker inside a broker. Clients log in to one with a **client username**, which points to a **client profile** (what it can do) and an **ACL profile** (what it can reach).
> - **Topics** are hierarchical strings on each message. **Topic subscriptions** with `*`, `>` and `!` decide who gets what.
> - **Queues** store guaranteed messages until they're acknowledged. **TTL**, **dead message queues** and **replay** handle the messages that expire, fail or need a second run.
> - Solace event brokers come as **appliances**, **software** and managed **event broker services**, and they join into an **event mesh** with **DMR** or **message VPN bridges**.
> - The table below has a one-liner for every term. Each term links to a diagram and the few points worth remembering.

<!--more-->

In the [last post]({{< ref "2025-12-27-event-driven-terminology.md" >}}) I covered the vendor-neutral vocabulary of event-driven architecture. In this post I'll cover some Solace Event Broker-specfic ones, and is a glossary of key terms that I believe anyone using Solace should know about. This is not a how-to post and I won't go deep on how each feature works.

## All the terms at a glance {#at-a-glance}

| Area | Term | In one line |
|---|---|---|
| Brokers and tenancy | [Appliance](#appliance) | Purpose-built hardware event broker for the highest throughput and lowest latency. |
| | [Software event broker](#software-event-broker) | The event broker as software you run yourself, in containers or VMs, in any cloud or on-prem. |
| | [Event broker service](#event-broker-service) | A Solace event broker that Solace runs for you, created and managed in Solace Cloud. |
| | [Message VPN](#message-vpn) | A virtual broker inside a broker, with its own clients, topics, queues and settings. |
| Clients and access | [Client username](#client-username) | The identity an application uses to log in to a message VPN. |
| | [Client profile](#client-profile) | A reusable set of connection and resource settings for client usernames. |
| | [ACL profile](#acl-profile) | A reusable set of rules for where clients can connect from and which topics they can publish and subscribe to. |
| | [OBO subscription manager](#obo-subscription-manager) | A trusted client allowed to add and remove subscriptions on behalf of other clients. |
| Topics | [Topic](#topic) | A hierarchical string on every message that describes it and drives routing. |
| | [Topic subscription](#topic-subscription) | A topic filter a client or queue registers to attract matching messages. |
| | [Wildcards](#wildcards) | `*`, `>` and `!` in subscriptions, to match many topics at once or exclude some. |
| Delivery and storage | [Direct and guaranteed messaging](#direct-and-guaranteed) | The two delivery modes: fast and best-effort, or persisted and acknowledged. |
| | [Queue](#queue) | A durable endpoint that stores guaranteed messages until a consumer acknowledges them. |
| | [Topic endpoint](#topic-endpoint) | An endpoint with exactly one topic subscription, built for JMS durable subscribers. |
| | [Time-to-live (TTL)](#ttl) | How long a message may wait on an endpoint before it expires. |
| | [Dead message queue (DMQ)](#dmq) | A queue that catches messages that expired or couldn't be delivered. |
| | [Message replay](#message-replay) | Redelivering guaranteed messages from a log, from a point in time you choose. |
| Connecting brokers | [Event mesh](#event-mesh) | A network of connected event brokers that routes events as if it were one. |
| | [Dynamic Message Routing (DMR)](#dmr) | Solace's way to link brokers into an event mesh, with subscriptions shared automatically. |
| | [Multi-Node Routing (MNR)](#mnr) | An older way to link brokers, for direct messages only. |
| | [Message VPN bridge](#message-vpn-bridge) | A configured link between two message VPNs that carries only the topics you choose. |

## The terms, one picture each

### Event broker form factors {#event-brokers}

![Three form factors: an appliance hosting many message VPNs, a software event broker hosting up to five, and an event broker service in Solace Cloud with exactly one](/img/posts/solace-event-broker-terminology/event-broker-form-factors.svg)

The broker is the same in every form factor: same features, same APIs, same protocols. What changes is who runs it and how many message VPNs it holds.

#### Appliance {#appliance}

- Purpose-built hardware (the [Solace 3530 and 3560](https://docs.solace.com/Appliance/Appliance-Set-Up/appliance-models.htm)) that uses FPGAs and network processors to move messages in hardware.
- Built for very high throughput with low, predictable latency.
- Holds many message VPNs, which makes it a natural base for a shared, multi-tenant messaging platform.
- Redundant by design, with separate data and control planes, field-serviceable power supplies, internal solid-state disks, and replication to a standby site.

#### Software event broker {#software-event-broker}

- The [same broker as an appliance](https://docs.solace.com/Software-Broker/SW-Broker-Set-Up/Setting-Up-SW-Brokers.htm), but shipped as container and machine images for any cloud or your own data centre.
- **Standard** edition is free with one message VPN. **Enterprise** edition is built for production scale and allows up to five.
- You run it: install, upgrade, size the scaling parameters, and set up high availability.
- A good fit when you need the broker close to your apps, or in an environment you fully control.

#### Event broker service {#event-broker-service}

- Solace runs the broker for you, handling deployment, upgrades, patching and operations.
- You create and manage services from Mission Control in [Solace Cloud](https://docs.solace.com/Cloud/what-is-cloud.htm). They can run in Solace-managed clusters on the public clouds, in your own VPC, or on-premises.
- **Each service has exactly one message VPN.** Where you'd add a VPN to a self-managed broker, you add another service instead.
- Size is set by the service class you pick. Choose it based on connections, queues and throughput, not just today's traffic.

### Message VPN {#message-vpn}

![One event broker hosting two message VPNs, orders and payments, each with its own apps, topics and queues; nothing crosses between them](/img/posts/solace-event-broker-terminology/message-vpn.svg)

- A message VPN separates topic space and clients. A message published in one VPN only reaches clients in that same VPN.
- It's how one broker serves many teams, applications or environments (multi-tenancy). Each VPN has its own users, settings and limits.
- A connection belongs to one VPN. To use another, the client has to another separate connection.
- Self-managed brokers have a VPN called `default` that can't be deleted. Messages cross VPN boundaries only through a [bridge](#message-vpn-bridge) or [DMR](#dmr).
- It has nothing to do with a network VPN. No tunnels or IPsec involved.

### Client username {#client-username}

![Three instances of an app log in with one client username inside a message VPN; the username points to a client profile and an ACL profile](/img/posts/solace-event-broker-terminology/client-username.svg)

- A client username belongs to one message VPN. The same name in two VPNs is two different usernames.
- Many connections can share one username, so you can scale an application out without touching broker config.
- It must be enabled to log in. Disabling it disconnects every client using it, which is handy in an emergency.
- Every username points to exactly one [client profile](#client-profile) and one [ACL profile](#acl-profile).
- Each VPN has a `default` username, disabled by default. It's used when a client logs in with a username that doesn't exist, which can be useful with external authentication. Keep it off unless you mean it.

### Client profile {#client-profile}

![Three client usernames share one client profile that sets max connections, guaranteed messaging permissions, endpoint creation, TCP tuning and event thresholds](/img/posts/solace-event-broker-terminology/client-profile.svg)

- A client profile sets what connected clients *can do* and how many resources they get. It's shared by any number of usernames in the VPN.
- Typical settings: maximum connections per username, whether clients may send and receive guaranteed messages, whether they may create queues, TCP tuning and event thresholds.
- Every VPN has a `default` client profile that can't be deleted. New usernames start on it.
- If you delete a profile, its usernames fall back to `default`. Create descriptive profiles of your own and keep `default` restrictive.

### ACL profile {#acl-profile}

![An ACL profile with three lists, client connect, publish topic and subscribe topic, each with a default action and exceptions](/img/posts/solace-event-broker-terminology/acl-profile.svg)

- An ACL profile sets what clients *can reach*: which IP addresses may connect, and which topics they may publish and subscribe to.
- Each list has a default action (allow or disallow) plus exceptions that flip it. Topic exceptions can use [wildcards](#wildcards).
- Every VPN has a `default` ACL profile that allows everything, and usernames fall back to it if their profile is deleted. If you use ACLs at all, lock it down.
- How usernames, client profiles and ACL profiles work together is a post of its own when I find some time to write about it.

### OBO subscription manager {#obo-subscription-manager}

![An app asks the OBO subscription manager for data; the manager checks entitlements, subscribes on the app's behalf, and the publisher's events flow to the app](/img/posts/solace-event-broker-terminology/obo-subscription-manager.svg)

- An On-Behalf-Of (OBO) subscription manager is your own application, connected with a client username that has the [subscription manager](https://docs.solace.com/Security/Configuring-Client-Usernames.htm) option enabled.
- It can add and remove **direct messaging** subscriptions for other clients in the same VPN. It's still limited by its own ACL profile.
- Typical reasons: entitlements already live in an external system (common in market data), you need a central audit trail of who subscribed to what, or subscription sets change too often for static ACLs.
- It becomes critical infrastructure. Run more than one instance and make sure it reapplies subscriptions after a reconnect.

### Topic {#topic}

![The topic acme/orders/created/v1/eu/1042 split into levels labelled domain, object, verb, version, region and ID](/img/posts/solace-event-broker-terminology/topic.svg)

- A topic is metadata on each message: levels separated by `/`, describing what the event is.
- There's nothing to create on the broker first. Publish to a topic and the broker routes it to any matching subscription.
- Topics are case-sensitive, up to 250 bytes and up to 128 levels.
- Put general levels first and specific ones last, such as domain, then object, then verb, then IDs. A good topic taxonomy is what makes fine-grained subscriptions possible later. Solace's [Topic Architecture Best Practices](https://docs.solace.com/Messaging/Topic-Architecture-Best-Practices.htm) is the guide to follow.
- Don't use `*`, `>` or a leading `!` in topics you publish. They only act as wildcards in subscriptions.

### Topic subscription {#topic-subscription}

![A publisher sends acme/orders/created/v1/eu; the broker delivers it to an app and a queue whose subscriptions match, but not to an app subscribed to payments](/img/posts/solace-event-broker-terminology/topic-subscription.svg)

- A topic subscription is a filter. Any message whose topic matches is delivered to whoever holds the subscription.
- A connected client holds subscriptions for [direct messages](#direct-and-guaranteed). A [queue](#queue) holds subscriptions to attract and store guaranteed messages.
- The broker does the matching on every publish, so publishers never need to know who's subscribed.
- A client's subscriptions last as long as its session. A queue's subscriptions last as long as the queue.
- There's a lot more to say about matching and design. *How Topic Subscriptions Work in Solace* is coming soon.

### Wildcards {#wildcards}

![A grid of subscriptions against topics showing which match for *, prefix*, >, mixed wildcards and a ! exception](/img/posts/solace-event-broker-terminology/wildcards.svg)

- `*` matches exactly one level. After a prefix, such as `c*`, it matches any level that starts with that prefix.
- `>` at the end of a subscription matches one or more remaining levels.
- `!` at the start marks a subscription exception on a queue. It removes matches from the queue's other subscriptions.
- Wildcards only work in subscriptions (and ACL exceptions), never in published topics.
- MQTT clients use their own `+` and `#`, and the broker handles the translation.

### Direct and guaranteed messaging {#direct-and-guaranteed}

![Direct delivery forwards with no acknowledgements and may drop events; guaranteed delivery stores to disk, acknowledges the publisher, and deletes only after the consumer acknowledges](/img/posts/event-driven-terminology/direct-vs-guaranteed.svg)

- **Direct** messages are never stored. They give the lowest latency and highest throughput, but they can be dropped if nobody is subscribed or a consumer falls behind.
- **Guaranteed** messages are written to the broker's message spool and acknowledged to the publisher. They're removed only when every consuming endpoint has its acknowledgement.
- Guaranteed messages need an endpoint to land in, either a [queue](#queue) or a [topic endpoint](#topic-endpoint).
- The publisher picks the mode per message, and it's preserved as messages cross an [event mesh](#event-mesh).
- The [previous post]({{< ref "2025-12-27-event-driven-terminology.md#quality-of-service-direct-vs-guaranteed" >}}) walks through both flows step by step.

### Queue {#queue}

![An exclusive queue with one active consumer and one standby, next to a non-exclusive queue spreading messages round-robin across three consumers](/img/posts/solace-event-broker-terminology/queue.svg)

- A queue stores guaranteed messages until a consumer acknowledges them. It survives broker restarts and consumer crashes.
- It attracts messages through topic subscriptions (the recommended way) or when a publisher sends to the queue by name.
- **Exclusive** queues deliver to one active consumer at a time, with others on standby. That gives you ordering and failover. **Non-exclusive** queues spread messages across consumers to scale out.
- **Partitioned queues** give you both scale and ordering per key.
- Durable queues are created by an admin or the app and outlive the client. Temporary queues live and die with the client that created them.

### Topic endpoint {#topic-endpoint}

![A topic endpoint with exactly one subscription set on bind, next to a queue with many subscriptions](/img/posts/solace-event-broker-terminology/topic-endpoint.svg)

- A [topic endpoint](https://docs.solace.com/Messaging/Guaranteed-Msg/Topic-Endpoints.htm) stores guaranteed messages like a queue, but it holds exactly one topic subscription, set by the consumer when it binds.
- It exists mainly to back JMS durable topic subscribers. Do not use it othewise.
- It offers fewer options than a queue. For most new designs, a queue with topic subscriptions is the better fit.
- Like queues, durable topic endpoints can be exclusive or non-exclusive.

### Time-to-live (TTL) {#ttl}

![A message published with a TTL of 30 seconds waits on a queue with Respect TTL enabled, then expires and is discarded or moved to the DMQ](/img/posts/solace-event-broker-terminology/ttl.svg)

- The publisher can set a TTL on each message, in milliseconds.
- An endpoint only enforces it when **Respect TTL** is enabled on that queue or topic endpoint.
- An endpoint can also set a **Max TTL** for every message it stores. If both are set, the lower one wins.
- Expired messages are deleted by default, or moved to a [DMQ](#dmq) if one is configured.
- Use TTL for data that goes stale, such as prices or one-time notifications. Don't use it to hide a consumer that can't keep up.

### Dead message queue (DMQ) {#dmq}

![A queue moves messages to its dead message queue when TTL expires, redeliveries exceed the maximum, or the consumer rejects them; an ops app drains the DMQ](/img/posts/solace-event-broker-terminology/dmq.svg)

- A [DMQ](https://docs.solace.com/Configuring-and-Managing/Setting-Dead-Msg-Queues.htm) is an ordinary queue that another endpoint names as its dead message queue. The default name is `#DEAD_MSG_QUEUE`.
- Messages land there when their TTL expires, when redelivery attempts exceed the endpoint's **Max Redelivery**, or when the consumer rejects them.
- Publishers can mark messages as **DMQ-eligible**. How the broker uses that flag depends on endpoint settings and broker version, so check yours.
- Prefer one DMQ per queue, and keep something consuming it. Otherwise it quietly fills the message spool.

### Message replay {#message-replay}

![A replay log of guaranteed messages; a consumer replays from the start, a date and time, or after a message ID into its queue](/img/posts/solace-event-broker-terminology/replay.svg)

- [Message replay](https://docs.solace.com/Overviews/Message-Replay-Overview.htm) keeps a replay log of guaranteed messages per message VPN. You can filter which topics are logged.
- A replay starts from the beginning of the log, from a date and time, or after a specific message ID.
- The consuming app can request it through the API, or an admin can start it.
- Messages are replayed only to the endpoint that asked, so other consumers aren't affected.
- The log has a size limit and the oldest messages are trimmed first. Size it for the recovery window you actually need.

### Event mesh {#event-mesh}

![Event brokers on-prem, in AWS, Azure, GCP and at a factory edge, linked into one event mesh](/img/posts/solace-event-broker-terminology/event-mesh.svg)

- An event mesh is a network of event brokers and event broker services that routes events between applications, wherever they run.
- Apps connect to their local broker. Events cross to other sites only when someone there has subscribed.
- In Solace you build one with [DMR](#dmr), and sometimes with [bridges](#message-vpn-bridge). You can set it up from Mission Control.
- I covered the idea in more depth in [Event Brokers and the Event Mesh, Explained]({{< ref "2025-12-20-event-brokers-event-mesh.md" >}}).

### Dynamic Message Routing (DMR) {#dmr}

![A three-node DMR cluster with internal links in a full mesh, and its gateway node joined by an external link to a second cluster](/img/posts/solace-event-broker-terminology/dmr.svg)

- [DMR](https://docs.solace.com/Overviews/DMR-Overview.htm) groups brokers at one site into a **cluster** joined by **internal links**. Clusters connect through gateway nodes over **external links**.
- Subscriptions spread across the mesh automatically, so events find consumers without per-topic config. Export filters can restrict what crosses.
- It carries both direct and guaranteed messages and keeps the publisher's delivery mode.
- Event broker services in Solace Cloud are usually single-node clusters.
- Don't run DMR and a bridge between the same brokers, or you'll get duplicate messages.

### Multi-Node Routing (MNR) {#mnr}

![Three brokers linked with Multi-Node Routing, labelled direct messages only, use DMR or a bridge for guaranteed, and can't mix with DMR](/img/posts/solace-event-broker-terminology/mnr.svg)

- [MNR](https://docs.solace.com/Features/MNR/Managing-Multi-Node-Routing-Links.htm) links brokers so direct messages published on one reach subscribers on another.
- It's designed only for direct messaging. For guaranteed messages you need DMR or a bridge.
- It can't be combined with DMR, and DMR mode is enabled on brokers by default.
- You'll mostly meet it in long-running direct-messaging deployments. For new designs I'd reach for DMR.

### Message VPN bridge {#message-vpn-bridge}

![A bridge links VPN orders on broker A to VPN orders on broker B; direct messages cross by static subscriptions and guaranteed messages come from a remote queue](/img/posts/solace-event-broker-terminology/vpn-bridge.svg)

- A [message VPN bridge](https://docs.solace.com/Overviews/Message-VPN-Bridges-Overview.htm) links two VPNs, on the same broker or on different brokers.
- Direct messages cross based on topic subscriptions you configure on the bridge. Guaranteed messages cross when the bridge consumes from a queue on the remote side.
- It can be one-way or two-way, and loops are prevented automatically.
- In Solace Cloud a bridge always joins two services, since each has only one VPN.
- Pick a bridge when you want strict control over exactly what crosses, and DMR when you want a large mesh with minimal config.

## Wrapping up

That's the glossary: twenty-one terms, one picture each. If you're new to Solace, the five to get comfortable with first are message VPN, client username, topic, topic subscription and queue. Almost everything else builds on them.

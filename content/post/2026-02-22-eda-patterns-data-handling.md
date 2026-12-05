---
title: "Data Handling: Eventual Consistency, Sharding and CQRS"
subtitle: "Three patterns for when your data lives in more than one place"
description: "EDA design patterns for distributed data: eventual consistency across replicas, sharding a database that's hit its limit, and CQRS to split reads from writes."
date: 2026-02-22T09:00:00-05:00
author: "Dishant Langayan"
image: "/img/posts/eda-patterns-data-handling/header.svg"
tags: ["design-patterns", "event-driven-architecture", "distributed-systems", "architecture", "messaging", "solace"]
categories: ["eda-design-patterns"]
series: ["EDA Design Patterns"]
series_total: 3
draft: false
---

> **TL;DR**
> - **Eventual consistency** accepts that replicas will be out of sync for a short time, in exchange for availability. It only works if every update is guaranteed to reach every replica eventually.
> - **Sharding** splits a database that has become a bottleneck into pieces by a stable key, like region or customer ID, so each piece handles a share of the load.
> - **CQRS** separates the model you write to (commands) from the model you read from (queries), so heavy read views stop slowing down writes. Messaging keeps the read side in sync.
> - The common thread: once data is distributed, guaranteed delivery of change events is what holds it together.

<!--more-->

So far in this series we've covered patterns for [being distributed]({{< ref "2026-02-08-eda-patterns-being-distributed.md" >}}) and [being scalable]({{< ref "2026-02-15-eda-patterns-being-scalable.md" >}}). Both were mostly about moving requests and events around. This final part is about what happens to the data underneath.

![Map of the EDA Design Patterns series with data handling highlighted](/img/posts/eda-patterns-data-handling/series-map.svg)

## The trouble with distributed data and state

Distributing your services is one thing. Distributing your data is harder. The moment the same data lives in more than one place, or one database can't keep up, you're forced into trade-offs about consistency, availability and performance. These three patterns are the common ways teams handle those trade-offs.

## Eventual consistency: in sync, just not instantly

**Problem:** keeping multiple replicas of the same data synchronised.

**Solution:** the **Eventual Consistency pattern**.

![Eventual consistency: a price change in the catalogue master is published as an event and delivered through a broker to replicas in three regions, which apply it at slightly different times before all showing the new price](/img/posts/eda-patterns-data-handling/eventual-consistency.svg)

Take a product catalogue replicated across several sites and regions so shoppers everywhere get fast reads. When a price changes in the master, every replica needs the new price. How quickly, and at what cost?

This is where the **CAP theorem** comes in. For a distributed data store, it says that when the network partitions, you have to choose between **consistency** (every replica returns the latest write) and **availability** (every replica keeps answering). Since partitions do happen, you can't have all three of consistency, availability and partition tolerance at once.

Eventual consistency picks availability. It relaxes the "C" and accepts that replicas may disagree for a while, with the promise that they converge once updates stop arriving. It's more of a mindset shift than a technique: accept that your data will be slightly out of date for a short window, and design the user experience around it.

You already rely on an eventually consistent system every day: DNS. When a DNS record changes, the update cascades through name servers over minutes or hours, and during that window different resolvers give different answers. The internet copes fine.

The part that's easy to overlook is the "eventually" in eventual consistency. You only get there if every update **is guaranteed to reach every replica**. If a price-change event is lost on the way to one region, that replica isn't eventually consistent. It's just wrong.

That's the messaging layer's job. Change events should be published with guaranteed delivery, held by the broker until each replica has processed and acknowledged them, and redelivered if a replica was offline. Combine that with an [idempotent processor]({{< ref "2026-02-08-eda-patterns-being-distributed.md" >}}) on each replica and redelivery is harmless.

With Solace, I'd build this with **topic-to-queue mapping**. The catalogue master publishes each price change once, to a topic like `catalogue/price/updated/v1/{productId}`. Every replica has its own queue, and each of those queues subscribes to `catalogue/price/updated/v1/>`. The broker puts a copy of every event on every replica's queue, in the order it was published, and keeps it there until that replica acknowledges it. A replica that was offline for an hour simply works through its backlog when it comes back.

![Eventual consistency with topic-to-queue mapping: the catalogue master publishes a price change once to topic catalogue/price/updated/v1/1042; three replica queues for Americas, EMEA and APAC each subscribe to catalogue/price/updated/v1/> and receive a copy in order; the Americas and EMEA replicas apply it, while the APAC replica is offline and its queue holds the backlog until it returns](/img/posts/eda-patterns-data-handling/eventual-consistency-topic-queues.svg)

But what if one replica is slow or down for long enough that its queue fills up? Normally the event would be discarded for that queue, and that replica would quietly fall out of step with the others. Solace queues have a property for exactly this: [Reject Message to Sender on Discard](https://docs.solace.com/Messaging/Guaranteed-Msg/Configuring-Queues.htm#Message-Discard-Handling). Set it on every replica's queue, and if any one of them can't take the event, the broker doesn't spool it to any of them and sends a negative acknowledgement back to the publisher. If one replica doesn't get the update, none of the others get it either, so they stay consistent with each other. The publisher then [retries with back-off]({{< ref "2026-02-08-eda-patterns-being-distributed.md" >}}) until the slow replica has caught up.

That's a deliberate trade-off: one stuck replica holds back updates for everyone. Monitor queue depths and alert well before a queue gets full.

## Sharding: when one database isn't enough

**Problem:** the database can't scale any further and has become the bottleneck.

**Solution:** the **Sharding pattern**.

![Sharding: on the left, every read goes to a single customer database; on the right, a router sends each read to an East Coast or West Coast customer database based on the customer's region](/img/posts/eda-patterns-data-handling/sharding.svg)

Picture a customer database on a single server. Every read and write goes through it, and eventually you hit a limit: CPU, storage, or network bandwidth. You can buy a bigger server for a while, but scaling up has a ceiling, as we saw early in the [primer]({{< ref "2025-11-30-why-distributed-computing.md" >}}).

Sharding scales out instead. You split the data into **shards** (also called partitions), each on its own server, holding a subset of the rows:

- **Pick a shard key based on the data.** For customers, that might be region: East Coast customers in one shard, West Coast in another. It could also be a hash of the customer ID for a more even spread.
- **Let the access logic compute the shard.** Your data access layer looks at a stable field on the request and works out which shard to go to. No shard needs to know about the others.

The word *stable* matters. If the shard key can change (a customer moves from Boston to Seattle), the row has to move between shards, which is awkward. Choose keys that rarely change and that spread the load evenly. If most of your customers are on the East Coast, a region key gives you one busy shard and one idle one.

Queries that span shards, like "all customers who signed up last week", also get harder because you have to ask every shard and combine the results. Azure's [Sharding pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/sharding) page covers the strategies in detail.

The same idea shows up in messaging, and the topic-to-queue mapping from the eventual consistency section works here too. The producer works out the shard the same way your data access layer would and puts it in the topic. Each shard then gets its own **exclusive queue** that subscribes only to its slice of the topic space.

![Sharding with topic-to-queue mapping: a producer publishes an order on topic orders/created/v1/shard-01/tenant-99; the broker delivers it only to exclusive queue q.pg.shard-01, subscribed to */*/*/shard-01/>, whose worker writes to PostgreSQL shard 1, while q.pg.shard-00 does not match](/img/posts/eda-patterns-data-handling/sharding-topic-queues.svg)

Here a new order for tenant 99 is published on `orders/created/v1/shard-01/tenant-99`. The queue `q.pg.shard-01` subscribes to `*/*/*/shard-01/>`, so it attracts every event for shard 1 and nothing else. Worker 1 consumes from it and writes to PostgreSQL shard 1. Because the queue is exclusive, only one consumer is active at a time, so each shard's events are processed in order, and a standby worker takes over if the active one fails.

You can also do this with a partitioned queue, which hashes a key to spread messages across partitions. I prefer well-defined topics mapped to exclusive queues, for three reasons:

- **No rebalancing.** When a consumer of a partitioned queue disconnects, its partitions are reassigned to the remaining consumers. With one exclusive queue per shard, a standby simply takes over that one queue.
- **No hash collisions.** You choose the shard explicitly in the topic, so you know exactly which queue, worker and database each event lands in. With hashing, keys you'd rather keep apart can end up on the same partition.
- **Event mesh scalable.** A partitioned queue lives on a single broker. Shard queues are ordinary queues, so they can sit on different brokers across an [event mesh]({{< ref "2025-12-20-event-brokers-event-mesh.md" >}}), close to the databases they feed.

Either way, you get the parallelism of [competing consumers]({{< ref "2026-02-15-eda-patterns-being-scalable.md" >}}) across shards while keeping events in order within each shard.

## CQRS: separate the writes from the reads

**Problem:** read and write operations are imbalanced, and one is hurting the other.

**Solution:** the **Command and Query Responsibility Segregation (CQRS) pattern**.

![CQRS: commands go to a command service and its write database; each change is published as an event through a broker to a query service that updates a read database, which answers queries](/img/posts/eda-patterns-data-handling/cqrs.svg)

Most systems use one data model for everything. That's fine until the reads and writes want different things. Writes (commands) want a normalised model that enforces business rules. Reads (queries) often want denormalised, pre-joined views for dashboards, search or reporting. When complex queries run against the same database that handles writes, they compete for the same resources and writes slow down.

CQRS splits the two:

- **Maintain separate command and query models**, usually in separate data stores. The command side validates and records changes. The query side holds views shaped for the questions people ask, and can be scaled and indexed independently.
- **Deliver every change from the command side to the query side, guaranteed.** When a command changes state, an event is published, and the query side consumes it to update its views. Lose one of those events and the read model drifts.

If that sounds familiar, it should. CQRS is mostly a combination of patterns we've already covered: guaranteed delivery of change events over messaging, with the query side being **eventually consistent** with the command side. A user who writes something and immediately reads it back might briefly see the old view, and your UI should plan for that.

CQRS adds moving parts, so use it where the read and write workloads really are different, not everywhere. Martin Fowler's [CQRS](https://martinfowler.com/bliki/CQRS.html) article is worth reading first: he is clear that it suits a minority of systems and adds real complexity.

## Wrapping up

Every pattern in this post leans on the same thing: change events that are delivered reliably to everyone who needs them. Eventual consistency depends on it, CQRS is built on it, and sharding makes it matter more because there are more places for data to live.

That wraps up the series. Across the three parts we've covered nine patterns: retry, idempotent processor and pub/sub for being distributed; async request-reply, queue-based load levelling and competing consumers for being scalable; and eventual consistency, sharding and CQRS for data handling. None of them are exotic, and that's the point. Name the ones you use, write them down, and your next new team member will thank you.

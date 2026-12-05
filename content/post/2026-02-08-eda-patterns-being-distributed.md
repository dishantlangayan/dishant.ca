---
title: "Being Distributed: Retry, Idempotency and Pub/Sub"
subtitle: "Three patterns for the problems that show up the moment your components sit on a network"
description: "Three EDA design patterns for distributed systems: retry with back-off, the idempotent processor for duplicates, and publish-subscribe for reaching n consumers."
date: 2026-02-08T09:00:00-05:00
author: "Dishant Langayan"
image: "/img/posts/eda-patterns-being-distributed/header.svg"
tags: ["design-patterns", "event-driven-architecture", "distributed-systems", "pub-sub", "messaging"]
categories: ["eda-design-patterns"]
series: ["EDA Design Patterns"]
series_total: 3
draft: true
---

> **TL;DR**
> - A design pattern is a reusable, named solution to a problem that keeps coming up. Writing down the ones your team uses is how new people get up to speed quickly.
> - **Retry** handles components that are briefly unavailable. The hard part is the parameters: how long, how often, and how to back off so you don't flood the thing you're waiting on.
> - **Idempotent processor** handles duplicates. Give every request a unique ID or sequence number so the receiver can tell a repeat from a genuine second request, and end up in the same state either way.
> - **Publish-subscribe** handles sending the same data to many, or unknown, consumers. Address messages by what the data is, not who should get it, and let an intermediary do the fan-out.

<!--more-->

My first encounter with design patterns was in my university days, learning about software engineering. I came across a very popular book back then, which by now has long been forgotten. It was called "Design Patterns: Elements of Reusable Object-Oriented Software", published in 1994. It was a foundational software engineering book by authors who were famously referred to as the Gang of Four. The book helped me early in my career to solve commonly occurring problems when writing software. Countless programs have been written using these patterns, all of which has fed into training today's AI coding models, yet most people don't think about them when vibe-coding. But design patterns are still very relevant for guiding AI coding models, as they provide architectural guardrails that keep AI-generated code from turning into an unmanageable tangle. Implementing the right pattern for the right problem will help your code survive beyond the prototype.

Just as those design patterns solved common problems in software engineering, event-driven architecture (EDA) brings its own set of common challenges and problems that can be solved by reusable patterns. In this blog series I will talk about patterns that I have come across the most in EDA.

## But first, why bother naming patterns?

Picture your team doubling in size next quarter. How do the new developers learn the way your systems are built? Some of it is code, some is documentation, and a surprising amount is tribal knowledge in a few people's heads.

The design patterns you rely on are one of the most useful things to write down. "We use idempotent processors for all order handling" tells a newcomer a lot in one sentence. It's part of the information repository that lets an event-driven transformation scale beyond the people who started it.

This series is not an exhaustive catalogue. There are excellent books and sites for that, and I'll link to some as we go. I've picked a handful of patterns that come up again and again when teams start building event-driven systems, and grouped them into three parts:

1. **Being distributed** (this post): retry, idempotent processor, publish-subscribe.
2. **Being scalable**: asynchronous request-reply, queue-based load levelling, competing consumers.
3. **Data handling**: eventual consistency, sharding, CQRS.

![Map of the EDA Design Patterns series: being distributed, being scalable and data handling, with being distributed highlighted](/img/posts/eda-patterns-being-distributed/series-map.svg)

## Problems that come with being distributed

In the [Distributed Computing Primer]({{< ref "2025-11-30-why-distributed-computing.md" >}}) we saw that distributing a system means its components live on different machines, possibly on different continents. That buys you scale and resilience, but the network between components brings its own problems. If this is your first distributed system, these three tend to bite first.

I'll use the simplest possible setup throughout: two components, A and B, working together over a network to deliver a service.

## Retry: when the other side briefly disappears

**Problem:** a component is transiently unavailable. The network blips, B restarts after a deploy, or a load balancer drops a connection.

**Solution:** the **Retry pattern**. If a call fails in a way that's likely to be temporary, try again.

![Retry with exponential back-off: A's first call to B times out, and later attempts wait 1, 2 and then 4 seconds before succeeding](/img/posts/eda-patterns-being-distributed/retry-backoff.svg)

Typical places you'll see it: A requesting configuration or initialisation data from B at startup, or a login request to an identity service.

It sounds like common sense, and a good pattern usually does. The interesting part is the parameters, because a naive retry loop causes real trouble.

* **Timeouts.** You can't retry until you've decided the first attempt failed. How long do you wait for a reply before giving up on it?
* **Finite or infinite?** Do you retry twice, ten times, thirty times? For the next five minutes and then stop? A service retrying forever to fetch config at startup might be fine. A user waiting on a login screen is not.
* **Is it the first connection or a reconnect?** Failing to connect at startup often means misconfiguration, and retrying hard won't fix it. Losing a connection that was working usually means a transient problem worth retrying.
* **Back-off and anti-flood.** This is the one people miss. If B is struggling and every instance of A keeps hammering it, your retries become an accidental denial-of-service attack. Space the attempts out, ideally with exponential back-off and some random jitter so clients don't all retry in lockstep.

Two good references if you're implementing this: the [Retry pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/retry) in the Azure Architecture Center, and AWS's write-up on [exponential back-off and jitter](https://aws.amazon.com/blogs/architecture/exponential-backoff-and-jitter/). Many messaging client libraries, like the Solace APIs, also have reconnect and retry settings built in, so check what yours gives you before writing your own loop.

## Idempotent processor: when the same thing arrives twice

**Problem:** the receiver gets duplicate or repeated data.

**Solution:** the **Idempotent Processor pattern** (you'll also see it called idempotent receiver or idempotent consumer).

![Idempotent processor: order 1042 arrives twice, the processor checks a store of seen IDs and discards the duplicate, while order 1043 for the same product is processed as new](/img/posts/eda-patterns-being-distributed/idempotent-processor.svg)

Retries are the main cause. A sends a new order to B, B processes it, but the acknowledgement gets lost on the way back. From A's point of view the request failed, so it retries, and B now sees the same order twice. Guaranteed messaging has the same effect: delivery is usually *at least once*, so a consumer can occasionally see a message again after a failure.

You can't make duplicates impossible in a distributed system, so you design for them from the start. An operation is **idempotent** if doing it several times leaves the system in the same state as doing it once. The goal is for B to recognise "this is order 1042 again" and not ship two parcels.

There's a subtlety. Sometimes a customer really does order the same product twice, and that's two valid orders. So the receiver can't just compare contents. The sender has to make each genuine request distinguishable.

How to implement it:

- **Sequence numbers or unique IDs.** The front end stamps each new order with an incrementing sequence number or a unique ID. A retry reuses the ID; a genuine second order gets a new one. On the receiving side, an integer comparison or a set lookup tells you whether you've seen it.
- **Duplicate detection and suppression.** Keep a record of IDs you've processed and drop repeats. If you don't have a natural ID, you can hash the order fields plus the submission timestamp and keep the hashes for a time window, say the last five minutes.
- **Redelivery flags.** Many brokers mark a message that may have been delivered before. JMS has the `JMSRedelivered` header, AMQP 0-9-1 has a `redelivered` flag, and Solace's APIs expose the same idea. It's a hint to run your duplicate check, not a substitute for one.

Gregor Hohpe and Bobby Woolf describe this as the [Idempotent Receiver](https://www.enterpriseintegrationpatterns.com/patterns/messaging/IdempotentReceiver.html) in *Enterprise Integration Patterns*. It pairs naturally with retry: retry makes sure things get through, and idempotency makes it safe to send them more than once.

## Publish-subscribe: when you don't know who's listening

**Problem:** you need to send the same data to many consumers, or to consumers you don't know about yet.

**Solution:** the **Publish-Subscribe pattern**.

![Point-to-point versus publish-subscribe: on the left A sends separately to B, C and D; on the right A publishes once to a broker topic and each subscriber gets a copy](/img/posts/eda-patterns-being-distributed/pub-sub.svg)

With just A and B, it's easy to have A address B directly. Then C needs the same data. Then D. Soon A has a list of every consumer in its code, and every new consumer means changing and redeploying A. That doesn't scale.

Think of a product catalogue. It's the golden source, and pricing, search, recommendations and the storefront all need every update. Or think of a heartbeat: a service announces it's alive whether zero or ten systems are watching.

The pattern has two parts:

- **Address by the data, not the target.** A publishes to a topic that describes what the data is, like `catalogue/product/updated`. It doesn't name any consumer.
- **Decouple through an intermediary.** A broker sits in the middle. Consumers subscribe to the topics they care about and the broker delivers a copy to each one. Adding consumer N+1 doesn't touch A at all.

This one is my favourite, and not only because I work at Solace, where pub/sub was literally in the product name for years. It's the heart of event-driven design. An event is a statement that something happened, and by its nature it can go to anybody who's interested. Pub/sub is what makes "anybody who's interested" cheap. If you want more background, the [event brokers and event mesh]({{< ref "2025-12-20-event-brokers-event-mesh.md" >}}) post covers how brokers do this at scale.

## Wrapping up

None of these patterns are complicated on paper. Retry, idempotency and pub/sub are close to common sense. What makes them patterns is that the details matter, and teams that write those details down avoid relearning them in production.

They also work as a set. Pub/sub gets events to everyone who needs them, retry keeps communication going through blips, and idempotent processing makes the inevitable duplicates harmless.

Next up in the series: patterns for **being scalable**. We'll look at how asynchronous request-reply stops services blocking on slow neighbours, and how queues and competing consumers help you survive traffic spikes.

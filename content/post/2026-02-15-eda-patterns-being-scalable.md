---
title: "Being Scalable: Async Request-Reply, Queues and Workers"
subtitle: "Three patterns that keep services responsive when neighbours are slow and traffic is spiky"
description: "Three EDA design patterns for scalability: asynchronous request-reply, queue-based load levelling for bursty traffic, and competing consumers to keep up."
date: 2026-02-15T09:00:00-05:00
author: "Dishant Langayan"
image: "/img/posts/eda-patterns-being-scalable/header.svg"
tags: ["design-patterns", "event-driven-architecture", "message-queues", "microservices", "scalability"]
categories: ["eda-design-patterns"]
series: ["EDA Design Patterns"]
series_total: 3
draft: false
---

> **TL;DR**
> - **Asynchronous request-reply** stops a caller sitting idle while a slower service works. Send the request, carry on, and match the reply when it arrives. You need to track outstanding requests and decide on timeout, retry and cancel rules.
> - **Queue-based load levelling** puts a queue between a bursty producer and a steady consumer. The queue absorbs the spike and the consumer works at its own pace.
> - **Competing consumers** runs several identical workers on the same queue so work gets done faster. It only works if each task can be processed independently.
> - The three stack: async requests feed a queue, the queue levels the load, and competing consumers drain it. Together they let you scale by adding workers instead of rewriting callers.

<!--more-->

Last time we looked at patterns for [being distributed]({{< ref "2026-02-08-eda-patterns-being-distributed.md" >}}): retry, idempotency and pub/sub. Those keep a distributed system *working*. This post is about keeping it *responsive* as load grows.

I'll stick with one example all the way through, because it shows how the patterns build on each other: a customer submits a new order, and the system has to accept it and send back a confirmation.

![Map of the EDA Design Patterns series with being scalable highlighted](/img/posts/eda-patterns-being-scalable/series-map.svg)

## Asynchronous request-reply: stop waiting on the slow one

**Problem:** a component is blocked waiting on a slower service.

**Solution:** the **Asynchronous Request-Reply pattern**.

![Synchronous versus asynchronous request-reply: in the synchronous timeline the caller is blocked for the whole call; in the asynchronous timeline it sends three requests in parallel and handles each reply as it arrives](/img/posts/eda-patterns-being-scalable/async-request-reply.svg)

Say the front end submits an order to an order service, which has to check stock, reserve payment and write to a database. That takes a couple of seconds on a good day. If the front end makes a synchronous call, its thread sits there doing nothing until the reply comes back. Chain a few of those calls together and the latencies add up. We saw this cascading latency in the [REST vs messaging]({{< ref "2025-12-15-rest-vs-messaging-sync-async.md" >}}) post.

The asynchronous version separates sending the request from handling the reply. The front end sends the order with a **correlation ID** and a reply-to address, then gets on with other work. When the order service is done, it publishes the confirmation to that reply address, and the front end matches it up by correlation ID.

What you need to think about when implementing it:

* **Parallel instead of sequential.** If a request needs answers from three services, send all three at once and wait for the slowest, instead of waiting for each in turn. The total time becomes the longest call, not the sum of them.
* **Track outstanding requests.** The caller needs a table of requests in flight, keyed by correlation ID, so it knows what each reply belongs to and what is still pending. This is deferred execution: the work that depends on the reply is parked until the reply arrives.
* **Timeout, retry and cancel.** What if the reply never comes? Decide how long a request can stay outstanding, whether to retry (hello again, [idempotent processor]({{< ref "2026-02-08-eda-patterns-being-distributed.md" >}})), and how to cancel or tell the user. A request table without a timeout is a slow memory leak.

This pattern also works at the edge with plain HTTP. The service returns `202 Accepted` with a status link straight away, and the client polls or gets a callback when the work completes. The Azure Architecture Center describes that variant well in its [Asynchronous Request-Reply pattern](https://learn.microsoft.com/en-us/azure/architecture/patterns/async-request-reply). Inside your system, a broker with request-reply support makes the same idea much tidier: no polling, just a reply message.

## Queue-based load levelling: a shock absorber for traffic

**Problem:** bursty or overwhelming traffic.

**Solution:** the **Queue-Based Load Levelling pattern**.

![Queue-based load levelling: incoming order traffic spikes sharply, the queue fills and then drains, and the order service processes at a steady, flat rate](/img/posts/eda-patterns-being-scalable/load-levelling.svg)

Orders don't arrive evenly. There's a flash sale at noon, a marketing email goes out, a holiday weekend starts. If the order service has to handle every request the moment it arrives, it has to be sized for the worst spike of the year, or it falls over during that spike.

The fix is to put a queue between the producer and the consumer:

- **The queue is the shock absorber.** Orders go into a durable queue as fast as they arrive. The order service pulls from it at the rate it can sustain. A spike makes the queue deeper for a while, not the service slower or dead.
- **Communication is asynchronous.** The producer only has to hand the order to the queue, which is fast and reliable. It doesn't wait for the order to be processed. This is why async request-reply comes first: once the caller isn't blocking, you're free to put a queue in the middle.

You size the consumer for the *average* load plus some headroom, rather than the peak, and let the queue cover the difference. That's usually a big saving.

The trade-off is latency during a spike. An order that lands at the back of a deep queue waits its turn. For order acceptance that's often fine: you can confirm "we've got your order" immediately and confirm processing a little later. For things that need an answer in milliseconds, a queue alone isn't enough, which leads to the next pattern. Azure's [Queue-Based Load Leveling](https://learn.microsoft.com/en-us/azure/architecture/patterns/queue-based-load-leveling) page is a good reference.

## Competing consumers: when one worker can't keep up

**Problem:** a processor is too slow and falls behind.

**Solution:** the **Competing Consumers pattern**.

![Competing consumers: one orders queue feeds three identical order service instances, each taking a different order, with a fourth instance that can be added as the queue grows](/img/posts/eda-patterns-being-scalable/competing-consumers.svg)

Load levelling buys time, but if orders keep arriving faster than one order service can process them, the queue just keeps growing. At some point you need more processing power.

Competing consumers is the answer: run several identical instances of the order service, all reading from the same queue. The broker hands each order to exactly one of them. Add instances when the queue grows, remove them when it shrinks. I touched on this in the [message-oriented middleware]({{< ref "2025-12-10-message-oriented-middleware.md" >}}) post as the elasticity you get "almost for free" with queues.

Two things have to be true for it to work:

* **You can run multiple instances.** The service must be stateless enough that any instance can pick up any order. Shared state belongs in a database or cache, not in one instance's memory.
* **Each task can be processed independently.** If order 1043 must be processed after order 1042, two workers taking them in parallel can get them the wrong way round. If ordering matters, you need to keep related messages together, for example by partitioning the queue on customer ID so one customer's orders always go to the same worker. Duplicates matter here too: if a worker crashes mid-order, the broker redelivers it to another, so idempotent processing is a must.

Azure's [Competing Consumers](https://learn.microsoft.com/en-us/azure/architecture/patterns/competing-consumers) page covers the details, including poison messages and scaling rules.

In the Solace Event Broker, you can achieve this by setting a queue's [access type](https://docs.solace.com/Messaging/Guaranteed-Msg/Queues.htm#queue-access-types) to `non-exclusive`. See the [Queue section]({{< ref "2025-12-30-solace-event-broker-terminology.md#queue" >}}) of my Solace Event Broker terminology post for the difference between `exclusive` and `non-exclusive` queues.

## How the three fit together

These patterns are most useful as a stack. Async request-reply means the front end isn't blocked, so it can drop orders onto a queue. The queue levels out the bursts. Competing consumers drain the queue as fast as you need, and you scale by adding workers instead of rewriting anything upstream.

That's also why event brokers tend to offer all three out of the box: request-reply with correlation, durable queues, and load-balanced delivery across consumers on a queue.

## Wrapping up

Being scalable is less about raw speed and more about not letting one slow or overloaded component hold everything else up. Stop blocking, absorb the spikes, and add workers when you need them.

Next up, the final part: patterns for **data handling**. Once data lives in several places, keeping it in sync gets interesting. We'll look at eventual consistency, sharding and CQRS.

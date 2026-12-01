---
date: 2026-12-01
title: "Two Correct Reads, Two Catalogs: Local Cache and Cross-Path Agreement"
tags: [distributed-systems, cache, consistency, caffeine]
---

# Two Correct Reads, Two Catalogs: Local Cache and Cross-Path Agreement

## Background

A chat-room service stores its emoji catalog in MySQL. Two paths show that catalog to the same user:

- The emoji panel lists the tabs and emojis of one scene, such as the public room.
- Sending a gift unlocks the emoji bound to that gift and pushes an unlock message to the sender.

Neither path could query MySQL on every call. The catalog was cached in Redis for about ten minutes, and each process kept another copy in a Caffeine cache. A timer reloaded a few scene keys into that local cache about once a minute. The first run was jittered so the instances would not stampede.

After an operator published a new emoji into an existing tab, the panel showed it within a minute. Gifts sent over the next few minutes did not unlock it. There was no error: the unlock handler loaded its catalog, found no binding, and returned. Once some instance did see the new row, it sent the unlock message. The user then opened the panel on another instance, and the emoji was still missing.

The row in MySQL was valid the whole time. The panel and the unlock handler were reading two different snapshots.

## Problem

The check a user can make in one visit is:

1. If the panel shows the emoji, a gift sent now must be able to unlock it.
2. If the unlock message has arrived, the next time the panel opens the emoji must be there.

Both paths may lag the publish. They may not lag each other. A delay after the operator clicks save is acceptable when the panel and the unlock handler are late together. One of them ahead of the other is the bug.

One refresh entry had also been left off the timer, so a single process could hold a new panel list and an old unlock list at the same time. That was a missed config. Putting the entry back on the timer would have made that process agree with itself. It would not have made two processes agree.

Each process runs its own timer, and the first run is jittered:

```java
scheduler.scheduleWithFixedDelay(
    this::reloadScenes,
    30 + ThreadLocalRandom.current().nextInt(30),
    60,
    TimeUnit.SECONDS);
```

Healthy instances stay up to one full interval apart. The panel request is load-balanced onto whichever instance is free. The gift is handled by whichever consumer takes the message. Those two instances do not share a heap, so the same cache key still has two values:

- The panel instance reloaded a few seconds ago and shows the emoji. The unlock instance still has the previous list, so the gift does nothing.
- The unlock instance reloaded first, wrote the ownership row, and sent the message. The next panel request lands on an instance that has not reloaded, so the emoji is not there.

A shorter interval only shrinks the window. The two reads disagree until the slower instance reloads. The timer also copies Redis rather than MySQL, so a just-reloaded local entry can still be a stale Redis value. Refreshing more often does not put the cluster on one clock.

## Solution

For this pair of paths, drop the process-local catalog and read Redis on the request.

```text
panel   ─┐
         ├─ one Redis entry for the catalog ─ MySQL on miss
unlock  ─┘
```

Redis is one copy. The panel and the unlock handler then see the new catalog, or both still see the old one. They can no longer diverge because the calls landed on different machines. A Redis read here is about a millisecond, and both paths already make other remote calls. The local copy was saving that read and charging a split the user can see.

That is the whole fix for the agreement bug. Invalidating Redis on publish is a different fix, and only needed when the remaining lag against MySQL is also too long. Delete the catalog key when the operator saves. The next read on any instance reloads MySQL and fills Redis once. Every instance observes that fill. None of them has a private copy to keep serving the previous list.

A local timer cannot do either job. Its phase belongs to one process, and the value it loads is whatever Redis still holds.

## Reflection

We need to be careful about introducing a local cache in strong-consistency scenarios.

A local cache is a private copy. Its TTL and refresh timer belong to one process, so two instances can hold different values for the same key and both be on schedule. Redis is one copy and one clock: every instance reads the same value, or the key is missing for all of them. "Refreshed every minute" describes one process, not the cluster.

That is acceptable when a value is consumed inside one process and the user will not compare it with another instance's read. It is not acceptable when the scenario requires the reads to agree. Here the panel and the unlock handler are one such scenario: if the panel shows the emoji, the gift must unlock it, and if the unlock message arrives, the panel must show it. Those calls land on different instances. A private copy makes that agreement accidental. Keep the local cache out, and read the shared cache.

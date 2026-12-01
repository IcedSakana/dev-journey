---
date: 2026-10-08
title: "What a High-Fan-Out Joiner Failure Reveals About Wide Tables"
tags: [distributed-systems, wide-table, elasticsearch, data-synchronization, mysql]
---

# What a High-Fan-Out Joiner Failure Reveals About Wide Tables

## Background

The gift album service stores user lighted-album records in `user_album_light_record`. Online responses also need gift-pool data, album configuration, gift levels, and the display name of the user who first lighted an album. To avoid joining all of these tables for every request, the service pre-expands the fields into an internal wide-table index.

The failure came from the display-name association. The main table is `user_album_light_record`, while the name comes from `user_profile`:

```text
user_album_light_record.source_user_id = user_profile.user_id
```

One `source_user_id` was referenced by more than ten thousand rows in the main table. When that user changed their display name, the wide-table Joiner tried to refresh all affected documents and the synchronization failed.

## Problem

### What the wide-table platform is

The wide-table platform is an internal data-synchronization and query service. It is not a general-purpose database such as MySQL or Elasticsearch. The current flow can be summarized as:

```text
MySQL business tables + change events
        ↓
Wide-table Joiner: associations, filters, denormalization, routing
        ↓
Elasticsearch wide-table index
        ↓
Query gateway: SQL-like queries
        ↓
album-service
```

The `MAIN` table in the configuration is the document's primary source. `SUB` tables provide additional fields. Gift configuration and gift-level data change infrequently, so they are good wide-table fields. A user's display name is mutable and has a different change pattern.

### Why one display-name change becomes thousands of updates

For a main-table change, the Joiner can work forward from one record:

```text
user_album_light_record changes
    → join album, pool, level, and user fields
    → build one document
    → write it through the owner_user_id routing key
```

When `user_profile.display_name` changes, the direction is reversed:

```text
user_profile.user_id = X changes
    → find every main record with source_user_id = X
    → rebuild all matching documents
    → write them through their different owner_user_id routing keys
```

There are two different UIDs here:

- `owner_user_id` is the user whose album was lighted and is the routing dimension.
- `source_user_id` is the user who caused the light; their display name is joined through this field.

One `source_user_id` can therefore affect many different `owner_user_id` values and many routings or shards. `oneToMany="false"` only means that one main record matches at most one user row. It does not remove the reverse fan-out from one user row to thousands of main records.

### Was the wide table introduced for display-name search?

The current code does not support that conclusion. The wide-table query selects `display_name`, but filters by `owner_user_id`, scene, theme, time, and type. There is no display-name predicate or fuzzy search. The field is returned for display:

```java
albumRecord.setSourceDisplayName(obj.getString("display_name"));
```

The stronger explanation is that the wide table supports multi-table projection, filtering, sorting, and pagination. Display-name search may have existed elsewhere or in an older version, but it is not evidenced by this query path.

## Solution

### Separate good wide-table fields from bad ones

A field is usually a good candidate for a wide table when it is frequently queried, expensive to join online, relatively stable, and allowed to be eventually consistent.

Gift prices, gift levels, and album configuration meet those criteria. A display name is frequently shown, but it is mutable and one change can affect a large number of documents. It is a poor candidate for a high-fan-out reverse Joiner update.

### A better design for the display name

Keep `source_user_id` in the wide table and fill the current display name after the query:

```text
Wide table returns lighted albums
    → collect distinct source_user_id values
    → batch query the user service or user database
    → fill display names in memory
```

This preserves the wide table's filtering, sorting, and pagination benefits without rebuilding thousands of documents after every display-name change. The batch lookup must deduplicate user IDs and use an appropriate cache; otherwise the fix simply replaces one high-fan-out synchronization with an N+1 RPC problem.

If the product needs the display name at the time of the first light, the system should store a display-name snapshot when that event occurs. A historical snapshot and the user's current display name are different semantics and should not be modeled as the same field.

If the wide table must always contain the current display name, the reverse refresh should be paginated, retryable, rate-limited, and observable. Increasing the batch limit only makes one failure larger; it does not remove the fan-out.

### Why not query MySQL directly?

Direct database queries are not inherently wrong. For a small, user-scoped result, the service could query `user_album_light_record` and batch-load gift and user data. The full album-detail path, however, combines several configuration tables, multiple sort orders, and pagination. Moving all of those joins and sorts to the business database increases database read pressure and query complexity.

A practical split is:

```text
Stable query dimensions and static display fields → wide-table index
Mutable fields such as the current display name   → batch lookup at read time
Historical values such as the first-light name     → persisted snapshot
```

The right response to one synchronization failure is not to remove the entire wide table, and it is not to put every related field into it.

## Reflection

The root cause was not that wide tables cannot use joins. It was failing to estimate the reverse cardinality of a mutable association. A Joiner design should answer three questions before adding a `SUB` table:

1. How many `MAIN` documents can one changed `SUB` row affect?
2. Are those documents spread across routing keys or shards?
3. Is the field static configuration, current state, or a historical snapshot?

Wide tables trade write amplification for read simplicity. Stable dimensions are good candidates for denormalization. Mutable, high-fan-out fields should be read late or stored as snapshots.

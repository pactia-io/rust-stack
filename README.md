# @pactia/rust-stack

Stack package for Pactia: the Rust / Actix / Node backend profile.

```pactia
import @pactia/kernel;
import @pactia/rust-stack;

product Fleet {
  #rust-stack

  module fleet {
    service FleetService {
      #list
      #owner
      @api list_vehicles {
        > Newest first.
      }
    }
  }
}
```

Install with `pactia add @pactia/rust-stack`. Requires `@pactia/kernel` 1.2 or later, which defines `@stack`.

## Exports

| Symbol | Scope | What it says |
| --- | --- | --- |
| `#rust-stack` | product | Rust on actix-web and tokio, sqlx + PostgreSQL, redis, kafka, platform error envelope, cursor pagination, allowed and denied crates. Fills `@stack`. |
| `#list` | service | Cursor-paginated list, newest first, default page size 20, max 100. |
| `#paginated` | service | Overrides the page size (`page_size`, default 20). |
| `#owner` | service | Rows are filtered to the authenticated caller; admins see all. |
| `#buyer` | service | Only the buyer in a transaction may call this operation. |
| `#create` | service | Insert with validated body; returns the created resource. |
| `#database` | service | sqlx + PostgreSQL backed service with committed migrations. |

## Versions

Semver tags on this repository (`v1.0.0`, …). Published tags are never moved.

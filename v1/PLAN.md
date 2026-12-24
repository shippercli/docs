---
description: "What `shipper plan` previews, how to use it safely, and how to read create and reuse intent."
section: "CLI Commands"
order: 61
---

# Plan

`shipper plan` previews what `shipper apply` expects to do. It does not preview `shipper destroy`.

## When to Run It

- before apply in production
- after changing lifecycle-related configuration

## Example

```bash
vendor/bin/shipper plan api --profile=production
```

## What to Look For

- site create vs reuse
- database create vs reuse
- server create vs reuse

## Related Pages

- [Resource Lifecycle](./RESOURCE_LIFECYCLE.md)
- [Site Lifecycle](./SITES.md)
- [Database Lifecycle](./DATABASES.md)
- [Server Lifecycle](./SERVER_LIFECYCLE.md)

## Failure Modes

- misreading temporary resource ownership: review lifecycle docs before apply

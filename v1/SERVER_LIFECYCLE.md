---
description: "How Shipper provisions, reuses, and cleans up servers as part of a deployment profile."
section: "Deployment Features"
order: 35
---

# Server Lifecycle

This page explains how Shipper manages server provisioning per profile.

## Overview

Server lifecycle support lets a profile:

- reuse an existing server
- create a managed server on demand
- destroy or retain managed servers after temporary environments are cleaned up

## Example

This example uses the [Ploi](/providers/ploi) `spec` fields.

```yaml
projects:
  api:
    provider: ploi
    profiles:
      production:
        branch: main
        domain: "api.example.com"
        infrastructure:
          server:
            mode: existing
            id: 1337

      preview:
        branch: "${GITHUB_HEAD_REF}"
        domain: "api-preview-${GITHUB_PR_NUMBER}.example.com"
        infrastructure:
          server:
            mode: create
            cleanup: destroy
            spec:
              name: "api-preview-${GITHUB_PR_NUMBER}"
              credential: "42"
              region: fra1
              plan: vc2-1c-2gb
```

## Modes

### `existing`

Reuse a known server. Set `infrastructure.server.id` to its provider identifier.

### `create`

Provision a managed server for the environment. Describe the server under `infrastructure.server.spec`. Ploi requires `name`, `credential`, `region`, and `plan`. Other providers define their own `spec` fields.

Shipper reads only `mode`, `id`, `cleanup`, `ttl`, and `spec` from the `server` block. It ignores other keys at that level.

## Cleanup Policies

### `destroy`

Remove a managed server when teardown is allowed and the server belongs to the deployment flow.

### `retain`

Keep the server after teardown.

### `manual`

Require explicit operator cleanup.

## Provider Differences

Server provisioning is not universal. Confirm support and exact fields on the provider page.

Ploi partially supports this contract for existing-server reuse and managed-server creation. Cleanup requires live account verification and is limited to the managed server identity derived by the provider; provider accounts and unrelated servers are not eligible for automatic destruction.

## Failure Modes

- assuming all providers can provision servers: verify feature support first
- using destroy cleanup for long-lived environments: prefer `existing` or `retain`
- missing ownership boundary for temporary infrastructure: review resource lifecycle expectations before cleanup

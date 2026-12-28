# EMAD V4 — Nodes + Xray compatibility repair

## Changes
- Preserved the previous repair that removes the custom forced-hide rule for Nodes, Groups, Hosts, Cores and Statistics. PasarGuard RBAC continues to control actual access.
- Removed the unsupported `sockopt.tcpNoDelay` JSON property from all generated inbound stream settings.
- Removed the same property from the `DIRECT` outbound.
- Kept the supported `tcpKeepAliveIdle` and `tcpKeepAliveInterval` values on `DIRECT`.
- Updated both the top-level source and the embedded `EMAD-PANEL-SOURCE.zip`.

## Counts
- 10 inbound listeners: 5 standard + 5 Clean-IP listeners.
- 8 normal Hosts by design: 5 standard + 3 Shield variants. Clean-IP hosts are only materialized when a usable IP list exists.
- 11 validation messages in the reported screen: 10 inbound entries + the `DIRECT` outbound.

## Unchanged
No database schema, user records, UUIDs, host remarks, domains, inbound tags, ports, WebSocket paths, group IDs, node-join secrets or subscription templates were intentionally modified.

## Deployment note
On the next Railway deploy/restart, the bootstrap re-applies its generated core config. That may briefly restart/reconnect the local core. Confirm the Core configuration validates and that the Node returns to Connected afterward.

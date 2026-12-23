# Running the proxy in K3s: investigation

Read-only investigation from the code, the packaging and traction-control's
`docs/deployment-modes.md`. Nothing was deployed, restarted or cut over.

## What exists today

- The RPM installs a hardened system unit (`packaging/bit-byte-block.service`):
  `DynamicUser`, a read-only system, no capabilities, no state on disk. The
  program holds no key or password.
- One process has one listener and one upstream port (defaults: 3333 and 3333).
  Serving the pool's high-difficulty port 4334 as well takes a second instance.
- Nothing limits where the process may connect.

## What the move would gain

An outbound allow-list by name. The `proxy` command needs DNS for, and TCP to,
only the configured primary and backup hosts on the pool port
(`solo.ckpool.org` and `eusolo.ckpool.org` by default). A Cilium `toFQDNs` rule
with that port covers it. The HTTPS status URL is used only by the `status`
command, so the pod does not need port 443.

systemd's `IPAddressAllow=` takes addresses, not names, so the host unit cannot
express the same rule without going stale when the pool's addresses change.

## Open questions

**LAN ingress.** The portfolio's `service` pattern puts a socket-activated
forwarder on loopback. Miners would need it on the LAN address instead, with the
firewall rule that the package's firewalld service gives today. The proxy would
then see the forwarder's address for every miner, so the journal would no longer
say which miner connected or dropped.

**Restarts.** The proxy is transparent and closes both sides of a session when
either closes. Subscription and authorization live between miner and pool, so a
restart of the pod or the forwarder drops every session, and each miner has to
reconnect and subscribe again. The code cannot tell us how quickly a given miner
does that, how much work it discards, or how the pool treats it. That needs a
test with a real miner held connected for several minutes (see
`LESSONSLEARNED.md`).

**Failover and DNS.** Failover is done in the process (primary, then backup, per
new connection), so it works unchanged if both names are allowed.

**Metrics and logs.** There is no metrics endpoint. The journal records accepted,
connected, closed and idle-timeout sessions and upstream failures; in a pod the
same lines would come from `kubectl logs`.

## Recommendation

Stay on the host unit unless pinning the outbound traffic is worth losing the
miner addresses in the log and maintaining a LAN forwarder beside the package.
If it is, scaffold with `scaffold_deployment_modes.py --kind service`, and test
restart behaviour with one miner before cutting over, never mid-round.

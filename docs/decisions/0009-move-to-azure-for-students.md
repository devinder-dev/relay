# 0009. Move to an Azure for Students VM

- **Status:** Accepted
- **Date:** 2026-12-16
- **Decided by:** Devinder Singh

## Context

Relay ran on a one.com VPS (4 vCPU, 8 GB). Its subscription was cancelled and ends on
22 December 2026, so Relay needed a new server with its data, domains and pipeline intact.

The plan was Oracle Cloud's Always Free Arm VM in Stockholm. From 28 November Oracle answered
every request for one with "Out of host capacity", and its capacity report on 8 and 11 December
showed no room for any size, from 2 OCPUs and 12 GB down to 1 OCPU and 4 GB.

Measured on one.com on 16 December, read-only: 0.26 CPU cores on average (load 0.16), 4.3 GB of
memory in use by Kubernetes (Prometheus alone 1.05 GB, Grafana 0.52 GB), and 14 GB of disk.

## Decision

Move Relay to one VM paid by the Azure for Students credit ($100 for 12 months, no card, so
nothing can be charged):

- **Size:** `Standard_B2s_v2` in Sweden Central: x86, 2 vCPUs, 8 GB, with a 64 GB Standard SSD.
  4 GB would be too small for the measured 4.3 GB. x86 keeps our amd64-only images unchanged.
- **As code:** the VM, its network, firewall and static IP (135.116.85.0) come from the `azure/`
  Terraform module in our `server` repository, in its own workspace `relay`.
- **Same cluster:** k3s v1.36.5, cert-manager v1.21.2, the platform files, and the monitoring
  charts at their pinned versions, rebuilt from this repository by `infra/server/README.md`.
- **Two firewall layers, as before:** Azure's network security group allows only inbound TCP 22,
  80 and 443; ufw runs inside with the same rules as on one.com.
- **Data through the backup:** the final backup was restored by its recorded VersionId and
  checksum (runbook 6g), not copied server to server.
- **Certificates copied with the other Secrets,** so the new server served valid HTTPS before DNS
  pointed at it. get.tech's lowest TTL is 2 hours, too slow to wait for Let's Encrypt to see the
  new address.
- **Our own address** joins one.com's in the SSRF guard and the worker's NetworkPolicy (#53).

## Alternatives

- **Oracle Always Free:** free with no time limit, but no capacity. Upgrading Oracle to Pay As You
  Go is reported to help with capacity, but isn't promised. Oracle stays the long-term free option;
  moving there would need arm64 images.
- **AWS Free plan credits:** only for new AWS customers, and the account closes after 6 months.
- **A paid VPS:** needs a card.

## Consequences

- The credit costs about $71.50 a month (VM $63.07, IP $3.65, disk $4.80; list prices read on
  16 December), so it lasts about six weeks running non-stop. Relay runs while it is shown, and is
  parked (`terraform destroy`) between times.
- **Parking loses the Secrets with the disk.** Before a park, save them privately or plan to
  recreate them: new passwords with `bootstrap-secrets.sh`, a new backup key with 6e, a new demo
  endpoint and its signing secret, and new certificates from cert-manager. The data itself is in S3.
- Every bring-back gets a new IP, so `OWN_ADDRESSES` in `api/src/ssrf.ts` and
  `k8s/platform/worker-egress.yaml` change with it (a test keeps the two equal), as do DNS and the
  deploy settings.
- Still one server: two API pods protect against a crashed process and make rollouts safe, not
  against losing the VM.
- The move, 16 December 2026: the API was down for about one minute (11:09:09 to 11:10:07 UTC).
  The final backup restored in 0.82 s and matched one.com in every check. A webhook went through
  the new server's worker (500, 500, then 200, signatures valid). Some of get.tech's DNS servers
  kept the old address for hours; by the next morning all answered the new one.

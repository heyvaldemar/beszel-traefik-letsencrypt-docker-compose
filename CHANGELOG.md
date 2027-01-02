# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/),
and this project adheres to [Semantic Versioning](https://semver.org/spec/v2.0.0.html).

## [Unreleased]

### Changed

- **`henrygd/beszel:0.21.2` moved to `henrygd/beszel:0.22.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`henrygd/beszel-agent:0.21.2-alpine` moved to `henrygd/beszel-agent:0.22.0-alpine`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.23] - 2026-12-18

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:941d9c397e4e…` to `sha256:1701c98c915d…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.22] - 2026-12-17

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:dfa0119fead6…` to `sha256:941d9c397e4e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.21] - 2026-12-11

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:e7db1d52872c…` to `sha256:dfa0119fead6…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.20] - 2026-12-09

### Security

- **`traefik:3.8` was rebuilt upstream**; the pin moved from `sha256:00c9734983e7…` to `sha256:e7db1d52872c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.19] - 2026-12-06

### Changed

- **Traefik 3.7 moved to 3.8.** Traefik 3.7 left support on 2026-11-23; 3.8.0 is the supported line. The pin moved from `3.7` to `3.8@sha256:00c9734983e7…` (the multi-arch index digest, checked against Docker Hub). Nothing in this template's Traefik configuration is on the 3.8 migration list: the changes are to the Kubernetes Gateway API and Ingress-NGINX providers, wildcard ACME hosts, BasicAuth passwords over 1024 bytes and path-sanitising edge cases. Deployment Verification runs the stack on it.

### Fixed

- **ShellCheck 0.12.0 no longer fails this template's CI.** The test scripts had `grep -q` at the end of a pipe under `pipefail`. `grep -q` quits at the first match, the producer can then die of SIGPIPE, and the pipeline's exit code becomes a race: a check could fail or pass by timing. They now read the whole stream (`grep PATTERN >/dev/null`), which keeps the same meaning without the race (ShellCheck SC2337). The lint job runs ShellCheck 0.12.0 pinned by digest instead of `:stable`, so a new ShellCheck arrives as a refresh on a branch and not as a red main.

## [1.1.18] - 2026-11-24

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b7b1b31e6440…` to `sha256:649c6476d4c4…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.17] - 2026-11-14

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c1ea95f3b3ea…` to `sha256:b7b1b31e6440…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.16] - 2026-11-13

### Changed

- **`henrygd/beszel:0.21.1` moved to `henrygd/beszel:0.21.2`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`henrygd/beszel-agent:0.21.1-alpine` moved to `henrygd/beszel-agent:0.21.2-alpine`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.15] - 2026-11-12

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f4bb143d1135…` to `sha256:c1ea95f3b3ea…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **An index pushed again over the same build is no longer reported as drift.** The daily pin check compared each pin with the digest the tag's index has now and failed on any difference, so a publisher re-pushing the index over the very same images (a platform added, an attestation rewritten) turned it red for an image nobody rebuilt, and no pin would ever move to turn it green. It now also compares the linux/amd64 build under both digests, the one CI runs and proves: the same build passes with a notice naming both digests, a new build fails as drift exactly as before, and a build that cannot be read still fails.

## [1.1.14] - 2026-11-06

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:68ae5fe5b64c…` to `sha256:f4bb143d1135…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:2e0b81d60597…` to `sha256:bfe7ceb9f09e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.13] - 2026-11-04

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:e9338a01a433…` to `sha256:68ae5fe5b64c…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.12] - 2026-10-31

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1336e85aaed2…` to `sha256:e9338a01a433…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.11] - 2026-10-27

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:c8a121e4bb13…` to `sha256:1336e85aaed2…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.10] - 2026-10-23

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:d406446bc05b…` to `sha256:2e0b81d60597…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.9] - 2026-10-23

### Changed

- **`henrygd/beszel:0.21.0` moved to `henrygd/beszel:0.21.1`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`henrygd/beszel-agent:0.21.0-alpine` moved to `henrygd/beszel-agent:0.21.1-alpine`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:22a759fb803a…` to `sha256:c8a121e4bb13…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.8] - 2026-10-22

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:6d3e069ee484…` to `sha256:22a759fb803a…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:822614ea121e…` to `sha256:d406446bc05b…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.7] - 2026-10-22

### Security

- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:5291449c3df7…` to `sha256:822614ea121e…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.6] - 2026-10-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:0f6150202bc1…` to `sha256:6d3e069ee484…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.5] - 2026-10-16

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:575fa15b1350…` to `sha256:0f6150202bc1…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Added

- **CI fails on an anonymous volume.** A `VOLUME` an image declares and no mount covers becomes an anonymous volume: never backed up, and replaced by an empty one on `down`/`up`. The deployment verification now inspects every container it starts and fails on one, unless `.github/anonymous-volumes` lists it with the reason. GLPI's data lived in exactly such a volume from 2026-08-31 to 2026-10-11.

## [1.1.4] - 2026-10-09

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:b588cb566045…` to `sha256:575fa15b1350…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.1.3] - 2026-10-07

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:24841fe2de73…` to `sha256:b588cb566045…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

### Fixed

- **`update.sh` no longer stops without a word when a release adds a variable and no compose file requires one.** The search for `${VAR:?}` came back empty, and under `pipefail` that empty result ended the script with status 1 right after it listed the new variables.
- **`update.sh` stops on a `.env` it cannot read, before the checkout.** It used to fall through: every new required variable read as "not set", or, with none, the tree moved to the new tag and `docker compose up` failed on the permission. Now it names the file, its owner and mode, and changes nothing.

## [1.1.2] - 2026-10-03

### Changed

- **`henrygd/beszel:0.20.0` moved to `henrygd/beszel:0.21.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`henrygd/beszel-agent:0.20.0-alpine` moved to `henrygd/beszel-agent:0.21.0-alpine`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

## [1.1.1] - 2026-09-28

### Security

- **The HTTPS entry point's read timeout is no longer zero.** `BESZEL_READ_TIMEOUT` and
  the fleet-wide `TRAEFIK_READ_TIMEOUT` defaulted to `0s`, which tells
  Traefik to wait for a request body for ever. A request that carries a
  `Content-Length` and sends no body then holds its connection until the
  connections run out, the shape of CVE-2024-28869, which Traefik closed in
  2.11.2 by giving that timeout a default. The comment justified the zero
  with the length of the responses this stack serves; a long response is
  the write timeout's business, and that stays `0s`. The default is now
  `60s`. The dashboard's live charts are long responses, not long requests, so Traefik's own 60 seconds is enough here.

## [1.1.0] - 2026-09-26

### Added

- **Traefik's timeouts also answer to the fleet-wide names.**
  `TRAEFIK_READ_TIMEOUT`, `TRAEFIK_WRITE_TIMEOUT` and `TRAEFIK_IDLE_TIMEOUT` now
  set the HTTPS entry point's timeouts here as in every other Traefik template
  in the fleet. When set they win; `BESZEL_READ_TIMEOUT`, `BESZEL_WRITE_TIMEOUT`, `BESZEL_IDLE_TIMEOUT` keep working exactly as before,
  and a deployment that sets neither gets the same defaults.

## [1.0.3] - 2026-09-23

### Fixed

- **CI had never run the restore script.** The test restored with its own
  copy of the commands. The script read `DATA_PATH` and `DATA_BACKUPS_PATH`
  from the shell that ran it rather than from `.env` or the stack, so a path
  set in `.env` was not the one it listed or cleared, and it cleared with
  `rm -rf dir/*`, which leaves every dotfile of the newer state in place. It
  now takes every path and name from the running backups container, accepts
  the backup file name as an argument, starts the application again whatever
  happens, and CI runs it: a file written before a backup and deleted after it
  must be back once that backup is restored.

### Changed

- **The freshness check has its own workflow, Pin Freshness.** It ran inside Deployment Verification, whose badge is the one at the top of this README. Across the fleet, nine red runs in ten were a pin one version behind - which the fleet's triage moves within the day - and a reader cannot tell that from a stack that does not boot. The badge now says whether the stack boots. The job itself is unchanged.

## [1.0.2] - 2026-09-21

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:1c32e7c36820…` to `sha256:24841fe2de73…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.1] - 2026-09-20

### Changed

- **`henrygd/beszel:0.19.0` moved to `henrygd/beszel:0.20.0`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.
- **`henrygd/beszel-agent:0.19.0-alpine` moved to `henrygd/beszel-agent:0.20.0-alpine`.** The freshness check reported the lag; the deploy job booted the stack on the new image before this landed.

### Security

- **`traefik:3.7` was rebuilt upstream**; the pin moved from `sha256:f86a2cab1b5c…` to `sha256:1c32e7c36820…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.
- **`alpine:3.22` was rebuilt upstream**; the pin moved from `sha256:14358309a308…` to `sha256:5291449c3df7…`. Same version, same tag, a rebuilt base image — the usual shape of a security fix in a base layer.

## [1.0.0] - 2026-09-11

First release. A production deployment of Beszel behind Traefik, built to the
fleet standard established in
[keycloak-traefik-letsencrypt-docker-compose](https://github.com/heyvaldemar/keycloak-traefik-letsencrypt-docker-compose).

### Added

- **Beszel 0.19 behind Traefik with Let's Encrypt TLS.** Five images pinned by
  `tag@sha256:<digest>` in the compose `x-images` block: the hub, the agent, a
  Docker socket proxy, Traefik, and a plain alpine for the backups sidecar.
- **The agent pinned to the `-alpine` variant, which is a requirement and not a
  preference.** The default agent image is built `FROM scratch`: no shell, no
  `smartctl`, and therefore no S.M.A.R.T. at all. It runs perfectly happily and
  silently monitors nothing about disk health — everything green, the question
  simply not asked. CI checks both halves: that the pinned reference carries
  `-alpine`, and that `smartctl` is in the image.
- **CI asserts the expected crash-loop is the expected one.** The agent's key
  and token are issued by the hub and cannot exist before it has run, so a
  fresh agent restarts every few seconds saying `no key provided`. The README
  tells you to ignore that — and an unchecked claim about an expected failure
  is how a genuinely broken agent goes unnoticed for a week, because a
  restarting container is precisely what the reader has been told to ignore. So
  the message is asserted, and any other reason fails the build.
- **The registration path checked as far as it can honestly be checked.** The
  deploy job creates an account from the CLI, signs in to the API with it, and
  reads back the ssh key that goes in `BESZEL_AGENT_KEY`. The per-system token
  is minted by the interface when you add a system and cannot be fabricated
  from outside; the README sends you there for it rather than pretending
  otherwise.
- **Neither the hub nor the agent holds the Docker socket.** A proxy holds it
  and denies `POST` — published on `127.0.0.1` rather than reached by service
  name, because a host-networked container has no Docker DNS to resolve one
  with. CI asserts the proxy's answers and both containers' mount lists.
- **S.M.A.R.T. and extra filesystems as opt-in override files.** A device node
  belongs to your host: naming `/dev/nvme0` in the base file means the stack
  refuses to start anywhere that node does not exist, including the CI runner
  that proves this template works.
- **A backup loop that reads its own archive back before naming it a backup**,
  an end-to-end suite requiring `data.db` in the archive by name, a restore
  script, `update.sh`, resource limits and reservations, and OpenSSF Scorecard.

### Notes

- **The hub reaches the agent over a unix socket, not the network**, and that
  is forced rather than chosen: the agent runs with host networking and the hub
  does not, so neither can see the other's loopback and no Docker DNS name
  resolves for both. This is why `Host` in the Add System dialog is
  `/beszel_socket/beszel.sock` and not an address.
- **Host networking on the agent is required.** Without it the agent measures
  the container's network interface rather than the machine's and reports a
  busy server as idle — a number that is wrong rather than missing, which is
  worse.
- **`FILESYSTEM` must be a `/proc/diskstats` name.** `dm-0` on LVM, not the
  `/dev/mapper` path; `md0` for a software array. Get it wrong and you see disk
  usage with a permanently flat I/O chart.
- **Create the marker directories before using the extra-filesystems
  override.** Beszel charts a filesystem by watching a marker directory on it,
  and if that directory does not exist at container start, Docker creates it —
  as root, on whatever the path resolves to, which for an unmounted disk is the
  root filesystem. You get a chart that looks plausible and is measuring `/` a
  second time. With the marker on the disk itself, an unmounted disk gives an
  empty graph, which is a question rather than a quiet lie.
- **S.M.A.R.T. needs two capabilities, not `privileged: true`.** `SYS_RAWIO`
  for SATA passthrough and `SYS_ADMIN` for NVMe. They compose fine with
  `no-new-privileges`, because they are granted at container start rather than
  gained through a setuid binary.
- **Pass the controller, not the block device or a partition.** `/dev/nvme0`,
  not `/dev/nvme0n1`; `/dev/sda`, not `/dev/sda1`. And address USB disks by
  `/dev/disk/by-id`, because USB enumeration reshuffles `sd?` letters between
  boots.
- **Tarring a live SQLite file under write load can produce a torn snapshot.**
  At a monitoring hub's write rate this is not a real risk, and the read-back
  would catch an archive that does not open. Stop the hub for the few seconds
  the tar takes if you want it airtight.

[Unreleased]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.23...HEAD
[1.1.23]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.22...v1.1.23
[1.1.22]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.21...v1.1.22
[1.1.21]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.20...v1.1.21
[1.1.20]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.19...v1.1.20
[1.1.19]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.18...v1.1.19
[1.1.18]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.17...v1.1.18
[1.1.17]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.16...v1.1.17
[1.1.16]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.15...v1.1.16
[1.1.15]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.14...v1.1.15
[1.1.14]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.13...v1.1.14
[1.1.13]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.12...v1.1.13
[1.1.12]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.11...v1.1.12
[1.1.11]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.10...v1.1.11
[1.1.10]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.9...v1.1.10
[1.1.9]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.8...v1.1.9
[1.1.8]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.7...v1.1.8
[1.1.7]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.6...v1.1.7
[1.1.6]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.5...v1.1.6
[1.1.5]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.4...v1.1.5
[1.1.4]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.3...v1.1.4
[1.1.3]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.2...v1.1.3
[1.1.2]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.1...v1.1.2
[1.1.1]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.1.0...v1.1.1
[1.1.0]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.0.3...v1.1.0
[1.0.2]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.0.1...v1.0.2
[1.0.1]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/compare/v1.0.0...v1.0.1
[1.0.0]: https://github.com/heyvaldemar/beszel-traefik-letsencrypt-docker-compose/releases/tag/v1.0.0

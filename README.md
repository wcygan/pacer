# pacer

Brute-force, CS2-session-gated DOCSIS upload pacer written in **Blood** (`0.0.25`) for the ASUS GT-BE98 Pro (Asuswrt-Merlin, `aarch64`, Linux `4.19`, `glibc 2.32`) or a Linux host.

## Design (`v0.2.0`)

- **Brute-force fixed `2.5 ms` pacing while CS2 is active** (`400 pps`, `18 B` zero payload = `64 B` Ethernet / `75 B` DOCSIS MAC, `204.8 kbps`). Intentionally avoids idle-gap-only skipping so Broadcom hardware NAT offload (`Flow Cache` / `Runner`) cannot hide real packets and break the DOCSIS piggyback chain.
- **Accurate ~5 s session gating via `/proc/net/nf_conntrack`:**
  - Drops generic STUN port `3478` (no 24/7 false-ON from Discord/Tailscale/WebRTC).
  - Default Valve SDR / CS2 / FACEIT UDP ranges: `27000–27500`, `20000–20999`, `4379–4380` (configurable via `--ports`).
  - Auto-reads `/proc/sys/net/netfilter/nf_conntrack_udp_timeout_stream` & `nf_conntrack_udp_timeout` and tracks kernel TTL countdown (plus `packets=` deltas when `nf_conntrack_acct=1`) so lingering `120–180 s` `[ASSURED]` UDP flows shut off promptly once a match ends.
- **Zero-allocation background polling & TX hot loop:** Conntrack/lockfile polling runs on a dedicated background thread using a single reused `64 KiB` byte buffer (`@budget(max_heap_allocs: 0)` scanner) so `/proc` scans never stall the `2.5 ms` TX thread.
- **Socket QoS, timing & session labeling:** Unconnected UDP `send_to` (immune to stray ICMP `ECONNREFUSED`), `IP_TOS = 0x20` (`DSCP CS1` Bulk), optional `--spin-us` hybrid deadline spin, `tx_gap_p99_us` + `long_gaps_gt5ms` telemetry, and RFC 3339 UTC `idle <-> pacing` transition logging to `/tmp/pacer-sessions.log`.
- **Fail-closed safety latch:** Refuses to transmit whenever `--lock-file` (default `/jffs/pacer-lock`) exists, even if `--force` is passed.

## Build & Test

```sh
blood test
blood check
blood lint
blood build -o pacer
```

### Cross-compile for ASUS GT-BE98 Pro (`aarch64`, Linux 4.19, static musl)

Because Asuswrt-Merlin’s `/lib64` ships only `libc.so.6` (no `libdl.so.2`), build a **100% static `aarch64-unknown-linux-musl` binary** (zero shared-library dependencies) using `BLOOD_CPU=generic blood build --target aarch64-unknown-linux-musl` linked against an Alpine `linux/arm64` `musl-dev` sysroot.

## Example Usage

```sh
# Local smoke test (10 packets to loopback)
./pacer --target 127.0.0.1:54321 --force --max-packets 10 --lock-file /tmp/no-such-lock --session-log /tmp/pacer-test.log

# Router deployment (fail-closed first: touch /jffs/pacer-lock before launching)
/jffs/bin/pacer --target <reflector-ip>:54321 --gaming-ip <gaming-pc-ip> --mode zero
```

To pause pacing cleanly during unassisted baseline measurements:

```sh
touch /jffs/pacer-lock
```

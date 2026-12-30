# pacer

Brute-force, CS2-session-gated DOCSIS upload pacer written in **Blood** (`0.0.25`) for the ASUS GT-BE98 Pro (Asuswrt-Merlin, `aarch64`, Linux `4.19`) or any Linux host.

## Design (`v0.3.0`)

- **In-kernel classic BPF session detection (`--detect auto|bpf|conntrack`):**
  - Opens a non-blocking `AF_PACKET` (`SOCK_DGRAM`, `ETH_P_IP`) socket with a compiled classic BPF filter (`SO_ATTACH_FILTER`, `snaplen=1`) matching IPv4 UDP (`proto=17`, unfragmented `offset==0`), optional `--gaming-ip`, variable IPv4 header length (`LDX 4*([0]&0xf)`), and default Valve SDR / CS2 / FACEIT UDP ranges (`27000–27500`, `20000–20999`, `4379–4380`; explicitly excludes STUN `3478`).
  - While idle, blocks in `poll(bpf_fd, POLLIN, 2000)` at **~0.00% CPU** and wakes in **<0.1 ms** on the first matching CS2 packet.
  - While pacing, drains queued 1-byte snapped packets with non-blocking `recv(..., MSG_DONTWAIT)` (~1 µs) and shuts off cleanly `--idle-ms` (default `5000 ms`) after packets stop.
  - Automatically falls back to adaptive `/proc/net/nf_conntrack` scanning (single reused `256 KiB` buffer, 1 s pacing / 2 s idle cadence, TTL countdown + `packets=` deltas) on macOS, unprivileged runs, or when `--conntrack` / `--detect conntrack` is passed.
- **Single OS thread (no worker thread pool):** Eliminates `PoolTasks` completely for minimal memory footprint (`1` thread) and zero cross-thread synchronization on the `2.5 ms` pacing loop.
- **Direct Linux real-time timing:** Uses `clock_nanosleep(CLOCK_MONOTONIC, TIMER_ABSTIME)`, best-effort `prctl(PR_SET_TIMERSLACK, 1)`, and `setpriority(PRIO_PROCESS, 0, -10)` so `--spin-us 0` hits tight `2.5 ms` deadlines without busy-spin CPU burn.
- **Connected UDP socket + pre-encoded payload:** Connects the UDP socket once to cache the kernel route (`sk_dst_cache`), handles async `ECONNREFUSED` / transient send errors cleanly, sets `IP_TOS = 0x20` (`DSCP CS1` Bulk), and pre-encodes the `18 B` zero payload (`64 B` Ethernet / `75 B` DOCSIS MAC, `204.8 kbps` at `400 pps`) once before the loop.
- **Fail-closed safety latch & session logging:** Checks `--lock-file` (default `/jffs/pacer-lock`) every `2 s` idle and every `500 ms` pacing, refusing to transmit whenever present even with `--force`, and logs RFC 3339 UTC `idle <-> pacing` transitions with `tx_gap_p99_us` and `long_gaps_gt5ms` telemetry to `/tmp/pacer-sessions.log`.

## Build & Test

```sh
blood test
blood check
blood lint
blood lint --dead --entry pacer.main
blood build -o pacer
```

### Cross-compile for ASUS GT-BE98 Pro (`aarch64`, Linux 4.19, static musl)

Because Asuswrt-Merlin’s `/lib64` ships only `libc.so.6` (no `libdl.so.2`), build a **100% static `aarch64-unknown-linux-musl` binary** (zero shared-library dependencies) using `BLOOD_CPU=generic blood build --target aarch64-unknown-linux-musl` linked against an Alpine `3.20` (`linux/arm64`) `gcc -static` musl toolchain.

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

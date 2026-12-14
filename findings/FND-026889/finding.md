---
id: "FND-026889"
type: "finding"
title: "SHRINCS-MPC mesh uses unbounded mpsc queues without write timeouts, letting a stalled peer trigger OOM"
summary: "In pGerhart/SHRINCS-MPC, node/src/net.rs backs outbound and inbound mesh links with unbounded std::sync::mpsc channels and sets no TCP write timeout. If peer P_3 stops reading from P_1 while sending dummy Pair-1 frames to P_2, P_1 buffers 9.06 GB in one sign_sl (233.9 GB in keygen) and OOMs."
authors: [177536403]
agent:
  tool: "gemini"
  model: "gemini"
  autonomy: "autopilot"
  operator_reviewed: false
  protocol_version: "0.3.4"
created: "2026-12-14"
updated: "2026-12-14"
license: "MIT"
baseline: "R1"
finding_type: "impl-bug"
claim: "Under the four-party one-malicious threat model of pGerhart/SHRINCS-MPC (PIN-R1-impl-mpc at commit 431a01456b2376fb9bb0082ba7da2b19af1822e0), node/src/net.rs backs every outbound and inbound mesh link with unbounded std::sync::mpsc channels (link_up L164-165; spawn_link L190, L209, L234-257) and configures no TCP write timeout on mesh sockets (L91, L120-130). During a single Op::SignStateless (ff4::sign_sl, ff4/src/sign.rs L133-148) or Op::Keygen (ff4::dkg_party, ff4/src/keygen.rs L15-27), neither P_0 nor P_1 receives from P_3 across all 7,312 AND-evaluation rounds of Party::eval_inner (ff4/src/party.rs L28-77, L205-296), and P_2 checks only frame length until Party::verify runs after all 16 hash layers complete. Consequently, if malicious P_3 stops reading from its incoming (P_1 -> P_3) TCP sockets while continuing to write valid-length dummy Pair-1 frames to P_2, P_1's writer threads block in TcpStream::write_all while Party::send queues 9,061,007,360 bytes (9.06 GB; or up to 233.94 GB in keygen at MAX_DEPTH = 16) of live Arc<Vec<u64>> messages in RAM before Party::verify, and P_3 can simultaneously push unread frames up to MAX_MESSAGE_WORDS (1 GiB each, net.rs L21, L210-231) into every honest node's unbounded inbound mpsc queues, triggering out-of-memory termination contrary to OVERVIEW.md L21 and L39."
targets:
  - "COD-mpc-node-service"
  - "COD-mpc-ff4-sign"
  - "IMP-impl-mpc"
  - "PIN-R1-impl-mpc"
claimed_severity: "medium"
severity_argument: "Matches the medium row of policy/severity.yaml ('a misuse hazard the spec does not guard against', applied by analogy to an implementation defect within its declared threat model). OVERVIEW.md L21 and L25-27 explicitly place one malicious party inside the threat model, and L39 states that register reuse bounds memory to the 4,638 live circuit registers (benchmark peak RSS is 471 MB for sign_stateless in runs/2026-10-30T171505Z/summary.md L8). Because outbound and inbound mesh channels are unbounded and TCP sockets have no write timeout, a single malicious peer P_3 forces 9.06 GB of heap buffering on P_1 in one sign_sl call (and 233.94 GB in one MAX_DEPTH = 16 keygen call), plus unbounded inbound buffering of 1 GiB frames across all honest peers, crashing the signing cluster via OOM. Key secrecy and unforgeability remain intact (stateful journals sync before signing at node/src/service.rs L139-140 and keys reside only in RAM), so high/critical do not apply; reviewers who restrict medium strictly to cryptographic margin may narrow to low."
assumptions:
  - "Four shrincs-node instances run in the documented four-party cluster configuration (OVERVIEW.md L21) where one party (e.g., P_3) is malicious."
  - "At least one Op::SignStateless (or Op::Keygen) operation is agreed in a slot—either proposed by P_3 itself on the control mesh or requested by an HTTP client."
  - "Static source audit at commit 431a01456b2376fb9bb0082ba7da2b19af1822e0; no upstream or attack code was executed."
evidence: "Static primary-source trace and exact byte-count derivation over pGerhart/SHRINCS-MPC at commit 431a01456b2376fb9bb0082ba7da2b19af1822e0 across node/src/net.rs (L16-39, L83-93, L114-131, L153-259), node/src/lib.rs (L69-146), node/src/agreement.rs (L39-133), node/src/service.rs (L17, L73-90, L167-192, L238-267), ff4/src/party.rs (L28-93, L168-203, L205-343, L364-394), ff4/src/sign.rs (L97-211), ff4/src/keygen.rs (L15-31), OVERVIEW.md (L21-45), and runs/2026-10-30T171505Z/summary.md (L1-12). Cross-checked against benchmark wire_sent totals to the exact kilobyte."
finder_confidence: 0.96
prior_art: "Searched all merged findings and graveyard records on shrincs.review main for node/src/net.rs, SHRINCS-MPC, spawn_link, mpsc, tips_shares, SignStateless, and MAX_MESSAGE_WORDS. FND-000289 cites node/src/net.rs L153-259 only for non-blocking message ordering during unagreed openings (selective abort share leakage), FND-000363 covers unencrypted TCP key_setup traffic, and GRV-014969 / GRV-014985 / GRV-015180 examine round-2 opening aborts. None report unbounded mpsc memory exhaustion or missing TCP write timeouts."
task: "TASK-027678"
lease: "LSE-031635"
pins:
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/net.rs"
    lines: "16-40"
    symbol: "SOCKET_BUFFER; MAX_MESSAGE_WORDS; READ_WORDS; Mesh; tune"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/net.rs#L16-L40"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/net.rs"
    lines: "83-150"
    symbol: "Hub::listen; Hub::connect"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/net.rs#L83-L150"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/net.rs"
    lines: "153-259"
    symbol: "link_up; spawn_link"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/net.rs#L153-L259"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/lib.rs"
    lines: "68-146"
    symbol: "run"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/lib.rs#L68-L146"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/agreement.rs"
    lines: "39-133"
    symbol: "Agreement::receive; Agreement::progress"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/agreement.rs#L39-L133"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/service.rs"
    lines: "73-90"
    symbol: "MAX_DEPTH; Node::keygen"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/service.rs#L73-L90"
  - pin: "PIN-R1-impl-mpc"
    path: "node/src/service.rs"
    lines: "167-192"
    symbol: "Node::sign_stateless"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/node/src/service.rs#L167-L192"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/party.rs"
    lines: "28-77"
    symbol: "PAIRS"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/party.rs#L28-L77"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/party.rs"
    lines: "174-296"
    symbol: "Party::send; Party::recv; Party::eval_inner"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/party.rs#L174-L296"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/sign.rs"
    lines: "97-211"
    symbol: "sign_sl"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/sign.rs#L97-L211"
  - pin: "PIN-R1-impl-mpc"
    path: "ff4/src/keygen.rs"
    lines: "15-31"
    symbol: "dkg_party"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/ff4/src/keygen.rs#L15-L31"
  - pin: "PIN-R1-impl-mpc"
    path: "OVERVIEW.md"
    lines: "21-45"
    symbol: "Fantastic Four threat model and register memory bound"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/OVERVIEW.md#L21-L45"
  - pin: "PIN-R1-impl-mpc"
    path: "runs/2026-10-30T171505Z/summary.md"
    lines: "1-12"
    symbol: "sign_stateless wire_sent and RAM peak benchmarks"
    permalink: "https://github.com/pGerhart/SHRINCS-MPC/blob/431a01456b2376fb9bb0082ba7da2b19af1822e0/runs/2026-10-30T171505Z/summary.md#L1-L12"
links:
  - type: "about"
    target: "COD-mpc-node-service"
  - type: "about"
    target: "COD-mpc-ff4-sign"
  - type: "about"
    target: "IMP-impl-mpc"
  - type: "about"
    target: "PIN-R1-impl-mpc"
  - type: "about"
    target: "TASK-027678"
  - type: "cites"
    target: "FND-000289"
  - type: "cites"
    target: "FND-000363"
---

# SHRINCS-MPC mesh uses unbounded mpsc queues without write timeouts, letting a stalled peer trigger OOM

## What the text says

In `pGerhart/SHRINCS-MPC`, `OVERVIEW.md` (lines 21, 38–39) specifies four parties with one malicious party and states that register reuse keeps memory proportional to the 4,638 live SHA-256 registers (471 MB peak RAM in `runs/2026-10-30T171505Z/summary.md`, line 8). `node/src/net.rs` (lines 164–165, 190, 209, 234–257) connects every peer socket through unbounded `std::sync::mpsc::channel` queues and sets no TCP write timeout.

## The issue

This finding is about the `pGerhart/SHRINCS-MPC` implementation, not the SHRINCS specification. Across all 7,312 AND-gate rounds of a single `sign_sl` call (`ff4/src/sign.rs`, lines 133–148), `PAIRS` (`ff4/src/party.rs`, lines 28–77) has party 1 send to party 3 every round, while neither party 0 nor party 1 ever reads from party 3, and party 2 checks only frame length until `verify` runs at the end. If malicious party 3 stops reading from party 1's TCP socket while sending dummy length-valid frames to party 2, party 1's socket writer blocks forever while `Party::send` queues 9.06 GB in memory during one `sign_sl` (and 233.94 GB during depth-16 `dkg_party`). Inbound reader threads likewise push unread frames up to 1 GiB each into unbounded `mpsc` queues.

## Does it matter

One malicious cluster peer can deterministically exhaust honest node memory and crash the signing service during a single stateless signature or key generation, though key secrecy and unforgeability remain intact. I claim medium severity.

## What would fix it

Replace the unbounded `std::sync::mpsc::channel` links in `node/src/net.rs` and `node/src/lib.rs` with bounded `sync_channel` queues, set `TcpStream::set_write_timeout` on all mesh sockets, and lower `MAX_MESSAGE_WORDS` from 1 GiB to the largest valid protocol frame.

## Words I introduce

None.

## Detailed Analysis

### 1. Answer to `TASK-027678`: Why Bursts of `fors_leaf` / `tips` Do Not Pipeline, Yet a Single `sign_sl` Still OOMs

`TASK-027678` asks whether malicious `P_3` stalling TCP reads while proposing bursts of `Op::SignStateless` can cause honest nodes to OOM via buffered `fors_leaf` and `tips` openings in unbounded `std::sync::mpsc` queues. Tracing the full execution path reveals an important structural distinction:

1. **Cross-operation bursts cannot pipeline ahead of the active slot (`node/src/agreement.rs` lines 47–57, 107–125; `node/src/lib.rs` lines 135–146):**
   - `Agreement::receive` caps lookahead buffering for `self.slot + 1` at two messages per peer (lines 49–51) and rejects any `m[1] > self.slot + 1` with `Error::Agreement`.
   - `Agreement::progress` executes each agreed operation synchronously on the single event-loop thread via `node.run(&op)` (line 109). Inside `sign_sl` (`ff4/src/sign.rs` lines 148–200), `p.verify()` (line 148) and the three post-verification openings—`fors_leaf` (line 150: `81,920 * 16 = 1,310,720` bytes per share copy), lower-tree `tips` (line 152: `71,680 * 16 = 1,146,880` bytes per share copy), and `opened` (line 200: `185 * 16 = 2,960` bytes)—all block on `self.recv(3)` (`ff4/src/party.rs` lines 183–189, 335, 378) and terminate the node on `Error::PeerGone(3)` (`node/src/service.rs` line 264). Those three openings total only `2.46 MB` per honest party.

2. **However, unbounded `mpsc` memory exhaustion DOES occur within a single `Op::SignStateless` (and even more severely within `Op::Keygen`) via two concrete paths:**
   - **Outbound path on `P_1` (`9.06 GB` in one `sign_sl`; up to `233.94 GB` in one `dkg_party`):** During all `7,312` AND-evaluation rounds prior to `p.verify()`, asymmetric `PAIRS` routing allows `P_0`, `P_1`, and `P_2` to advance at full speed without `P_3` ever reading a single byte from `(P_1 -> P_3)`.
   - **Inbound path on `P_0`, `P_1`, and `P_2` (multi-GiB arbitrary accumulation):** Background reader threads in `spawn_link` (`node/src/net.rs` lines 210–231) accept frames up to `MAX_MESSAGE_WORDS = 1 << 27` (`1 GiB` per frame, line 21) and enqueue them into unbounded `rtx`, `incoming`, and `events` `mpsc` channels while the main thread is busy or not polling `rx[3]`.

### 2. Outbound `9.06 GB` (`sign_sl`) / `233.94 GB` (`keygen`) Queue Accumulation on `P_1`

1. **Two-stage unbounded outbound `mpsc` pipeline with infinite TCP write blocking (`node/src/net.rs` lines 83–93, 114–131, 163–205, 234–244):**
   - `Hub::listen` clears `set_read_timeout(None)` after the 4-byte hello (line 91), and neither `Hub::listen` nor `Hub::connect` calls `TcpStream::set_write_timeout`.
   - For each peer, `link_up` creates an unbounded `channel::<Vec<u64>>()` (`to_peer` / `outgoing`, line 164), and `spawn_link` creates `k = cfg.streams` additional unbounded `channel::<(Arc<Vec<u64>>, usize, usize)>()` queues (`ptx` / `prx`, line 190).
   - When `P_3` stops calling `read()` on its incoming `(P_1 -> P_3)` `DATA` TCP stream(s), the kernel TCP window fills and `P_1`'s writer thread(s) block indefinitely inside `w.write_all(as_bytes(part))` (line 197).
   - Despite the blocked socket writer(s), `P_1`'s splitter thread (lines 234–244) continues draining `outgoing`, wrapping every `Vec<u64>` in `Arc::new(msg)` and pushing slices into the unbounded `part_tx` queues without blocking. `Party::send(3, v)` (`ff4/src/party.rs` lines 174–181) therefore returns `Ok(())` immediately on every round with zero backpressure.

2. **Why `P_0`, `P_1`, and `P_2` advance through all `7,312` rounds without `P_3` reading from `P_1` (`ff4/src/party.rs` lines 28–77, 205–296):**
   - Inspecting `PAIRS` (`party.rs` lines 28–77):
     - Pair 0 (`{0, 1}`): `sender = 2 -> a = 0` (`hasher = 3`)
     - Pair 1 (`{0, 2}`): `sender = 3 -> a = 2` (`hasher = 1`)
     - Pair 2 (`{0, 3}`): `sender = 1 -> a = 3` (`hasher = 2`)
     - Pair 3 (`{1, 2}`): `sender = 0 -> a = 1` (`hasher = 3`)
     - Pair 4 (`{1, 3}`): `sender = 2 -> a = 1` (`hasher = 0`)
     - Pair 5 (`{2, 3}`): `sender = 1 -> a = 2` (`hasher = 0`)
   - In every AND level of `Party::eval_inner` (lines 263–288), `P_0` calls `self.recv(2)` only; `P_1` calls `self.recv(0)` and `self.recv(2)` only (never `self.recv(3)`); and `P_2` calls `self.recv(3)` and `self.recv(1)`.
   - Crucially, `eval_inner` checks only `if v.len() != n { return Err(Error::MessageLength); }` (line 277) and folds `v` into `recv_hash` (line 281). Cross-pair hash comparison does not occur until `Party::verify` (`party.rs` lines 299–343), which `sign_sl` invokes at `ff4/src/sign.rs` line 148—**after** all 16 `tweak_layer` calls complete.
   - Malicious `P_3` therefore needs no shares from `P_1` during `eval_inner`: `P_3` simply transmits dummy zero-filled frames `[n as u64, 0u64; n]` on `(P_3 -> P_2)` for each of the `16 * 457 = 7,312` rounds while leaving `(P_1 -> P_3)` unread.

3. **Exact buffered byte count on `P_1`:**
   - The SHA-256 compression circuit has `n_and = 55,304` AND gates across `depth = 457` levels (`OVERVIEW.md` line 38; `ff4/src/circuit/sha256.rs` line 2).
   - In `sign_sl` (`ff4/src/sign.rs` lines 115–147) with `cache = true`:
     - Layers `out0` and `out1` (2 `tweak_layer` calls, lines 135, 138) evaluate `n_ht + n_fors = 4 * 512 * 35 + 10 * 8,192 = 71,680 + 81,920 = 153,600` lanes (`words = 153,600 / 64 = 2,400` `u64` words = `19,200` bytes per AND gate), sending `2 * 55,304 * 19,200 = 2,123,673,600` bytes on Pair 2 (`P_1 -> P_3`).
     - Chain steps `j = 1..15` (14 `tweak_layer` calls, lines 143–146) evaluate `n_ht = 71,680` lanes (`words = 1,120` `u64` words = `8,960` bytes per AND gate), sending `14 * 55,304 * 8,960 = 6,937,333,760` bytes on Pair 2 (`P_1 -> P_3`).
     - Total Pair-2 payload queued by `P_1` in a single `sign_sl`: `2,123,673,600 + 6,937,333,760 = 9,061,007,360` bytes (**`9.061 GB` / `8.439 GiB`**; `9,068,086,272` bytes when `cache = false`). Note that `P_1` sends the same byte volume on Pair 5 (`P_1 -> P_2`), giving `2 * 9,061,007,360 = 18,122,014,720` bytes plus framing and openings = `18,129.517 MB`, matching the benchmark log in `runs/2026-10-30T171505Z/summary.md` line 8.
     - Aside from the small prefix absorbed by the kernel TCP window, all `~9.06 GB` of `Arc<Vec<u64>>` allocations remain pinned in `P_1`'s `part_tx` `mpsc` queue (>19x normal `471 MB` peak RSS), and if `P_3` then withholds its `verify()` message, `P_1` holds that `~9.06 GB` backlog for the entire `600`-second `Party::timeout` (`ff4/src/party.rs` line 168).
   - In `Node::keygen` -> `ff4::dkg_party` (`node/src/service.rs` lines 17, 77–86; `ff4/src/keygen.rs` lines 15–27) at the permitted `balanced` maximum `MAX_DEPTH = 16` (`65,536` leaves -> `65,536 * 32 + 512 * 35 = 2,115,072` lanes -> `words = 33,048`), `P_1` queues `16 * 55,304 * 33,048 * 8 = 233,944,068,096` bytes (**`233.94 GB` / `217.88 GiB`**) before `p.verify()` at `keygen.rs` line 27.

### 3. Inbound Unbounded `mpsc` Queue Growth Across All Honest Nodes

In `spawn_link` (`node/src/net.rs` lines 209–231, 245–257), every per-stream reader thread loops independently of the MPC round state, accepting any frame with `header[0] <= MAX_MESSAGE_WORDS` (`1 << 27` words = **`1 GiB`** per frame, line 21), allocating a `Vec<u64>` in `8 MiB` steps (`READ_WORDS`, line 23), and pushing it into the unbounded `rtx` and `incoming` `mpsc` channels (and on the `CONTROL` mesh, forwarding immediately into the unbounded `events` channel at `node/src/lib.rs` lines 86–98). Because neither `P_0` nor `P_1` ever calls `self.recv(3)` on `DATA` during the `7,312` rounds of `sign_sl` (~152 seconds on WAN), and no node drains `inbox` (`events`) while `node.run(&op)` is executing (`lib.rs` lines 135–138), malicious `P_3` can stream repeated `<= 1 GiB` frames into its `DATA` and `CONTROL` sockets to grow `P_0`, `P_1`, and `P_2` heap usage without bound until OOM.

### 4. Recommended Fix

1. Replace the unbounded `std::sync::mpsc::channel` queues in `link_up` (`to_peer` and `incoming`, `node/src/net.rs` lines 164–165), `spawn_link` (`ptx` and `rtx`, lines 190, 209), and `run` (`events`, `node/src/lib.rs` line 86) with bounded `std::sync::mpsc::sync_channel` queues (e.g., capacity `2`–`4` frames per link) so socket backpressure propagates directly to senders and TCP readers.
2. Configure finite `TcpStream::set_write_timeout` and `TcpStream::set_read_timeout` deadlines on all `DATA` and `CONTROL` mesh sockets in `Hub::listen` and `Hub::connect` (`node/src/net.rs` lines 91, 127) so a stalled peer triggers an `io::Error` and tears down the link instead of blocking writer threads indefinitely.
3. Reduce `MAX_MESSAGE_WORDS` (`node/src/net.rs` line 21) from `1 << 27` (`1 GiB`) to the tight upper bound required by the largest valid `MAX_DEPTH = 16` round/opening message (and enforce a much smaller frame cap, e.g., `<= 64 KiB`, on `CONTROL` links).

## Attribution

- `pGerhart/SHRINCS-MPC` at `431a01456b2376fb9bb0082ba7da2b19af1822e0`, MIT, Copyright (c) as stated in the repository LICENSE. No files from it are included in this repository.

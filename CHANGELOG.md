# Changelog

All notable changes to this project are documented in this file.

The format is based on [Keep a Changelog](https://keepachangelog.com/en/1.1.0/).
The project has no versioned releases yet: every push to `main` republishes the
rolling `latest` build, so all entries are under `[Unreleased]`.

Entries with an `MFR-NNNN` id are Memorised Failure Rules: one per fixed bug,
stating the rule that keeps it from being reintroduced. Review them before coding,
and never prune or renumber them. Dates are when an entry was recorded.

## [Unreleased]

### Added

- `LICENSE`: BSD-3-Clause (2026-12-28).
- `krypton/`: project folder for Krypton with a README, licence, press kit and an unpublished landing page (2026-12-28).
  The Krypton documents moved here from `doc/vault-design/`, and their diagrams from `doc/diagrams/`.
- `krypton/doc/`: draft plan, walkthrough, screens, requirements, gaps and decisions for a sync library
  and a post-quantum password vault, Krypton, for several groups, with user stories and the approved screen design
  (2026-12-23, updated 2026-12-28).
  Mac and Windows come first, iPhone and iPad later. Includes a prompt for writing the user stories. Not implemented.
- `krypton/doc/stories/`: 142 user stories for the Mac and Windows release, with index, dependencies and coverage tables (2026-12-28).
- `--compact-code` flag, previously documented but missing (R-19, 2026-09-23).
- `--version` reports the wire protocol version (R-22, 2026-09-23).
- `ROI-fixes-Review-20260922.md`: remaining work ordered by ROI (Tier A/B/C/D),
  plus the owner decisions blocking it (2026-09-22).
- `doc/SESSION_RESUME_DESIGN.md`: design for SESSION_RESUME (2026-09-08). Not
  implemented: the architecture doc contradicts itself here (E3004 vs E3007 on
  expiry; "fresh handshake" vs the single-use code; 0x70 body and `LastSeqSeen`
  undefined), so decisions D1–D4 need operator confirmation first.
- Data-channel rejoin after a lost connection: `channel.rejoin` re-dials with a
  fresh CHANNEL_JOIN after 0.5/2/8 s (R-24, `a6d5c6f`, 2026-09-08). See MFR-0010.
- Live progress line on both sides, with smoothed rate and ETA (2026-09-07). The
  receiver total is a running sum of needed entries from `decideGroup`; the sender
  shows bytes sent only, as it cannot know receiver skips. See MFR-0007.
- `--stall-timeout` (default 60s) on both data-channel receives, through
  `Conn.RecvMsgTimeout` (2026-09-07). See MFR-0005.
- `--group-bytes` (default 512 MiB), the group-packing byte target (2026-09-07).
  See MFR-0006.
- 60s INFO heartbeat, `groups=… channels=… rate=…`, sampling bytes every 10s
  (`internal/obs/heartbeat.go`, 2026-09-07). `Stop()` is synchronous so callers can
  read shared state afterwards without a race.
- Adaptive channel tuner (REQ-PAR-004, §13.4, 2026-09-04): `decideRamp` plus a 2s
  sampler; +2 channels on >8% goodput gain, -1 on >8% regression, never retiring
  the last channel, stopping after 3 unproductive ramps (RISK-05). Unpinned runs
  start at `--min-channels` (4); `--channels` pins the count and disables the tuner.
  Which channel `retireOne` picks, and counting a ramp-down as unproductive, are
  readings of an underspecified §13.4: check them if tuning looks wrong.
  See MFR-0002.
- Sender accepts late CHANNEL_JOINs, up to `cfg.MaxChannels`, in a `join.accept`
  goroutine; without it the tuner cannot ramp up (2026-09-04).

### Changed

- **Breaking:** protocol version 1 → 2 (handshake, wire, plan digest, journal
  `sessionInfo`). v1 journals are invalidated and cross-version pairing is rejected
  (2026-09-07).
- Grouping is size-based: `computeGroups` opens a new group at 1024 entries or when
  `--group-bytes` would be exceeded. An oversize file gets its own group and entries
  are never split. `SessionParams.GroupSize u32` became `GroupBytes u64` (advisory)
  (2026-09-07). See MFR-0006.
- `make cover-check` passes `-coverpkg=./...`, so the root e2e test's coverage counts
  for every package it exercises. Isolated per-package figures for `sender`,
  `channel` and the root are therefore low while the total passes (2026-09-04).

### Fixed

- **MFR-0020** · sender/run · A count that is supposed to affect the EXIT CODE must
  be threaded to the exit decision — and must count only what actually justifies a
  non-zero exit. §14.6: Warn class never affects the exit code, so of the three walk
  skips only E6005 (unreadable directory = source content possibly missing)
  qualifies; E6006 (sockets, FIFOs, device nodes — "expected", never transferred)
  and E6007 (symlink cycle) do not. The original bug: the walker counted all three,
  reported them in SCAN_COMPLETE, then dropped them — they never reached
  SESSION_SUMMARY and the exit switch keyed on failures alone, so an unreadable
  subtree exited 0 (REQ-SCAN-032). The over-correction: counting all three made any
  tree holding one socket exit 1 on a byte-perfect run. When testing an exit code,
  assert the *reason* too (outcome "partial" with FilesFailed == 0), or a
  failure-driven exit 1 masquerades as the case under test. (2026-09-23)
- **MFR-0019** · receiver/queue · NEVER call a capacity-blocking push from the
  goroutine that pops the queue. The hard-link content fallback (MFR-0018) first
  used `pushGroup`, which blocks while the queue is full, from inside `finish()` —
  which runs on a fetcher worker, i.e. a popper. With the queue at capacity and
  every worker in that path, nothing was left to pop, so no slot could ever free:
  the drain deadlocked until the watchdog fired a misleading E9002 ("stalled" for a
  session that was not). Enqueue paths reachable from a worker use `pushFallback`,
  which never blocks and overshoots capacity by a bounded amount. Blocking
  backpressure is correct only on the decide side, which is not a popper.
  `pushFallback` must also ACCEPT on a closed queue: close means only "no new
  groups", and run.go closes as soon as decide finishes — which is ~20 min ahead of
  fetch (MFR-0004). Refusing there made the fallback inert for the normal case. It
  is safe because every caller still holds an item in flight, so pop cannot have
  returned ok=false yet. (2026-09-23) A test here must reproduce the production
  ordering: the first fallback test passed only because it enqueued before
  `q.close()`, which run.go never does.
- **MFR-0018** · receiver/hardlink · A hard-link secondary must NEVER depend solely
  on its primary publishing. Secondaries park until the primary resolves, so EVERY
  terminal outcome of a primary has to drain that parked list, not just the happy
  one. Four ways to leave the list stranded, all found here: primary resolved by
  SKIP (never publishes); link failure treated as warn-only; `clear()` on a failed
  link dropping the path but leaving the `seen` bit, so later entries park on a
  primary that already published and will never register again; primary failing
  permanently after retries, so nothing drains the list and the summary admits to
  one failure while several files are missing. A link failure falls back to fetching
  the secondary's content (§12.4 / REQ-FS-003); an unfetchable one is counted
  FilesFailed. The rule generalises: warn-only, or silently uncounted, is never an
  acceptable outcome for a file the plan says belongs in the destination. Two
  mirrored fallback paths exist (decide-side and fetch-side) — keep them on ONE
  implementation. Written twice, they drifted: only one reserved free space (§12.7)
  and only one grew the progress denominator. (2026-09-23)
- **MFR-0017** · plan/wire/record · Any control message assembled from an UNBOUNDED
  collection must be capped at build time against the record ceiling, not merely
  documented. GROUP_MANIFEST was capped by entry count and by *file* bytes, never by
  its own encoded size, so a deep or vendored tree produced a record above the
  ceiling, the sender died with E5003, and the resume journal replayed the same
  group forever — a deterministic, workaround-free failure on legal input. Cap by
  the real encoder's per-entry size, and when a field's true value is not known at
  build time (digests are hashed lazily, after grouping) use the wire's maximum so
  the estimate can only OVERestimate. An underestimate re-opens the bug. Keep the
  ceiling single-sourced: sender and receiver deriving it separately is a wire break
  waiting to happen. (2026-09-23)
- **MFR-0016** · sender/receiver run · BOTH sides must tell the peer why a session
  died. The receiver used to return from every fatal path without sending anything,
  so the sender saw a bare EOF on the control channel, treated it as a clean end of
  session, and exited 0 printing "ok" while the destination was broken (disk full,
  stall, protocol fault). Any new fatal path on either side must route through that
  side's notify-peer guard — send-once, skipped for a signal interrupt, best-effort
  so it can never block shutdown or become a second fatal. §14.4 / REQ-ERR-005: both
  sides log the same cause. Beware when testing this: a wrong-reason fatal (e.g. the
  generic E5001 "unexpected control message") produces the same non-zero exit, so a
  test MUST assert the peer's actual E-code reached the log, not merely that the
  exit was non-zero. (2026-09-23)
- **MFR-0015** · digest/cache · The digest cache key carries ctime at FULL timespec
  resolution (`CtimeSec` + `CtimeNsec`). Second granularity silently breaks the very
  guarantee ctime is there for: a rewrite preserving size and mtime that lands in
  the same wall-clock second as the previous ctime is a stale HIT and the receiver
  skips a file that changed. The cache is advisory for speed but authoritative for
  the skip decision, so the key must be exact. Any change to `CacheKey` or its codec
  must bump `cacheMagic` (now v2) so stale files are discarded by the existing
  version check. (2026-09-22)
- **MFR-0014** · receiver/fetch · An item-class error raised BETWEEN the FILE_HEADER
  and a terminal message (FILE_COMPLETE/FILE_ERROR) leaves the dead request's unread
  FILE_CHUNKs on the wire. The channel is desynced and MUST NOT serve another
  request: reusing it reads that tail as the next request's FILE_HEADER → E5001
  "unexpected message" → session-fatal. So a transient E7004 destination write error
  — the one code the catalogue marks "retried" — currently cannot retry, it kills
  the session. Tag such errors (`desynced`, which WRAPS the cause so
  GetCode/IsFatal/IsRetryable still see it), give the item its normal fate (retry
  with backoff, or fail once the budget is spent), then end the worker and rejoin
  (§7.3 row 1). Do NOT reuse `channelLost` for this: it discards the attempt count,
  so a persistent local write failure would rejoin forever instead of failing.
  FILE_CANCEL cannot help — the receiver never sends it, and `serve()` runs
  synchronously inside `run()` so the sender cannot read it mid-stream. (2026-09-22)
  Test lever: occupying `.esync/parts/<id>.part` with a directory forces a
  deterministic mid-stream EISDIR → E7001 (item-class, retryable) without fault
  injection.
- **MFR-0011** · receiver/fetch loop · When a fetch ends because the worker's
  context was cancelled, REQUEUE the item — never `q.done()` it. The adaptive
  tuner's `retireOne` (§13.4) cancels one worker's ctx while the session keeps
  running, so "ctx cancelled" does NOT mean "session over": `done()` there retires a
  file that was never fetched (a silent hole in the destination on an otherwise
  exit-0 run), counts it toward `waitDrained`, and swallows a fatal that another
  worker would have reported. This holds at BOTH cancel sites — the post-`fetchOne`
  switch and the `<-ctx.Done()` arm of the retry backoff (there the attempt is
  consumed first, `it.attempt++`, because the retry was already decided and
  counted). Keep the `ctx.Err() != nil` case ahead of the error classification: on a
  real shutdown the conn closes and the resulting transport error would otherwise be
  reported as a spurious E3005 fatal on a clean Ctrl-C. (2026-09-22) Test lever: a
  stub server that cancels before answering avoids a sleep race, since the fetcher
  is parked in the receive.
- **MFR-0010** · receiver-fetch/sender-servicer · NEVER map a raw data-channel
  transport error to a session-fatal E3005. A data channel that closes or errors
  mid-file is recoverable per ARCHITECTURE §7.3 row 1: requeue the in-flight file
  (do not fail/count it), end the channel worker, and rejoin with a fresh
  CHANNEL_JOIN (fresh channel id = fresh per-channel keys + seq; never reuse crypto
  state across physical connections). The sender must tolerate a servicer that dies
  with its connection — log, close the socket, and keep `join.accept` answering
  rejoins — and must drop the dead request WITHOUT resolving the file
  (`tracker.reqFailed(reqID, resolve=false)`), or its in-flight accounting leaks.
  Only a stall (per-receive deadline, half-open sender), a coded channel/record
  fault, or the LAST channel retiring with work still queued is E3005 (R-24).
  (2026-09-08) Commit `a6d5c6f`; tests in `internal/receiver/rejoin_test.go`.
- **MFR-0009** · plan/Build · Excluded directories must PRUNE their whole subtree,
  not just drop the directory entry. sys-set and user-filter matches on a directory
  mean its contents are never seen: no file ids, no digest contribution, no
  per-child exclusion record or count, and a later (even `+`) rule can never
  re-admit a path beneath them. Implement as two passes over the entry set —
  classify every entry (sys set first), collect the pruned directory prefixes, then
  drop anything beneath one — so the outcome stays a pure function of the entry set
  (P-SCAN-01 order independence holds when a child precedes its parent in the
  input). A per-entry-only exclusion (the pre-fix behaviour) silently transfers the
  contents of `.Trash-1000`, `__MACOSX`, `lost+found` and of every `--exclude`d
  directory, pollutes the manifest digest and the resume-journal identity (R-03).
  (2026-09-08) Commit `75fbff4`; tests in `internal/plan/prune_test.go`.
- **MFR-0008** · main/signal · `sender.Run`/`receiver.Run` each `signal.Notify` for
  SIGINT+SIGTERM and handle the first gracefully — which also disables the Go
  runtime's default die-on-SIGTERM. Every later signal, and plain `kill`, is then
  swallowed by the buffered channel, so only SIGKILL ends a wedged process. Keep
  `cli.go`'s `installSignalEscape` (both run paths, fed by `--shutdown-grace`,
  default 5s): after the first signal it exits 5 on a second signal or once grace
  elapses (§14.7 / §14.4). Also: `receiver.Run`'s `signal.watch` MUST `ctrl.Close()`
  after `s.fail` — `control.reader` is parked in `ctrl.RecvMsg()` with no rootCtx
  awareness and otherwise stalls the graceful drain for the full `workerStopGrace`.
  (2026-09-08) Tests: `TestSignalEscape{SecondSignal,GraceTimeout,NoSignal}` in
  `cli_test.go`.
- **MFR-0007** · sender/receiver run · Both `sender.Run` and `receiver.Run` MUST
  instantiate `obs.NewProgress` + `prog.Feed(...)` (inside `if !cfg.DryRun` on the
  receiver) with `defer prog.Stop()`, next to the heartbeat. The renderer existed in
  `internal/obs` from the first commit but neither run path ever created one, so
  `--progress-interval` did nothing and no progress line was ever shown — the
  operator's repeated "the progress bar still does not show". The heartbeat (a
  log-sink mechanism) is not a substitute: it does not write the stderr progress
  sink REQ-CLI-006/007 require. (2026-09-07)
- **MFR-0006** · plan/digest · The group-packing byte target (`--group-bytes`,
  `plan.Options.GroupBytes`) MUST NOT be folded into `computeDigest`. Grouping is
  transport tuning only; the manifest digest is the resume/peer-compat identity.
  Folding it would force a full re-transfer of an in-progress job whenever the
  operator retuned the group size (or the default changed between builds). The
  digest still folds a `u32` slot where `group_size` used to live — now a literal
  `0` — so on-disk journals from protocol v1 are invalidated by the version bump,
  not by this field. (2026-09-07)
- **MFR-0005** · channel/receiver-fetch · Every data-channel receive in the fetcher
  (`fetchOne`'s FILE_HEADER wait and its FILE_CHUNK loop) MUST go through
  `Conn.RecvMsgTimeout(cfg.StallTimeout)`, never bare `RecvMsg()`. Data channels
  carry no keepalive (only the control channel does), so a sender that accepts a
  FILE_REQUEST and then goes silent — process wedged, asymmetric partition, host
  half-open — parks `RecvMsg` on `ReadFrame` forever while the control keepalive
  stays happy (a wedged sender still answers PING). The receiver then hangs with no
  error and no journal progress until the operator kills it. Expiry is E3005 (fatal,
  non-retryable — retrying a dead conn just burns MaxRetries × StallTimeout per
  file); the session ends, the journal is retained, a re-run resumes. (2026-09-07)
- **MFR-0004** · sender/state · Never treat `groups_decided == total_groups` as the
  moment the sender's termination becomes *reachable*, and never arm a deadline on
  it. The receiver sends `GROUP_DECISION` at the head of `decideGroup`, *before* the
  `pushGroup` backpressure point and long before those files are requested — so
  under load the last decision can precede the last `FILE_REQUEST` by many minutes
  (observed: ~20 min, with `group.decide` spans of 1.1–1.4e6 ms for groups
  53/56/84/186 sitting blocked in `pushGroup`). The sender has no signal for "the
  receiver will issue no more requests" — there is no such R→S message in §9.2 — so
  `tracker.wait` bounds *inactivity* instead: after `allDecidedCh` it samples the
  monotonic `tracker.progress` counter (bumped by
  `reqStarted`/`reqCompleted`/`reqFailed`/`reqCancelled` and once per streamed chunk
  in `serve`) and fires E9002 only after a whole `--drain-timeout` with no movement.
  Bumping per *chunk* matters as much as per request: a single large file in the
  tail streams for minutes with no request-level event, and a request-only counter
  would kill it. The pre-fix deadline killed a healthy 43GB/176k-file run at exactly
  60s after the final decision burst (13GB of 43GB transferred, sender E9002 at
  14:44:10 vs last decisions at 14:43:12), which the operator saw as "an accounting
  defect; report with the log" — E9002 must mean *stalled*, never merely *slow*.
  (2026-09-07)
- **MFR-0003** · receiver/run · Start the `--drain-timeout` (E9002) watchdog only
  once termination is *reachable* (`decideWg.Wait()` + `q.close()` +
  `q.waitDrained()` — every group decided, need queue empty), never from when the
  fetch pipeline is first launched. (Originally this rule cited `sender/state.go`'s
  `tracker.wait` as the model to mirror; that was wrong — the sender cannot compute
  reachability at all. See MFR-0004.) Arming it at pipeline start makes
  `DrainTimeout` (default 60s) a cap on the *whole transfer*, not on the tail
  described by ARCHITECTURE §13.7 ("once reachable, terminate within drain-timeout")
  — any real transfer whose fetch phase runs past 60s (trivial on a multi-GB tree)
  hits `E9002 await SESSION_SUMMARY` mid-transfer and gets killed, even though it
  was still making steady progress (confirmed from a real 43GB/176k-file run:
  `group.decide` spans kept completing for ~60s after the watchdog fired). Once the
  root context is cancelled for some other reason, `workerStopGrace` still bounds
  how long Run waits for the decide/fetch goroutines to unwind — see `waitGrace`.
  (2026-09-07)
- **MFR-0002** · receiver/tune+queue · Gate a dynamically-grown pool's "stop calling
  `chWg.Add`" flag on the work queue actually being drained
  (`needQueue.waitDrained`: closed, empty, zero in-flight) — not on the earlier,
  weaker signal that no *new* work will be enqueued (`decideWg.Wait()` / `q.close()`
  returning). Gating on the weaker signal made the §13.4 adaptive tuner unable to
  ramp past its initial channel count on any transfer where decide finishes before
  fetch does (the normal case: decide is fast metadata work, fetch is the slow
  I/O-bound part) — `addChannel` silently returned `errPipelineDone` for the rest of
  the session, with no error surfaced, so the bug only showed up as "the tuner never
  ramps" under a real timed transfer, never in a build/vet/pure-unit-test pass.
  (2026-09-07)
- **MFR-0001** · receiver/decide · When materialising a directory from a
  GROUP_MANIFEST, create it mode 0o755 and defer the manifest mode+mtime to the
  end-of-session `applyDirMeta` pass (deepest-first) — a manifest dir with a
  read-only mode (e.g. 0o555/0o444) applied at creation time makes `PublishPart`'s
  rename of the first child fail with E7002 "permission denied". (2026-09-07)

### Security

- **MFR-0013** · sender/serve · `serve()` reopens the file BY PATH, long after the
  scan. Verify identity on the open fd (`Dev`/`Ino` from the plan entry, guarded by
  `e.Ino != 0` for platforms without stat support) plus `Mode().IsRegular()` BEFORE
  the first byte is sent. The end-of-stream manifest-digest check is not a
  substitute: it only fires once the content is already on the wire, so a symlink
  swapped in after the scan (same size, pointing outside the root) is exfiltrated in
  full and only then reported. Do NOT reach for `os.Root` here — `--follow-symlinks`
  walk mode legitimately serves content through symlinks that escape the root.
  (2026-09-22)
- **MFR-0012** · sender/acceptData · A listener deadline bounds `Accept`, NOT the
  `CHANNEL_JOIN` read behind it. Always `SetDeadline(now+HandshakeTimeout)` on the
  accepted conn before `handshake.AcceptChannel` and clear it after — without it any
  host on the LAN can connect, stay silent, and park `io.ReadFull` on a
  still-unauthenticated socket for the rest of the session, stalling the accept loop
  (REQ-NET-010: no code path may wait forever). The receiver's `dialOneData` comment
  claiming the sender already bounds its accept window was wrong. (2026-09-22)

[Unreleased]: https://github.com/thanosa75/esync/commits/main

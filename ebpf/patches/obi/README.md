# OBI patches

Patches here are applied in lexical order (`NNN-description.patch`) on top of the OBI
tag pinned by `ARG OBI_VERSION` / `OBI_REVISION` in `ebpf/Dockerfile`. The build and
`obi-patch-ci.yml` tolerate an empty directory.

## v0.15.2 rebase

Pinned to `b28e4e7fe0a01f1961b7c4747a13b8ff486d6fec`, using
`obi-generator:0.2.17` (the v0.15.2 Makefile default). The generator's multi-arch
digest is pinned in `ebpf/Dockerfile`.

| Patch | Decision | Upstream comparison |
| --- | --- | --- |
| 008 | Restack | Upstream's HTTP/2 probation state took value 4 of `sk_h2_conn_flag`; the upgraded state is now 5. No HTTP/1 upgrade parking upstream. |
| 009 | Stays removed | The fill invalidation and mapped-window bounds of [#3257](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3257), [#3298](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3298) and [#3304](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3304) are still in the base. |
| 010 | Restack | Upstream moved the existing-traceparent decode into its own tail call (`k_tail_parse_existing_tp`, slot 9), added the HTTP/2 probation state and rejects known-TLS sockets in `detect_h2`. Our three gate programs take slots 10 to 12 of a 13-entry jump table, and `tailcall_ctx` keeps upstream's new fields with a 6-byte tail pad. |
| 011 | Restack | Upstream still checks discovery only after the existing-trace and Go-gRPC routes. Only the comment describing the PID filter changed. |
| 012 | Keep unchanged | Upstream still enrolls every outgoing socket and backfills whole network namespaces. |
| 013 | Reworked | Upstream replaced the hashed (namespaced pid, pid-namespace inode) filter and its `pid_cache` with an exact bitmap indexed by the pid as OBI's `/proc` numbers it. `denied_pids` now uses the same single-pid key, and the cache eviction is gone with the cache. Explicit exclusions still take precedence over admitted parents. |
| 014 | Stays removed | [#3514](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3514) sizes the environment map with `validEnvCount()`. |
| 015 | Reworked | `inject_pids` uses the same single-pid key, derived with upstream's `obi_pid()` and `obi_parent_pid()`. Upstream still deletes Go HTTP/1 egress keys with unsorted ports. |
| 016 | Keep unchanged | No upstream equivalent. |
| 017 | Keep unchanged | No upstream equivalent. Upstream's span naming now appends the database to a command without a collection. |
| 018 | Keep unchanged | No upstream equivalent. |
| 019 | Keep unchanged | No upstream equivalent. |
| 020 | Restack | Upstream already imports `net` where the patch needed it. Upstream now reports `server.address` without the Host header's port. |
| 021 | Keep unchanged | No upstream equivalent. |
| 022 | Keep unchanged | No upstream equivalent. |
| 023 | Keep unchanged | No upstream equivalent. |
| 024 | Keep unchanged | No upstream equivalent. |
| 025 | Keep unchanged | No upstream equivalent. |
| 026 | Keep unchanged | No upstream equivalent. |
| 027 | New | No upstream equivalent. |
| 028 | New | The `resolve_local_port()` and `parse_full_sock_info()` helpers, their host test and the test stub are the ones upstream added after v1.0.0 in [#3992](https://github.com/open-telemetry/opentelemetry-ebpf-instrumentation/pull/3992), copied unchanged. Upstream uses them only for its network statistics; its `tcp_close` probe in the generic tracer still builds the key from `skc_num`. On a rebase past #3992, drop those hunks and keep the one in `k_tracer.c`. |
| 029 | New | No upstream equivalent. |
| 030 | New | No upstream equivalent. Upstream's `JdkHttpClientInst` links the JDK HttpClient selector thread to its caller in a similar way. |
| 031 | New | Changes `go.mod` and `go.sum` only: `andybalholm/brotli` v1.2.7, `gabriel-vasile/mimetype` v1.4.16, `mongo-driver/v2` v2.10.1, `golang.org/x/net` v0.64.0 and the OpenTelemetry modules v1.48.0, with the versions of other modules that these require. Upstream v1.0.1 still has the older versions. On a rebase, drop each module that upstream has at the fixed version or newer. |

Do not restore 009 ahead of 010: the upstream fill invalidation and mapped-window
bounds are part of the base. A successful fill can copy less than `msg->size`
after a failed pull; `http1_buf_size` carries that copied length across the gate's
tail calls so they cannot classify stale bytes beyond it.

### PID filter model

Upstream v0.15.2 numbers every process the way OBI's `/proc` does: the host
tgid when OBI runs in the initial pid namespace, its pid in OBI's namespace
otherwise (`obi_pid()` and `obi_parent_pid()` in `bpf/pid/pid.h`, configured by
the `pid_ns_mode` and `obi_pid_ns_ino` constants). `valid_pids` is one bit per
such pid. 013 and 015 follow it: `denied_pids` and `inject_pids` are hashes keyed
by that one u32, and userspace publishes the pid exactly as discovery and
`AllowPID` receive it, the number `PIDsFilter.ProcPIDs()` writes into the
bitmap. Nothing translates between namespaces any more.

### Verifier cost

Verified instruction counts on kernel 7.0.0-38, loading the injector
collections directly with production settings (`filter_pids` on, `inject_flags`
for both headers and TCP options). "Host" is the initial pid namespace,
"container" a pid namespace of its own, which makes `obi_pid()` search for its
level. The baseline is v0.14.0 with 008 to 016, measured the same way on the
same kernel. Unpatched v0.15.2 is measured in the initial pid namespace; in a
container its `obi_packet_extender` verifies at 21783.

| Program | v0.14.0 + patches | v0.15.2 + patches, host | v0.15.2 + patches, container | v0.15.2 unpatched, host |
| --- | --- | --- | --- | --- |
| `obi_packet_extender` | 4368 | 2747 | 6256 | 7844 |
| `obi_injector_tcp_connect` | 223 | 97 | 3595 | n/a |
| `obi_packet_extender_http1_request_line` | 48810 | 48810 | 48810 | n/a |
| `obi_packet_extender_http1_upgrade` | 102164 | 102164 | 102164 | n/a |
| `obi_packet_extender_http1_dispatch` | 4293 | 4249 | 4249 | n/a |
| `obi_sockmap_tracker` | 431 | 431 | 431 | 416 |
| `obi_sk_iter_tcp` | 324 | 324 | 324 | 285 |

Upstream's own tail programs keep their unpatched counts, except
`obi_packet_extender_detect_h2` (3368 to 3388, the never-inject check of 008);
the largest is `obi_packet_extender_write_msg_tp` at 391852.

The generic tracer, loaded by OBI itself with the `ebpf` settings the collector
ships (`track_request_headers`, `heuristic_sql_detect`, `context_propagation:
headers,tcp`) in a container pid namespace, verifies every program with all
patches applied. Its largest program, `obi_continue_protocol_http_tp`, stays at
498410 with and without the patches. The largest increases are
`obi_handle_buf_with_args` (53559 to 107963), `obi_kprobe_tcp_close` (57936 to
67492) and `obi_protocol_tcp` (156332 to 164863).

## Go discovery admission correction

Patch 015 corrects the admission assumptions in 011 and 012. Go-specific
tracing registers `PIDTypeGo` in userspace; the generic tracer publishes only
`PIDTypeKProbes` to `valid_pids` and only records its own connections in
`sock_pids`. Requiring those maps therefore suppresses socket-level propagation
for Go-specific tracing, including when no generic tracer is loaded.

The injector now publishes its own PID allow-list (`inject_pids`) from the
common tracer's `AllowPID` and retracts it from `BlockPID`. Explicit exclusions
are checked before admission on every send. Non-excluded workers still inherit
from a discovered parent. Parent and child are both numbered in OBI's pid
namespace, as upstream's `valid_pid()` numbers them, so inheritance also
follows a direct child into a nested pid namespace (`unshare --pid --fork`,
bwrap). A container started through Docker, containerd or podman is a child of
the runtime's shim, not of the process that asked for it, so it inherits
nothing from that process. The generic tracer's filter remains separate so
admitting Go cannot enable duplicate generic spans.

A required injector `tcp_connect` kprobe records socket admission in the dialing
task. The established sockops callback consumes that decision by socket pointer,
without depending on generic tracing or confusing identical network tuples.
Pre-existing sockets retain 012's per-process inode-scoped backfill.

The matcher also retries deferred exclusions once per second, independently of
new process events. Otherwise exclusions discovered before BPF maps load can
remain unpublished indefinitely on a quiet host.

Go HTTP/1 header injection also retracts its pending socket context using
sorted ports, matching publication. With a higher server port, the original
unsorted deletion left the socket injector armed and produced two headers.

The privileged socket tests cover HTTP headers, TCP options, and Go/gRPC with
Go and generic admission, removal, explicit denials, parent inheritance, denied
children, and PID filtering disabled. Egress-integrity CI runs separately with
Go-specific tracing enabled and disabled, including a real Go HTTP client in both port orderings.

## Java agent build

OBI embeds its Java agent as a jar, `pkg/internal/java/embedded/obi-java-agent.jar`,
which upstream commits prebuilt. A patch to the agent's sources
(`pkg/internal/java/agent/`) changes nothing until that jar is built again.
`ebpf/Dockerfile` builds it from the patched source in the stages `obi-java-jni`
and `obi-java-agent`, and the `obi-builder` stage puts it in place before it
compiles OBI. The two stages do what `javaagent.Dockerfile` of the pinned tag
does, with the same `golang` and `gradle` images: compare them with that file
when `OBI_VERSION` changes. `gradle build` also runs the agent's unit tests and
its format check (`spotlessCheck`), so a patch with unformatted Java fails the
image build; `gradle :agent:spotlessApply` in `pkg/internal/java` formats it.

The agent's version marker (`obi-java-agent-version.properties`) stays at 1 while
our patches keep the packets it sends compatible. A JVM cannot replace a Java
agent it has loaded, so a JVM that runs the agent of an earlier collector keeps
that agent until the application restarts.

## Current patches

* 008-never-inject-after-http-upgrade.patch
  Prevent OBI from injecting after HTTP upgrade (e.g. WebSocket) requests, which
  would break the connection.
* 010-default-deny-injection-gate.patch
  Invert tpinjector's HTTP/1 trust model. Upstream mutates any egress message
  whose first bytes look like a request method, which is why binary streams get
  corrupted; this makes injection opt-in instead. A new per-socket
  `sk_inject_gate` SK_STORAGE byte parks sockets permanently, checked at the top
  of `obi_packet_extender` before the existing-trace route can schedule a TCP
  option. On unparked sockets HTTP/1 injection now requires a complete request
  line — method, target, `HTTP/1.<digit>`, CRLF — in the freshly filled scratch
  buffer, and a request carrying an `Upgrade:` header parks the socket without
  being injected into. That last part is the client-side half of 008: the
  server's 101 arrives on ingress, which an egress-only sk_msg program never
  sees, so `tailscaled`'s control channel (Noise) and DERP client (binary
  frames) were unprotected. The confirmed-HTTP/2 chain is untouched, it is
  already default-deny.

  `Upgrade: h2c` is the exception and does not park. h2c is HTTP/2, not a
  tunnel, and the request asking for it is still plain HTTP/1.1, so it is
  injected into. Parking it only cost propagation, and that hit Java's
  `HttpClient` hardest: with its default version it asks for h2c on every
  cleartext request, servers refuse, and the keep-alive connection stayed
  HTTP/1 with no traceparent on any request. Whether the server accepted is
  still unknowable from egress, and after a 101 the injector's HTTP/2
  detection can miss a preface split across sends while a DATA payload opens
  with a complete request line. So the request moves the socket to an h2c gate
  state instead, in which only a request that itself asks for h2c is mutated.
  Everything else passes untouched, the HTTP/2 chain included, and drops any
  TCP option an earlier h2c request left pending on the socket (parking does
  the same). So an accepted h2c connection keeps the no-propagation it had when
  the request parked it, and clients that ask once and carry on in HTTP/1.1
  after a refusal lose propagation on the later requests. The first Upgrade
  field must be exactly `h2c` followed by CRLF: a list such as
  `h2c, websocket`, or a field cut off at the end of the copied window, parks.
  A later Upgrade field is not read, since scanning on blew the verifier's 1M
  limit; a request offering `h2c` and then a tunnel in a second field lands in
  the h2c state, where tunnel bytes stay untouched unless one message is itself
  a complete HTTP/1 request asking for h2c. The egress-integrity
  `declined-h2c`, `accepted-h2c`, `accepted-h2c-split` and
  `h2c-and-tunnel-upgrade` scenarios cover these.

  Parking stops injection, not observation. A parked socket, or one that left
  HTTP/1 through a 101, still gets the read-only `msg_buffers` fill before the
  program returns: once a socket is in the sockhash the `tcp_sendmsg` kprobe
  cannot read the payload itself and the generic tracer parses that copy
  instead. Returning before the fill dropped the client span of every later
  request on the connection, for example after a refused WebSocket upgrade.
  The egress-integrity `declined-upgrade` scenario covers this.

  Upstream's HTTP/2 states do not reopen either verdict. A send that tiles as
  HTTP/2 frames on a socket with no preface only puts it on probation, and the
  next send confirms or rejects it; both happen inside the HTTP/2 chain, which
  is reached only through `k_tail_http1_dispatch`. A parked socket returns in
  the entry program, and an h2c-gated one returns in dispatch unless the
  message is itself an HTTP/1 request asking for h2c, which does not tile as
  frames, so neither is ever sniffed onto probation or confirmed. The reverse
  order fails safe: on a socket already on probation, preface or confirmed the
  HTTP/1 gate is skipped as for any HTTP/2 socket, and an HTTP/1 request on a
  probation socket fails the frame walk and rejects it. `detect_h2` tests the
  never-inject states before upstream's TLS rejection, so that rejection cannot
  overwrite an upgraded socket; both are final. TLS sends never get a fresh
  fill, so the HTTP/1 gate refuses them as well.

  The gate's two bounded scans and the dispatch that follows them are three
  separate sk_msg programs (`k_tail_http1_request_line`,
  `k_tail_http1_upgrade`, `k_tail_http1_dispatch`). That is not decoration: the
  verifier keeps the exact loop offset each scan ends on, so a scan inlined
  ahead of other code re-verifies all of it once per possible offset. Inlined,
  `obi_packet_extender` hit the 1M complexity limit and the whole verdict
  program failed to load — which disables the injector silently rather than
  restricting it. A tail call ends the program, so each scan's fan-out reaches
  only the few instructions after it. For the same reason the request line is
  matched backwards from the message's first CRLF instead of forwards from the
  method token, whose seven possible lengths would enter the loop as seven
  states.
* 011-valid-pid-first.patch
  Its early gate is retained; 015 replaces its generic-only PID filter.
  Check OBI's discovery filter (`valid_pid`) at the top of
  `obi_packet_extender`. Upstream checks it only on the fall-through route, so
  the existing-trace and Go-gRPC coordination routes could mutate messages of
  processes that were never selected for instrumentation.
* 012-discovery-scoped-sockhash.patch
  Its inode-scoped backfill is retained. 015 replaces the original
  `sock_pids` enrollment dependency described below with injector-owned tracking.
  Make discovery exclusions real at the socket layer. Upstream puts *every*
  outgoing TCP socket in the instrumented cgroup into the `sock_dir` sockhash,
  which is not passive observation: `sock_hash_update` runs `sk_psock_init` ->
  `tcp_bpf_update_proto` and replaces the socket's `sk_prot` with the tcp_bpf
  one. Those paths have now stalled unrelated workloads three times (a GitHub
  runner's log stream, tailscaled's control-channel long poll). After this
  patch a socket is enrolled only if the process that opened it passed
  `valid_pid`.

  Why the enrolling callback could not just test `valid_pid` itself: it does
  not run in the owner's context, and on the supported kernel floor it cannot
  even ask. `BPF_SOCK_OPS_ACTIVE_ESTABLISHED_CB` is raised by
  `tcp_finish_connect` -> `tcp_init_transfer` (net/ipv4/tcp_input.c:6113), i.e.
  while the SYN-ACK is processed — normally NET_RX softirq on whichever CPU
  took the packet, so the current task is the interrupted one, or 0 for the
  idle task. Deciding discovery there would deny instrumented processes at
  random. `BPF_SOCK_OPS_PASSIVE_ESTABLISHED_CB` is further removed still: it
  fires for a child socket no task has returned from `accept()` yet. And
  `bpf_get_current_pid_tgid()` reaches `BPF_PROG_TYPE_SOCK_OPS` only through
  `bpf_base_func_proto()`, which did not offer it until v6.10 (Yonghong Song,
  "bpf: Allow bpf_get_[ns_]current_pid_tgid() in all program types"); an
  earlier draft of this patch used it and CI caught the consequence on
  ubuntu-22.04 — `unknown func bpf_get_current_pid_tgid#14`, injector not
  loaded.

  So the decision is read from where OBI already takes it correctly.
  `obi_kprobe_tcp_connect` (bpf/generictracer/k_tracer.c) runs at the first
  instruction of `tcp_connect()`, reached only through `sk_prot->connect` from
  `connect(2)` — or `tcp_sendmsg_fastopen()` for TFO — so the current task is by
  construction the process dialling. It already tests `valid_pid()` and, only
  then, records the connection in the `sock_pids` LRU keyed by the sorted
  `connection_info_t`. `bpf_sock_ops_active_est_cb` now looks that key up and
  enrolls only on a hit. The source port is final before `tcp_connect()` runs
  (`inet_hash_connect()` precedes it), so the entry exists and the key is
  stable by the time the established callback fires. The two key derivations
  agree by construction and OBI already relies on that in the other direction:
  `bpf_sock_ops_parse_hdr_cb` writes `incoming_trace_map` with
  `get_connection_info_ops()` + `sort_connection_info()`, and
  `find_trace_for_server_request()` reads it with a key built from
  `parse_sock_info()`.

  Nothing is attached that was not attached before, no new BPF program, no new
  map on the sockops side, and the only helper this adds to any program is
  `bpf_map_lookup_elem`, which has been in the unconditional part of
  `bpf_base_func_proto()` since sockmaps existed. The passive path is untouched,
  so inbound TCP-option parsing on server sockets behaves exactly as before.

  Prevention rather than eviction, because eviction is not available. Removing
  a socket from a sockhash means `bpf_map_delete_elem`, and since v6.10 the
  verifier only permits that for the program types in `may_update_sockmap()` —
  kernel commit 98e948fb60d4 ("bpf: Allow delete from sockmap/sockhash only if
  update is allowed"), which folded delete into the update allow-list after
  syzkaller hit the lock inversion of ff9105993240. `BPF_PROG_TYPE_SK_MSG` is
  not on that list, so `obi_packet_extender` — the one program that always runs
  in the sender's task context — cannot evict the socket it was called for; the
  program fails to load outright with `cannot pass map_type 18 into func
  bpf_map_delete_elem`, which would silently disable the injector. (That was
  measured, not assumed: the eviction design was built and run first.) Not
  enrolling is also strictly better than evicting: there is no window at all,
  rather than "off the tcp_bpf path after the first egress message".

  Exposure window: none for sockets opened while OBI is attached. A socket
  whose `connect()` predates OBI, or predates the discovery of its process, has
  no `sock_pids` entry and is simply never enrolled — losing propagation, never
  corrupting. The residual fail-open is an excluded process reusing a full
  4-tuple while the previous owner's LRU entry is still live, which lands on
  today's behaviour for that one socket. The `AllowPID` backfill is what
  recovers pre-existing connections, and it is scoped the same way: `iter/tcp`
  walks an entire network namespace and `struct sock` records no owner, so
  `AllowPID` now publishes the discovered pid's own socket inodes — read from
  its `/proc/<pid>/fd` links, matched in BPF against
  `sk->sk_socket->file->f_inode->i_ino` — into `iter_allowed_socks` for the
  duration of the walk. That also makes the walk per-pid rather than per-netns,
  since the allow-set is per-pid.

  Verifier cost: see the table under the v0.15.2 rebase.

  `ebpf/tests/egress-integrity` grows a `sockhash-scoping` scenario that proves
  it with a control: a second copy of the harness binary, at a path discovery
  does not match and reparented onto init (`valid_pid` deliberately inherits
  from the parent, so a direct child would be instrumented and rightly so),
  connects and reports its socket cookie before sending. `sock_dir` is then
  read through `bpf(2)` and must contain the harness's own socket and not the
  bystander's, both at establishment and after the bystander's one request —
  which must also arrive byte-identical and without a Traceparent, while the
  harness's identical request gets one.
* 013-deny-before-parent-fallback.patch
  Make discovery's exclusions real in the kernel. `valid_pid()` (bpf/pid/pid.h)
  looks the calling process up in the allow bitmap and, on a miss, retries with
  its parent's pid. That fallback is deliberate — it is how OBI follows
  an instrumented process into its workers, and 012's scenario depends on it
  staying intact — but userspace only ever *declined to add* an excluded process
  to the allow-list; nothing ever told BPF what had been excluded. So with
  `open_ports` discovery, where pid 1 is routinely instrumented and every
  process on the machine descends from pid 1, `exclude_instrument` meant nothing
  below the userspace pipeline. Observed live before this patch: an excluded
  `tailscaled` enrolled 2/2 into the sockhash, because systemd was discovered
  through open_ports.

  Semantics. A new `denied_pids` hash, keyed like the allow bitmap by the u32
  pid as OBI's `/proc` numbers the process, is consulted in `valid_pid` right
  after `obi_pid()` derives that number, ahead of both the allow bitmap and the
  parent fallback. Only the caller's *own* pid is looked up: a denied parent
  does not taint its children, because a supervisor the user excluded may
  legitimately fork the workload they asked for, and that workload has its own
  allow-list bit. Allowed processes and their non-excluded children are
  unaffected — the fork-following fallback is untouched. Upstream removed the
  `pid_cache` memo in v0.15.2, so nothing returns ahead of the lookup: a denial
  takes effect on the process's next event, and every event that reaches the
  filter (with `filter_pids` on) pays one extra hash lookup.

  An exact hash rather than a second bitmap: the deny set is small and sparse,
  and an exact key can never deny a process the user did select because of a
  stale or colliding entry, which would fail closed and silently stop
  instrumenting it.

  Who publishes it. The criteria matcher (`filterCreated` in
  pkg/appolly/discover/matcher.go) is the only component that evaluates
  `exclude_instrument`, and the only one that ever sees the processes it drops:
  an excluded process never becomes an Instrumentable, so it never reaches the
  attacher and `BlockPID` could not carry this. It publishes when a process
  matches an exclusion and retracts when the same pid matches the criteria
  instead; `filterDeleted` retracts on exit, because pids are reused and a
  denial that outlived its process would silently stop instrumenting the next
  owner. The key is the pid as the matcher receives it, the same number
  `PIDsFilter.ProcPIDs()` writes into the allow bitmap, so the two sides agree
  in every pid namespace mode. The map is reached by name
  through `EBPFEventContext.EBPFMaps` — the agent-wide store of
  OBI_PIN_INTERNAL maps that `ResolveMaps()` fills — which is one map object
  shared by every collection that includes pid.h, with a lifetime independent of
  any single ProcessTracer.

  Residual staleness, all of it fail-open, and none of it removable without
  matching executables inside BPF:
  - Discovery lag. The watcher polls every `discovery.poll_interval` (5s by
    default; its only BPF accelerator is a `sys_bind` kprobe that forces a port
    refetch) and holds back processes younger than `discovery.min_process_age`
    (5s), so a just-`exec`ed excluded process still passes on an ancestor's
    ticket until it is seen. Measured in the harness: 4.3s for a process that
    predates OBI, 10.1s for one started mid-run.
  - Pid reuse within one poll interval. If an excluded pid dies and the number
    is taken by another process before the next poll, the watcher reports
    neither the exit nor the creation and the denial stands for the new owner.
    That direction loses instrumentation rather than corrupting bytes, the
    reverse case (an allowed pid reused by an excluded process) is upstream's
    existing behaviour, and the retraction on any later match closes it as soon
    as the pipeline sees the pid again.
  - A process that exits between the poll and the publish has no
    `/proc/<pid>/ns/pid` left to read, so nothing is published — and it
    generates no more egress either.
  - A full `denied_pids` (3001 entries, one per excluded process) refuses new
    denials and logs a warning. It is a plain hash, not an LRU, so an existing
    denial can never quietly lapse.

  Kernel floor: the only thing new anywhere is one `bpf_map_lookup_elem` on a
  `BPF_MAP_TYPE_HASH`. The helper is in the unconditional part of
  `bpf_base_func_proto()` and the map type is as old as BPF maps, so every
  program type that already compiles `valid_pid` keeps loading; nothing here is
  younger than the 5.15 support floor. No new program, no new attachment, no new
  helper, and the per-program map count is unchanged in kind (one more shared
  map, far below MAX_USED_MAPS). The programs that consult `valid_pid` are
  generictracer's kprobes/uprobes and the CUDA probes; tpinjector consults the
  same map through its own admission check (015). The Go uprobes never call
  `valid_pid`: they are scoped by being attached per discovered executable.

  Verifier cost: see the table under the v0.15.2 rebase.

  `ebpf/tests/egress-integrity` grows a `deny-child` scenario, with a control on
  both sides. The instrumented harness spawns a *direct* child — no reparenting,
  unlike 012's bystander, so its parent is genuinely allowed — running a copy of
  the payload at `/tmp/deny-child`, which run-under-obi.sh excludes in the OBI
  config it composes. The child announces its pid and waits before opening any
  socket, because `valid_pid` is consulted at `connect()` time in
  `obi_kprobe_tcp_connect`: it is released only once its exclusion is visible in
  `denied_pids`, so the scenario waits on an observable rather than a sleep.
  Then its one HTTP/1.1 request must arrive byte-identical and without a
  Traceparent, its socket must be absent from `sock_dir` both at establishment
  and after that request, while the parent's identical request in the same
  scenario gets a Traceparent and the parent's socket is enrolled — and the
  parent must not itself be in `denied_pids`. run-under-obi.sh also starts an
  excluded process *before* OBI, which is the production shape of the bug and
  the only way to exercise the publisher's deferral, since the first discovery
  poll runs before any BPF collection exists; its exclusion must reach the map
  too. Against pristine+008..012 the scenario reports all four differences from
  one run: the child's socket enrolled in `sock_dir`, one Traceparent on its
  request, 61 bytes arriving as 131, and the socket still enrolled afterwards.
* 015-discovery-admission-for-go.patch
  Restore socket-level propagation for Go-specific tracing while retaining
  discovery exclusions. Adds injector-owned PID admission and connect tracking;
  see the correction above. Also fixes sorted-key cleanup in the Go HTTP/1 probes. The generic PID filter
  remains unchanged.
* 016-exclude-own-cgroup.patch
  Keep the instrumentation's own container out of the traces. OBI runs in a
  container next to the collector's probes: the cluster agent scraping Redis
  (`INFO`, `SLOWLOG`, `CONFIG`) and Memcached (`STATS`), the metric exporters,
  the Node inspector session OBI itself opens on port 9229. None of that is the
  application's traffic, yet it was reported twice over: as client spans of
  whichever probe matched `open_ports` discovery (`mysqld_exporter` listens, so
  it became a service), and as root server spans of every instrumented Redis,
  Memcached or Node process the probes talked to. Path-based
  `exclude_instrument` entries only ever addressed the first half, one binary
  at a time, and can do nothing about the second: the server is legitimately
  instrumented, and nothing in its span says who the client was.

  A new `discovery.exclude_own_cgroup` option (`OTEL_EBPF_EXCLUDE_OWN_CGROUP`,
  default on) resolves the cgroup v2 node OBI runs in, which is its container
  when it has one, and uses it on both sides:

  - Discovery excludes every process in that cgroup ahead of any criteria, and
    publishes the exclusion to `denied_pids` like any other, so neither the
    Go uprobes nor the kernel's parent fallback instrument them.
  - `obi_kprobe_tcp_connect` runs in the dialling task, so it can ask
    `bpf_get_current_cgroup_id()`; a connect from OBI's cgroup is recorded in
    a new `own_cgroup_conns` LRU and the kprobe returns before the pid filter.
    `obi_handle_buf_with_args`, which every protocol parser is reached
    through, drops any buffer on a recorded connection, so no request is ever
    started on it and nothing later can finish one. Both ends' `tcp_close`
    retract the entry.
  - The generic tracer's existing `iter/tcp` iterator, which already walks
    each discovered network namespace once for listening ports, also records
    the established sockets whose `sk_cgrp_data` names OBI's cgroup: the
    connections the cluster agent's pool already held when OBI loaded, which
    the connect kprobe never saw. An accepted socket inherits its listener's
    cgroup rather than its peer's, so sockets whose local port is one of the
    namespace's listening ports (visited earlier in the same walk) are left
    alone: a server inside OBI's container does not claim the application
    clients that talk to it. The tracer also runs the iterator in OBI's own
    network namespace at start, since discovery may select nothing there.

  The key is the sorted tuple with the server address blanked. Destination
  NAT on a published container port or a Kubernetes service IP rewrites that
  address between the client's connect and the server's accept, while the
  client's address and port and the server port survive, and the sort looks at
  ports only, so both ends spell the key the same way. What still defeats it
  fails open, i.e. the span is kept: a port-remapping NAT, source NAT, a
  userland proxy terminating the connection (Docker's `docker-proxy` serving
  a port published on 127.0.0.1), and a server on another host, whose kernel
  never saw the client. A collision with an unrelated connection needs the
  same client address and port towards the same server port on a different
  server at the same time; its cost is one connection's server spans until
  either end closes. The key carries no network namespace, so the same
  collision can also come from another container reusing the same loopback
  or private address and ephemeral port at the same moment.

  Resolving the cgroup is the subtle part. `/proc/self/cgroup` renders the
  path relative to the reader's cgroup namespace, and the collector-host
  container runs in a private one with the host's `/sys/fs/cgroup`
  bind-mounted, so it reads `0::/` for a cgroup two levels down the mount.
  `procs.OwnCgroup` therefore treats the path as a first guess and otherwise
  walks the hierarchy for the directory whose `cgroup.procs` lists its pid;
  the directory's inode is the id BPF compares against. Membership of other
  processes is a string comparison of their `0::` line against OBI's, read by
  the same reader, which is exact in both the private-namespace and the
  host-namespace case.

  The feature turns itself off, with an info log, wherever that cgroup would
  not be the container. The root of the hierarchy (inode 1) is shared by every
  process on a host without cgroup v2 containers. A hybrid host, which mounts
  the v1 controllers next to the unified hierarchy, is only trusted when
  OBI's v1 paths equal its unified path, which is what a systemd-driven
  runtime produces by creating its scope in every hierarchy. Docker's
  cgroupfs driver, its default on such hosts, populates only the v1
  controllers and leaves every container's processes in the unified cgroup
  inherited from the runtime's service, where "own cgroup" would mean every
  container on the host; and behind a private cgroup namespace on a hybrid
  host every path reads `/`, so nothing can be compared. Both stay off. A
  process that the criteria select but the cgroup excludes is reported once at
  info level, so an agent that shares its cgroup with the application it was
  meant to instrument does not go quiet without a word. The dynamic (API)
  selector does not apply the exclusion in userspace, while the BPF constant
  still does; a process in OBI's own cgroup selected that way is not a
  supported case.

  Kernel floor: `bpf_get_current_cgroup_id()` has been available to kprobes
  since 4.18 and has equalled the cgroup directory's inode since 5.5, well
  below the 5.15 support floor. The iterator reads `sock_cgroup_data.cgroup`
  behind `bpf_core_field_exists`, so a kernel whose `struct sock_cgroup_data`
  still packs that pointer into a word (before 5.15's explicit layout) loads
  and merely skips the backfill. The Go tracer's server spans are untouched
  by this patch: a Go server scraped by the collector still reports the
  scrape.

  The egress-integrity harness now starts OBI in a child cgroup of the
  container's root, as a runtime would, because everything in that container
  otherwise shares one cgroup and the payload would be excluded along with
  OBI. Its `own-cgroup` scenario runs the payload binary, which discovery
  matches, from that cgroup: it waits for its exclusion to reach
  `denied_pids`, sends one request to the instrumented payload, which must
  arrive byte-identical without a Traceparent, and run-under-obi.sh then
  requires OBI to have printed a server span for the control request the
  payload sends itself and none for the subject's. The iterator's half is
  covered by connections older than OBI: before OBI starts, the runner
  launches the payload as a parent whose children connect to it from OBI's
  cgroup and from the root cgroup, and a third child listens from OBI's
  cgroup with the parent connected to it. Once the payload proper is done
  each connection carries one request, and OBI must have printed a server
  span for the root child's, none for the one from its cgroup, and a client
  span for the parent's request to the listener in its cgroup.
* 017-mongo-partial-capture.patch
  Name MongoDB spans from what the capture actually holds. The generic TCP
  tracer hands the userspace parser the first `k_tcp_max_len` (256) bytes of
  a request and `k_tcp_res_len` (128) of its reply unless `buffer_sizes.tcp`
  raises them, and the OP_MSG parser used `bson.Unmarshal`, which refuses a
  document whose declared length exceeds the bytes it is given, and failed a
  message outright when a kind-1 document sequence ran past the capture. A
  cut request body therefore became a span named `*` with no collection, a
  cut reply body (`errMongoNoResponseBody`) dropped the span altogether, and
  an insert whose documents travel in a kind-1 section (pymongo, Java, C#)
  was lost whenever they did not fit. Which of these a driver hits depends on
  how it reads and writes: pymongo reads the 16-byte reply header first,
  which the parser already treats as "reply seen, assume success", so its
  finds were named; the Node driver reads the whole reply at once, so every
  find whose reply held more than 128 bytes vanished, and a find request long
  enough (a regex filter plus session and read-preference fields) came out as
  `*`.

  The patch adds `bsonPrefix`, a walk over a BSON document prefix that keeps
  every complete top-level element, descends into embedded documents and
  arrays the same way, and reports that it ran out of bytes. It replaces the
  empty document for cut and otherwise unreadable bodies. The command name and
  collection are the first element of a request, so they are almost always
  present; `$db` near the end is kept when it is. A kind-1 section the
  capture cuts ends the sections instead of failing the message; the body
  before it is all the span needs. A reply cut before its `ok` field, which
  is last, is treated as a success unless an `errmsg` is visible, like the
  header-only path; one cut after `ok: 0` is a failure that says its message
  was not captured; a complete reply without `ok` is still rejected, as is a
  reply whose first section is not a body. `getMore` takes its collection
  from the `collection` field, a database-level `{aggregate: 1}` has no
  collection and, with upstream's naming, is named after the command with the
  database appended (`aggregate shop`, like `listCollections shop`), and
  pymongo's lowercase `ismaster` is a heartbeat like `isMaster`. Numeric `ok`
  fields of any width are accepted. The walk bounds nesting at 32 levels and
  never splits a character when capping the text.

  Spans also gain `db.query.text`: the command's shape with every value
  replaced by `?`, the collection a collection command names kept (the first
  value of any other command, a user name for `createUser` say, is not),
  session and routing fields (`lsid`, `$clusterTime`, `$db`,
  `$readPreference`, transaction and API fields) left out, arrays shown by
  their first element, capped at 2048 bytes and ending in `…` when the
  capture cut the command. Field names are kept as SQL identifiers are, which
  includes names an application derives from data. The traces exporter emits
  it for MongoDB spans when `db.query.text` is selected, as it already does
  for SQL. A cut-short command still yields its full shape up to the cut.

  Server-side MongoDB spans (the `mongod` process reporting requests) remain
  unsupported, as before. `buffer_sizes.tcp` in the runtime configuration
  still decides how much of a command the text can show; 256 bytes cover a
  typical find or insert's shape but not a long aggregation pipeline. The
  unit tests use messages captured from the mongodb npm 6.12 and pymongo 4.15
  drivers, cut at the capture sizes, and a fuzz target covers the walk.
* 018-mongo-request-ids.patch
  Accept MongoDB request ids from the whole int32 range. The OP_MSG header
  check rejected any message whose `requestID` or `responseTo` was negative,
  as if the wire protocol promised them positive; it only promises an int32.
  pymongo draws its ids at random from that range, so half of its requests
  failed the check and lost their span, replies included, whatever the
  command. The other drivers count their ids up from a small number, so
  this only ever affected pymongo; what they share with it is 017's cut
  document sequence, which is where pymongo, the Java, C#, Ruby and PHP
  drivers carry an insert's documents, and that is why inserts from all of
  them were mostly missing while Node's, with documents in the body, were
  not. The pairing of a reply with its request already keys on the full
  int32, so nothing else changes; the fuzz invariant that encoded the old
  rule is updated, and a test uses a pymongo find captured with a negative
  id.
* 019-postgres-statements-without-queries.patch
  Trace the Postgres statement that matters when a write carries one that
  does not. `handlePostgres` names a span from the first statement a write
  executes: a `Q` simple query, or the prepared statement an `E` executes
  through the portal its `B` bound. The SQL it remembers from a `P` comes
  from `detectSQL`, which only recognises SELECT, INSERT, UPDATE, DELETE,
  ALTER, CREATE and DROP; BEGIN, COMMIT, SET, DEALLOCATE and the like leave
  an empty statement, and executing one ended in `errFallback`, whose
  generic naming (`postgresPreparedStatements`) reported a `PREPARED
  STATEMENT <names>` span with no SQL and swallowed the rest of the write.

  Two drivers hit this constantly. pgjdbc turns every statement into a named
  server-side prepared statement after five runs, BEGIN included, and
  pipelines BEGIN with the first statement of a transaction into one send
  (`B(S_2) E B(S_3) E S`): the first Execute was BEGIN, so the write became
  `PREPARED STATEMENT .S_2` and the `SELECT ... FOR UPDATE` behind it was
  never traced, the shape of the report where the hottest statements had no
  spans while rare ones did. pdo_pgsql under Laravel prepares `set names`
  first on every connection, always as `pdo_stmt_00000001`, so every request
  carried one `PREPARED STATEMENT .pdo_stmt_00000001` span with empty text.

  The handler now recognises control statements by their leading keyword
  (BEGIN, START, COMMIT, END, ROLLBACK, ABORT, SAVEPOINT, RELEASE, SET,
  RESET, DEALLOCATE, DISCARD), keeping the Parse text of a statement the
  detector found no query in so an Execute can tell BEGIN from a CALL. An
  executed control statement, prepared or simple, is skipped and the scan
  goes on to the next statement in the same write, so the pipelined query
  is the span; a write that executes only control statements is no span,
  `errIgnore` rather than the fallback, unless the reply is an error: a
  failed COMMIT is the only place a serialization failure or a deferred
  constraint shows up, so that one is a span named after the statement with
  the error attached. Everything else the detector does not know (CALL,
  TRUNCATE, LOCK, `EXECUTE <name>`) still goes to the generic naming, which
  at least reports that it ran, and a cut Parse with no query in what was
  captured is no span rather than a nameless one. A statement the tracer
  never saw prepared is still ignored, as before. The generic naming also
  now reads a Bind message in wire order, portal then statement, so when it
  does run it prints `S_1` rather than `.S_1`; an existing test table had
  encoded the swap.

  Verified on the box with pgjdbc 42.7.4 and PHP 8.3 pdo_pgsql against
  Postgres 17; the unit tests build the pipelined and the PDO writes from
  the captured message shapes.
* 020-client-spans-own-path.patch
  Name HTTP client spans from the request's own path. OBI harvests a
  process's routes from its source (Django and Flask url patterns, Express
  routers, Rails routes, Spring and JAX-RS annotations) and uses them to name
  the spans of the requests the process *serves*, which is mostly what they
  describe; both route providers apply the same harvested matcher to the
  process's *outgoing* calls too, as a last resort before the unmatched-route
  policy, which is right for the few that do describe outgoing calls (a
  Spring Feign client's annotated interface). A Django project routinely ends
  its urlpatterns with a catch-all `path("<path:url>", ...)`, which the
  matcher honours as a whole-path wildcard, so every call a Django service
  made to another service was named `GET /<path:url>` or `POST /<path:url>`
  whatever it fetched, while the same calls from Node or Ruby were named
  `POST /reserve` and `GET /stock/*`. A harvested route without a single
  literal segment (`/<path:url>`, a bare `/{slug}`, `/*`), or with a
  catch-all segment anywhere (`/api/<path:rest>`, a gateway that forwards
  what it receives), now names incoming requests only; a client span that
  matches one falls through to the unmatched-route policy like everyone
  else's, which clusters it heuristically by default, while a Feign-style
  `/users/{id}` still names the call it describes. The rule applies to route
  tables harvested whole (Django's urlpatterns) and to the fragments most
  other frameworks' routes are harvested as alike; a template the partial
  matcher composes from fragments keeps naming a call when a literal fragment
  is part of it, as before.

  `url.full` on client spans also keeps the port the request's Host header
  named: `http://inventory:4000/reserve` rather than
  `http://inventory/reserve`, with `server.port` saying 4000 next to it. The
  header parser splits the header into host and port and used to drop the
  port; the span now carries it apart from the host (`HostHeaderPort`), so
  `server.address` and the name resolver keep seeing the bare host while
  `url.full` gets the authority the client wrote. The connection's port is
  never used for this: through a forward proxy or a socket-level load
  balancer it is not the URL's port.
  Upstream v0.15.2 also reports `server.address` without the Host header's
  port on the path where its own parser keeps the port; `url.full` keeps it
  there too.

  Not changed: a SQL span without a table is still named `{operation}
  {db.namespace}` (`SELECT bookstore` for `SELECT 1`), which is what the
  OpenTelemetry database semantic conventions prescribe when there is no
  collection to name; the same query shows up as plain `SELECT` only on
  connections whose startup message the tracer never saw, so the namespace
  is unknown.
* 021-python-threadpool-context.patch
  Let a Python request's trace follow its context into a worker thread. OBI
  ties a Python asyncio task to the server request it handles and carries
  the trace to other threads through `contextvars`: `PyContext_CopyCurrent`
  binds the copied context to the task that copied it, and `context_run` on
  any thread resolves the context back to that task, so a client span made
  on a worker thread gets the request's server span as parent. The binding
  also records the context's `ctx_vars` pointer as of the copy, and a
  context whose `ctx_vars` differ at `context_run` is treated as a recycled
  address and ignored; that guard matters on builds where the
  `context_tp_dealloc` hook could not be attached.

  anyio defeats the guard. Starlette's `run_in_threadpool`, which FastAPI
  uses for every plain `def` endpoint, is `anyio.to_thread.run_sync`, and
  that copies the context and then sets a ContextVar in it
  (`context.run(set_current_async_library, None)`, for sniffio) before
  handing it to a worker thread. Setting a variable replaces `ctx_vars`, so
  the worker's `context_run` saw a changed pointer, resolved nothing, and
  every database and Redis call of a sync endpoint became a root span in a
  trace of its own, while an `async def` endpoint, which never leaves the
  task, was fine. `asyncio.to_thread` does not touch the copied context,
  which is why it already worked.

  The fix is small: when `context_run` returns inside the task the context
  is bound to (the event-loop thread running that task, or the task's own
  eager first step), the binding takes the context's current `ctx_vars`. A
  variable set by the owner is a legitimate change. Nothing else moves the
  binding: a run of the context by any other task, which is either a
  context kept across requests or a recycled address on a build without the
  dealloc hook, still fails the guard, and runs on worker threads never
  refresh it. The uretprobe keeps everything else it did.

  Verified with FastAPI 0.118 under uvicorn 0.37 (anyio 4.15 with sniffio
  installed, CPython 3.13 from the `python:3.13` image) against MySQL and
  Redis: `def` endpoints' `SELECT`, `UPDATE`, `SET` and `DEL` spans go from
  all root to all parented, `async def` endpoints are unchanged. Without
  sniffio, anyio 4.15 sets no variable in the copied context and the stock
  build was already fine; older anyio releases depended on sniffio outright,
  and httpx still does, so most FastAPI services have it.

  This only helps where OBI's Python probes attach at all. The official
  `python:3.x-slim` images strip `libpython` and `_asyncio` of their symbol
  tables, so `context_run`, `task_step` and the other static functions OBI
  hooks are not there to hook, and a service on such an image gets no task
  tracking whatever; that is a separate problem.
* 022-java-thread-chain.patch
  Keep a Java request's trace through actor-style thread hand-offs. OBI
  learns how a JVM moves work between threads from its Java agent, which
  reports every executor, fork-join and `Runnable` hand-off as "a task
  submitted by thread P now runs on thread C" over an ioctl channel; the BPF
  side keeps one parent per thread (`java_tasks[C] = P`) and, when C makes a
  client request, walks that chain a few levels looking for a thread that
  holds a server span. Pekko's and Akka's dispatcher threads hand work back
  and forth: thread 103 reads the request, then 103→104, 104→103, 104→129,
  and 129→104 overwrites 104's link to 103, so the walk from 129 cycles
  between 104 and 129 and gives up, and the database call starts a trace of
  its own. A Play service behind a keep-alive connection lost 80% of its
  client spans this way even with the agent on.

  The hand-off handler now records the submitter as before, then resolves
  its chain, and when that reaches the thread holding the server span it
  re-links the worker straight to that thread (the map's own comment always
  called its value "the server thread"). While the request is in flight, a
  link to its thread survives any later hand-off and cannot be walked into a
  cycle. When the chain does not resolve, the submitter stays recorded, and
  the fallback walk may go five levels deep instead of three.

  Verified on the box with two Play 3.0.5 services (Pekko HTTP, HikariCP +
  pgjdbc, Connector/J, Jedis, spymemcached, Mongo, Play WS) with the Java
  agent enabled, 246 requests: the downstream service's `SET`, `DEL`, `SELECT
  stock` and `UPDATE stock` spans went from about 51 of 255 parented to 246
  of 246; the upstream service stayed at 241 of 246 (the first requests
  before the agent attached), its spymemcached calls at 0 as expected.

  Not changed here: without the Java agent OBI cannot stitch Java traces at
  all, and spymemcached, which runs its I/O on a thread of its own without
  an executor, still has no hand-off to report; both are documented on the
  ticket.
* 023-fastcgi-request-path.patch
  Name PHP-FPM's server spans from the request. Behind nginx, every PHP
  request has three spans: nginx's server span, nginx's FastCGI client span
  and PHP-FPM's server span, and the last one was named `GET /*`, `GET /` or
  just `POST` while nginx's carried the path. The FastCGI params are
  captured from the kernel like any generic TCP request, 256 bytes at most.
  nginx sends them in one write, so its client span sees `REQUEST_URI`;
  PHP-FPM reads the same stream in pieces, three 8-byte headers and then the
  params, and the kernel probe's "append one more packet" step copied a
  fixed 128 bytes per append, so the server-side capture ended at byte 152,
  inside `SCRIPT_NAME`, before `REQUEST_URI`. The params parser then took
  the zero padding behind the cut as the rest of the value (`/inde` followed
  by NULs, which the route heuristic turned into `/*`) or found no path at
  all.

  Two changes. The append now fills as much of the capture buffer as the
  verifier lets it prove, in three tiers of constant bounds (224, 192 or 128
  bytes, by how much was captured first), so PHP-FPM's capture reaches 248
  bytes: with nginx's stock parameter order and a front controller under
  `/var/www/html/public`, `REQUEST_URI` is there whenever path plus query
  string stay under about 78 bytes, and a longer one falls back to
  `DOCUMENT_URI` (`/index.php`) rather than to garbage. The params parser
  decodes FastCGI's four-byte lengths (a cookie or user agent of 128 bytes
  or more used to derail every pair after it) and stops at a value that
  runs into the zero padding, so a cut value is never a path. Tests cover
  both.

  Verified on the box with nginx + PHP-FPM 8.3 and a Laravel-style front
  controller: PHP-FPM's server spans went from `GET /*` (`url.path`
  `/inde` + NULs) and `POST` to `GET /books`, `GET /books/*` and `POST
  /orders`, 140 of 140 each over five minutes, the same names as nginx's.

  Not changed: the request still appears as three spans, two of them server
  spans, which is how nginx and PHP-FPM really talk; naming them
  consistently is what the ticket asked for.
* 024-memcached-binary-protocol.patch
  Tell memcached from Couchbase on the binary protocol they share. OBI's
  Couchbase parser recognises memcached's binary protocol, which Couchbase
  inherited, and labelled every such connection `db.system.name: couchbase`
  with `kind: client` on both ends, and every non-success status an error.
  Ruby's dalli 3 (Rails' `:mem_cache_store`; dalli 4 moved to the meta text
  protocol), Python's pylibmc and Java's spymemcached all use that protocol,
  so a Rails app showed a "Couchbase"
  database it does not have, its memcached server's spans were clients too,
  and every cache miss (`KeyNotFound`, status 1) was a red error although
  the request succeeded. Node's `memcached` package uses the text protocol
  and was fine.

  A Couchbase client negotiates before its first KV operation (HELLO,
  SELECT_BUCKET, GET_CLUSTER_CONFIG, GET_ERROR_MAP, collections) and the KV
  service listens on 11210, 11207 or 11209; memcached clients send plain
  GET/SET from the first byte. The parser now marks a connection as
  Couchbase when it sees any Couchbase-only operation (those above plus
  replica reads, observe, locks, *_WITH_META, sub-document and DCP
  commands) or a selected bucket, or when either port is a Couchbase KV
  port; anything else on the binary protocol is memcached and produces the
  same span the text protocol does: a memcached client or server span by
  direction, the key as the path, no namespace, and `KeyNotFound`,
  `KeyExists` and `ItemNotStored` as normal results (the text parser lets
  NOT_FOUND, EXISTS and NOT_STORED through the same way). SASL is not a
  Couchbase signal: memcached speaks it too (`memcached -S`), and a
  Couchbase SDK says HELLO first anyway. Couchbase spans and their error
  semantics are unchanged; a Couchbase client on a non-standard port whose
  negotiation happened before OBI watched the connection is the one case
  that is now labelled memcached. Tests cover the default, the negotiation,
  SASL, the ports, SELECT_BUCKET, the conditional outcomes and a key with
  raw bytes.

  Verified on the box with dalli 3.2.8 against memcached 1.6 (a miss, a set,
  a hit and a delete every two seconds): every span `memcached`, the client's
  as `client` and the memcached process's as `server`, 294 `GET`s and not one
  error, where the stock build had 36 of 86 `GET`s red and both sides as
  Couchbase clients.
* 025-dns-search-list-probes.patch
  Stop marking a resolver's search-list walk as errors. A resolver with a
  search list asks for several candidates of one name: in Kubernetes
  `inventory` becomes `inventory.<ns>.svc.cluster.local.`,
  `inventory.svc.cluster.local.`, `inventory.cluster.local.` and
  `inventory.`, and every candidate but one answers NXDOMAIN although the
  lookup succeeds. glibc walks the whole list for an address family that has
  no record, so a client resolving IPv6 and IPv4 separately (Ruby 3.4's
  Net::HTTP, among others) sends the AAAA walk through all candidates while
  the A of the right one succeeds at once: three red `AAAA inventory...`
  spans before every healthy call, 900 of them per five minutes in the
  ticket's service, while Python and Node, which resolve both families per
  candidate and stop at the first, showed none. OBI set the span status from
  the DNS rcode, so NXDOMAIN was always an error.

  An NXDOMAIN answer is now parked, per process and first label of the
  question (the name the program asked for, which every candidate starts
  with), for a window of two seconds: a resolver's walk takes milliseconds,
  and the window only has to cover a slow nameserver. When an answer with
  addresses arrives for the same process and label, the parked spans are
  emitted as probes: status unset, the rcode kept in `Status` and in a new
  `dns.response.rcode` attribute (`NXDomain`); later NXDOMAINs for that
  label inside the window go out as probes at once. When nothing resolves
  before the window closes, the parked spans are emitted exactly as before,
  as errors, and an entry the cache has not swept yet is flushed rather than
  overwritten, so no error is ever lost. A group holds at most 64 parked
  answers; a process retrying a failing name in a loop gets its errors at
  once past that. A/AAAA are correlated together, a NODATA answer (NOERROR
  without addresses, what a service without IPv6 returns for AAAA) resolves
  nothing, and other rcodes (SERVFAIL, REFUSED, timeouts) are untouched. The
  one cost is that a genuine NXDOMAIN error is reported up to two seconds
  late; the one imprecision is two unrelated lookups sharing a first label
  in one process within two seconds, where a real failure would be shown as
  a probe (it still carries the rcode, and the application's own failure to
  reach the name is still visible).

  Verified on the box with Ruby 3.4 Net::HTTP behind a Kubernetes-style
  search list and a CoreDNS that answers only the right candidate: over 180
  calls, the two NXDOMAIN candidates per call went from error spans to
  status-unset spans carrying `dns.response.rcode: NXDomain`, with every
  other span, and the count of each, unchanged.
* 026-python-stripped-symbols.patch
  Make the Python probes attach on stripped CPython builds. The official
  `python:3.x-slim` images remove `.symtab` from `libpython3.x.so` and from the
  `_asyncio` extension, and every function the Python tracer hooks apart from
  `PyContext_CopyCurrent` is a static one (`context_run`, `context_tp_dealloc`,
  `context_new_empty`, `context_new_from_vars`, `_asyncio_Task___init__`,
  `task_step`), so on those images not one Python uprobe attached and asyncio
  task and context tracking was silently off. The new `pkg/internal/pyelf`
  package derives the addresses from data stripping cannot remove: the
  `PyContext_Type` object (exported) points at `context_tp_dealloc` and at the
  method table holding `run`; the exported `PyContext_New` and
  `PyContext_CopyCurrent` tail-jump into `context_new_empty` and
  `context_new_from_vars` (cross-checked against `PyContext_Copy`); the
  `_asyncio.Task` type (static `PyTypeObject` before 3.12, `PyType_Spec` since)
  gives `_asyncio_Task___init__`; and `task_step` is the one hidden function
  that both the step wrapper's call slot and the `task_wakeup` callback transfer
  control to. Pointers are taken only from RELATIVE relocations (RELA and RELR),
  and an address is accepted only when it lies in `.text`, starts a function
  according to `.eh_frame` (which also supplies the length the return probes
  need) with a plausible length, is not an exported function under another
  name, agrees with `.symtab` when the file still has one and, for slot-stored
  functions, carries the same `endbr64`/`bti` landing pad as the exported
  reference function. Anything else leaves the symbol unresolved, exactly as
  before, with a warning once per library. Free-threaded builds (recognised by
  the symbols only they define or import) and executables with libpython
  linked in are skipped.
  `gatherOffsetsImpl` merges the derived symbols after the symbol-table lookup
  and drops one whose address a resolved symbol already owns (the LTO builds'
  `context_run.lto_priv.0`), so no program attaches twice. Verified against the
  `.symtab` of the full `python:3.9` to `3.14` images on amd64 and arm64, on
  copies of those stripped with binutils, and on the slim images themselves;
  the oracle test runs when `OBI_PYELF_FIXTURES` points at such a tree. No BPF
  change. Upstream candidate.
* 027-mysql-adopt-late-classification.patch
  Link MySQL server spans when the client reaches the server through a DNAT'd
  address, such as a Kubernetes ClusterIP Service. MySQL 8.4 reads the 4-byte
  packet header before the command, and the header alone cannot be classified,
  so the server's request opened as protocol unknown. The next read classified
  the connection as MySQL, but the open request kept the unknown protocol, and
  userspace made a generic server span from the `COM_STMT_PREPARE`. Its parent,
  the client's PREPARE, is never exported (OBI only caches a PREPARE's
  statement), so the server span pointed at a missing parent. Without NAT the
  request opens as MySQL and everything links.

  The new `tcp_req_adopt_protocol()` (in `tcp_req_protocol.h`) moves an unknown
  request to MySQL when a later read in the same direction classifies it as
  MySQL. The server's PREPARE is then cached like the client's, and its EXECUTE
  becomes a MySQL server span with the statement text, under the client's
  EXECUTE. Only MySQL is adopted: the protocol type also picks which large
  buffer kind userspace looks up, so adopting other late-classified protocols
  (Kafka, or HTTP from `already_tracked_http`) would change where userspace
  finds the request's bytes. The same unknown open happens without NAT when
  the client runs on another node, since `protocol_cache` is per node; the
  adoption covers that too.

  A BPF host test (`test_tcp_req_protocol`) covers the adoption rule and checks
  no other byte of the request changes. A Go test replays a prepared statement
  with the client on a Service address and the server on the pod address, but
  it builds already-adopted events, so it checks only the userspace side. No
  host test covers the call in `handle_unknown_tcp_connection`; when
  restacking, check it is still the last statement of the same-direction
  append branch. The regression guard is end to end: a Laravel (PDO, MySQL
  8.4) app reaching MySQL through a ClusterIP Service, where loose `SELECT`
  server spans for the first statement of each connection should stay at 0.
* 028-close-with-released-port.patch
  Remove a connection's request state when the server closes a socket the
  kernel has already moved to `TCP_CLOSE`. Behind nginx, PHP-FPM request spans
  came out minutes long, as roots of a trace of their own, and the request
  that should have had the span had none.

  The `tcp_close` probe builds the connection key from `skc_num`. The kernel
  sets `skc_num` to 0 when a socket enters `TCP_CLOSE` (`__inet_put_port`),
  which happens before `close()` whenever both sides have sent their FIN.
  PHP-FPM closes every request that way: it writes the response, calls
  `shutdown(SHUT_WR)`, reads until nginx closes, then calls `close()`
  (`fcgi_close` in PHP's `main/fastcgi.c`). The key with port 0 matched nothing
  the send and receive probes had stored under the bound port, so nothing was
  removed. One of the reads after the response returns the empty `FCGI_STDIN`
  record nginx sent with the request (8 bytes, `01 05 00 01 00 00 00 00`), and
  a read after a finished request opens a new request. That request stayed in
  `ongoing_tcp_req` with no end, one per PHP-FPM request, until the LRU evicted
  it. When nginx's source port came round again to the same worker, the new
  request's bytes were appended to the old entry and its response ended it: one
  span with the old start time and the old trace, and none for the new request.

  The probe now reads the bound port from `inet_sport`, which the kernel keeps,
  when `skc_num` is 0, and uses that key for the request cleanup
  (`force_sent_event`, `terminate_http_request_if_needed`,
  `finish_ongoing_tcp_req`, `connection_tracker`). The failed-connect check
  before it keeps the key with port 0: a refused connect also reaches
  `tcp_close` in `TCP_CLOSE`, and with the bound port that check would find the
  connect record and report the failure a second time. mysqld calls
  `shutdown()` before `close()` too and left an entry per connection the same
  way; those are removed now as well.

  The leftover 8-byte request is now sent to userspace on close, as any request
  without a response is, and dropped there: `maybeFastCGI` needs more than a
  header.

  The host test (`test_resolve_local_port`) covers only the port helper.
  Nothing covers the call in the `tcp_close` probe; when restacking, check the
  port is resolved after the failed-connect block and before
  `force_sent_event`. The regression guard is end to end: nginx and PHP-FPM
  with `fastcgi_pass` and no `fastcgi_keep_conn`, steady traffic for 15
  minutes, then count the entries of `ongoing_tcp_req` with port 9000 and
  `end_monotime_ns` 0 (`bpftool map dump name ongoing_tcp_req`). It should stay
  near 0; without the patch it grows by one per request.
* 029-memcached-pipelined-commands.patch
  Make a span for every memcached command when a client writes several
  commands before it reads a reply. spymemcached does that when two threads
  call it at the same moment: both `get` commands leave in one TCP segment.
  OBI made no span for any command of such an event. With 8 parallel
  requests, 300 calls gave about 150 client spans, and a plain socket that
  wrote `get a\r\nget b\r\n` 100 times gave none.

  `memcachedReplyBackedOps` accepted several commands in one event only when
  every command but the last had `noreply`, and `ProcessPossibleMemcachedEvent`
  ignored the event otherwise. It now accepts them. `memcachedEventSpans`
  reads one reply for each command from the response, in order, so each span
  has its own status. `memcachedNextReplyStatus` skips a `VALUE` block by its
  length, so data that looks like a reply keyword is not read as one, and
  skips `STAT` lines. A reply that is not in the buffer counts as no error.

  A TCP event has one trace context, taken when its first bytes are sent. It
  stays with the first command that has a reply, which keeps the span ID and
  the parent of the event, and with the `noreply` commands before it. Every
  later command gets a span with no parent, in a trace of its own. The later
  commands can come from other threads, for other requests, and a span in the
  trace of another request is worse than a span with no parent. An earlier
  version gave every command the parent of the event: with 8 parallel requests
  up to 12% of the memcached spans were then in another request's trace.

  A multi-key `get a b` is one command. It stays one span that shows the first
  key, as before.
* 030-spymemcached-io-thread.patch
  Give spymemcached client spans their parent. spymemcached does all socket
  I/O on one thread for each connection. A caller only puts an operation in a
  queue and wakes the selector. No `Executor` or `Runnable` carries the work,
  so the agent's thread-pool advices report no hand-off, the I/O thread has no
  entry in `java_tasks`, and every memcached client span was the root of a
  trace of its own, with the Java agent on or off. The AWS ElastiCache cluster
  client is a fork with the same class names (`net.spy.memcached`), not tested
  here.

  The agent gets `SpyMemcachedInst`. `TCPMemcachedNodeImpl.addOp` and
  `insertOp` run on the caller's thread, and the advice records that thread
  for the operation. The I/O thread copies operations into its write buffer in
  `fillWriteBuffer` (`BaseOperationImpl.writing` and `writeComplete` mark each
  one) and writes the buffer in `writeSome`. Before each write the agent sends
  the thread that owns every operation in the buffer as the parent thread, in
  the THREAD packet the thread-pool advices use. When the buffer holds
  operations of more than one thread, or of a thread it does not know, the
  agent sends thread ID 0, and the eBPF side (`java_tls.c`) now deletes the
  link of the I/O thread for that ID. Without the delete, the link of the
  last write would parent bytes that belong to another request.
  `SpyMemcachedWriteState` keeps the owner of an operation that is larger than
  one buffer for the next buffer.

  The parent is the request the caller's thread serves when the bytes are
  written. This is correct on a server that keeps one thread for one request,
  such as Tomcat. On a server where a few threads read every connection, such
  as Play on Pekko, the thread links themselves select a wrong request under
  parallel load, with or without this patch.

  Measured on Spring MVC with Tomcat, with the request ID in the memcached
  key: one request at a time, every `get`, `asyncGet`, `getBulk` and `set`
  span has the correct parent (0 of 300 before). With 4 to 16 parallel
  workers that do not send in step, 96 to 98% have it. The rest are roots:
  their operation shared a buffer with another caller's, or was a later
  command of a TCP event (see 029). No span was in another request's trace.
  A read from a timer thread after its request ended stays a root.

  `SpyMemcachedWriteStateTest` covers the owner rules and runs in the image
  build. Nothing in CI covers the advices on spymemcached's classes; when
  restacking or after a spymemcached-related change, run a Tomcat service
  that calls spymemcached with the request ID in the key, at 1 and at 8
  parallel requests, and check that each memcached span is in the trace of
  the request with the same ID or has no parent.

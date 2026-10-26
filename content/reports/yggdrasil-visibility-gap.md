+++
title = "Following Yggdrasil Through Windows Telemetry"
date = "2026-10-26"
draft = false
summary = "Testing how Yggdrasil and yggstack behave on Windows reveals a clear telemetry divide: outer peer connections generate standard Sysmon socket events, while embedded userspace overlay sessions generate no operating system socket events."
dek = "A Windows lab investigation tracing Yggdrasil connections through Sysmon, network captures, and application logs to examine how TUN and userspace networking affect endpoint visibility."
tags = ["yggdrasil", "overlay-networks", "detection", "network-defense", "traffic-analysis"]
+++

When ESET published its October 2026 report on MythicRatatoskr, the investigation uncovered a backdoor tied to UAC-0099 and Sandworm that used the Yggdrasil overlay network for command and control ([ESET's investigation](https://www.welivesecurity.com/en/eset-research/mythicratatoskr-yggdrasil-enabled-backdoor-deployed-uac0099-sandworm-collaboration/)). Rather than installing the standard Yggdrasil virtual network adapter on victim endpoints, the developers built their tooling around `yggstack`. This library embeds a userspace network stack directly into the application process and can forward traffic from the encrypted overlay into local TCP ports.

I wanted to determine whether moving the overlay into userspace also removed its connections from Sysmon. Using `yggdrasil-go` (v0.5.14) and `yggstack` in an isolated two-node Windows 10 lab, I evaluated how each mode appears in Sysmon Event 1 (Process Creation), Sysmon Event 3 (Network Connection), Windows Filtering Platform (WFP Event 5156) logs, and hypervisor packet captures. No malware samples, public peers, or external infrastructure were contacted.

## Threat context and Yggdrasil architecture

Two details in ESET's report shaped these tests. First, the backdoor used `yggstack`'s `expose` command to bridge overlay connections into local TCP ports on the victim system. ESET also observed a separate SOCKS utility listening locally on `127.0.0.1:33690`, identifying local port exposure via the backdoor as a suspected ingress route. Second, ESET noted that certain backdoor samples incorporated a ten-minute execution delay prior to establishing peer connections. In an investigation, scoping network telemetry searches strictly to the seconds immediately following process creation can easily overlook this activity.

The threat actors' deployment choices also underscore why filename-based hunting falls short. In ESET's investigation, the threat actors reused identical executable names across both a backdoor payload and a standalone SOCKS utility. Because threat actors frequently reuse or masquerade executable names, pivoting on process hashes and parent-child lineage in Sysmon Event 1 is far more dependable than hunting by filename.

ESET also published 32 defanged peer URIs observed in the campaign. Cross-referencing these addresses against an October 23, 2026 snapshot of [`yggdrasil-network/public-peers`](https://github.com/yggdrasil-network/public-peers) (commit `51c81be`) shows that 24 corresponded to listed community nodes, while 8 pointed to unlisted IP addresses. In Yggdrasil, public peers act as shared transit nodes across the mesh. Observing outbound traffic to a known public peer address provides an investigative lead consistent with Yggdrasil connectivity, but an IP match alone is not protocol proof and does not constitute an attribution verdict. Because public peers relay traffic for any mesh participant, confirming adversary activity requires corroborating host process artifacts, configuration files, or wire-level protocol characteristics.

At the protocol level, Yggdrasil generates an Ed25519 keypair for each node and deterministically derives an IPv6 address in `0200::/7` (and a `/64` subnet in `0300::/7`) from the public key ([Project FAQ](https://yggdrasil-network.github.io/faq.html)). Nodes link over standard IPv4 or IPv6 underlay transports (`tcp://`, `tls://`, `quic://`, `ws://`, `wss://`, `socks://`, or `sockstls://`), while end-to-end encryption of inner traffic occurs at the `ironwood` session layer.

How much of this activity Windows can see depends on how Yggdrasil is deployed:

1. Standard TUN daemon (`yggdrasil.exe`): Uses Wintun to create a virtual network adapter (`ygtun`). It binds an administrative socket on `tcp://localhost:9001` (`AdminListen`) and injects `200::/7` into the Windows routing table. Applications open standard Windows sockets on `0200::/7`.
2. Userspace forwarder (`yggstack.exe`): Disables the adapter and administrative socket (`IfName: "none"` and `AdminListen: "none"`). Overlay packets route directly into gVisor's userspace stack (`CreateYggdrasilNetstack`, commit `968e93457fe6`). Windows sees no virtual adapter and no `0200::/7` sockets. When relaying traffic to internal ports (`-remote-tcp`, `-local-tcp`, or `-socks`), `yggstack` opens an ordinary TCP socket to `127.0.0.1`.
3. Fully embedded client or server: Custom software that calls `s.DialContext` or `s.ListenTCP` directly on the in-process gVisor stack without opening a loopback socket to `127.0.0.1`. The only socket registered in the Windows kernel is the outer peer transport.

The architectural differences between these three modes dictate where network telemetry is generated:

<figure class="breakout">
  <img src="/images/yggdrasil-windows-telemetry-architecture.svg" alt="Yggdrasil Windows telemetry architecture comparing TUN, yggstack forwarding, and embedded userspace socket visibility" loading="lazy">
  <figcaption>Figure 1: Windows socket visibility across standard TUN, local port forwarding, and embedded userspace network stack architectures in Sysmon Event 3.</figcaption>
</figure>

## Baseline telemetry: TUN adapter vs. userspace forwarding

All tests ran between two isolated Windows 10 VMs (build `19045.3803`, VirtualBox `7.1.8`) connected across an isolated internal virtual network with no external internet access: Node A (`192.0.2.10`, client/dialer) and Node B (`192.0.2.11`, peer listener and service host). Both virtual machines ran Sysmon v15.22 with `ProcessCreate` (Event 1) and `NetworkConnect` (Event 3) enabled, loopback capture turned on, and zero Sysmon filtering exclusions.

I tested three configurations targeting a web service listening on port 8080: a direct local network baseline, a standard TUN-to-TUN overlay connection, and a `yggstack` forwarder relaying overlay traffic to `127.0.0.1:8080`. In each overlay test, Node B used the same cryptographic key (`201:25f3:4142:2996:6604:a4bc:7a5f:1047`), and Node A issued three HTTP GET requests over the established link.

The table below contrasts the telemetry captured during the initial TUN and forwarder runs, alongside results from subsequent follow-up experiments testing a fully embedded in-process stack:

| Telemetry Source / Artifact | Standard TUN Daemon | Userspace Forwarder (`yggstack`) | Fully Embedded Stack (Follow-up) |
|---|---|---|---|
| Sysmon Event 1 (Process Create) | `yggdrasil.exe` | `yggstack.exe` (PID `4516`) | Custom binary |
| Virtual adapter & `200::/7` route | `ygtun` adapter (ifIndex 10) + route | None | None |
| WFP Event 5156 (`0200::/7`) | 13 overlay connection events | 0 overlay events | Not collected |
| Event 3: Outer peer socket | `192.0.2.11:9001` (`yggdrasil.exe`) | 2 TCP events on `:9001` (`yggstack.exe`) | 1 TCP/UDP event on peer port |
| Event 3: Overlay socket (`0200::/7`) | 3 TCP events on `[201:25f3:...]:8080` | 0 (handled inside gVisor) | 0 (handled inside gVisor) |
| Event 3: Loopback handoff | 0 | 3 initiated TCP events (`127.0.0.1` -> `:8080`) | 0 (no handoff) |
| Web service access log | Client IP logged as `200:ec4d:...` IPv6 | Client IP logged as `127.0.0.1` | Client IP logged as `200:...` (in-process) |

The telemetry reflects the architectural boundary between kernel and in-process networking. In the TUN configuration, Windows manages overlay routing via the Wintun driver, recording the incoming TCP connections from Node A's overlay IPv6 address to the local HTTP listener in both Sysmon Event 3 and WFP Event 5156. In contrast, running `yggstack` routes overlay traffic inside process memory via gVisor, generating no operating system socket events for `0200::/7`. Windows recorded both the outer peer connection on port 9001 and the loopback handoff (`yggstack.exe` initiating outbound connections to `127.0.0.1:8080`), but not the inner overlay sockets.

During log analysis, several parsing considerations emerged: in PowerShell `Get-WinEvent` CSV exports, the top-level `ProcessId` column records the logging provider service (`2912`), whereas the actual socket-owning process ID and `ProcessGuid` reside inside the XML event payload. Windows client runs also generated transient `<unknown>` image rows during initial socket creation that required filtering by connection tuple. Furthermore, virtual machine snapshot rollbacks introduced clock drift, making event sequence numbers (`EventRecordID`) and `ProcessGuid` joins more dependable than timestamps alone, though `EventRecordID` establishes ordering only within an event channel, not timing relationships between hosts.

## Tracing the userspace forwarder in Sysmon

Reconstructing forwarder activity in Sysmon hinges on the `Initiated` field in Event 3: `false` indicates an accepted incoming connection on a local listener, while `true` indicates an outbound socket, including connections to `127.0.0.1`.

When `yggstack.exe` ran on Node B (PID `4516`, `ProcessGuid` `{c7d807b9-f8ea-6adb-5e01-000000000b00}`) with `-remote-tcp 80:127.0.0.1:8080`, it first accepted the external peer connection from Node A on port 9001, and then initiated three outbound connections to the local web server:

| Timestamp (UTC) | Sysmon Event | Process & Network Activity |
|---|---|---|
| `00:16:42.375` | Event 1 (Process Create) | `yggstack.exe -useconffile node-b.conf -remote-tcp 80:127.0.0.1:8080` |
| `00:21:12.344` | Event 3 (Network Connect) | `192.0.2.10:49686` -> `192.0.2.11:9001` (`tcp`, `Initiated: false`) |
| `00:21:15.840` | Event 3 (Network Connect) | `192.0.2.10:49687` -> `192.0.2.11:9001` (`tcp`, `Initiated: false`) |
| `00:23:41.980` | Event 3 (Network Connect) | `127.0.0.1:49673` -> `127.0.0.1:8080` (`tcp`, `Initiated: true`) |
| `00:23:44.236` | Event 3 (Network Connect) | `127.0.0.1:49674` -> `127.0.0.1:8080` (`tcp`, `Initiated: true`) |
| `00:23:46.520` | Event 3 (Network Connect) | `127.0.0.1:49675` -> `127.0.0.1:8080` (`tcp`, `Initiated: true`) |

Searching only for outbound traffic (`Initiated: true`) on external network interfaces misses the accepted peer connections on port 9001. Conversely, if an environment routinely suppresses loopback traffic in Sysmon to save log volume, it discards the three handoff connections to port 8080 that link the external peer session to the internal service.

## Testing the loopback forwarder correlation

To determine whether forwarder activity can be identified without relying on process names like `yggstack.exe`, static overlay ports, or `0200::/7` strings, I evaluated a correlation rule based on process behavior. The logic groups Sysmon Event 3 records by `HostName` and `ProcessGuid`, searching for any single process that participates in an external unicast connection (`Initiated: true` or `false`) and subsequently opens an outbound TCP connection to loopback (`127.0.0.1/8` or `::1`) within a 10-minute window.

Applying this rule to the baseline logs produced no matches for the direct underlay and standard TUN runs, while cleanly identifying the `yggstack` forwarder:

```text
HostName: YGG-WIN-B
Image: yggstack.exe (PID 4516)
LocalTargets: 127.0.0.1:8080
Connections: 3 Loopback, 2 External
```

The correlation matched a benign reverse proxy and missed an embedded client:

First, an ordinary Go HTTP reverse proxy containing no Yggdrasil code listening on external port 18081 and forwarding to `127.0.0.1:18082` generated an incoming external Event 3 connection and three initiated loopback connections, triggering the exact same match. This confirms that the rule detects local network forwarding patterns rather than Yggdrasil specifically. While only the Go reverse proxy was tested, administrative SSH tunnels (`ssh -L`) and local developer relays may produce the same correlation pattern.

Second, testing an application that embedded the Yggdrasil network stack directly into both the client dialer and the server listener (:18080) did not trigger this correlation. Three HTTP requests succeeded across the overlay, but on the client, Sysmon logged only process creation (Event 1) and one outbound peer connection on port 19001 (Event 3). On the server, Sysmon logged only process creation and one inbound peer connection. Because the application never opened a socket to `127.0.0.1`, the correlation produced no matches. In-process network stacks leave no host-visible loopback handoffs.

## Alternative peer transports and UDP socket orientation

To see whether switching peer transports alters socket visibility, I ran the embedded HTTP client and server across TLS (`tls://`), QUIC (`quic://`), and WebSockets (`ws://`), executing three HTTP requests against overlay port 18080:

| Transport Protocol | Peer Listener Port | Event 3 Layer-4 Protocol | Client Event 3 Direction | Server Event 3 Direction | Inner Overlay / Loopback Sockets |
|---|---|---|---|---|---|
| TLS (`tls://`) | `192.0.2.11:19002` | `tcp` | `Initiated: true` | `Initiated: false` | 0 |
| QUIC (`quic://`) | `192.0.2.11:19003` | `udp` | `Initiated: true` | `Initiated: false` | 0 |
| WebSocket (`ws://`) | `192.0.2.11:19004` | `tcp` | `Initiated: true` | `Initiated: false` | 0 |

Because Sysmon Event 3 records only Layer-4 transport protocols (`tcp` or `udp`), TLS and WebSocket peer sessions appear in logs as standard TCP sockets, while QUIC sessions appear as UDP. In all three cases, inner HTTP sessions remained inside gVisor, generating no additional Event 3 records.

In this test, the receiving QUIC server's Event 3 record logged an inverted port orientation. On the QUIC client, Sysmon logged an outbound socket (`Initiated: true`) from `192.0.2.10:61226` to `192.0.2.11:19003`. On the receiving QUIC server, Sysmon logged an inbound socket (`Initiated: false`) where `SourceIp` and `SourcePort` held the local listener (`192.0.2.11:19003`) and `DestinationIp` and `DestinationPort` held the remote client (`192.0.2.10:61226`). Because querying strictly on `DestinationPort == 19003` missed the server event in this run, hunting queries for suspected UDP peer endpoints should check both `(SourceIp, SourcePort)` and `(DestinationIp, DestinationPort)` fields.

## Telemetry limits during active data transfers

Because an embedded binary logs only a single Event 3 record when connecting to a peer, I tested how host telemetry reflects subsequent data transfers over that existing link.

To evaluate this, I configured a test client to dial Node B over `tls://192.0.2.11:19006`. After an initial warm-up GET request, the client transmitted three consecutive 1 MiB HTTP POST uploads, transferring 3 MiB of payload data across the link. HTTP keepalive was disabled, ensuring each request opened a distinct TCP session inside the userspace stack while multiplexing over the established TLS peer link. Application logs on both endpoints verified identical byte counts and payload hashes for all three uploads.

Comparing telemetry across layers shows what each sensor can and cannot prove:

| Telemetry Source | What Was Recorded | Visibility Limitations |
|---|---|---|
| Application Logs | 1 GET request + 3 HTTP 200 POSTs (`3,145,728` bytes total, matching payload hashes) | Contains no process parentage, user context, or host identity |
| Sysmon Event 1 & 3 | 1 Event 1 and 1 TCP Event 3 per host on peer port 19006 | Zero additional Event 3 records during uploads; cannot observe request counts, HTTP methods, transfer timing, or payload volume |
| Hypervisor Packet Capture (`4,809` frames) | Single bidirectional TCP flow: `4,009,675` payload bytes client-to-server and `191,618` bytes server-to-client | Inner application sessions, plaintext headers, and file boundaries remain concealed by TLS and Yggdrasil encryption |

Because Sysmon Event 3 logs socket state transitions rather than data throughput, host event logs cannot distinguish an idle peer connection exchanging periodic keepalive frames from an active 3 MiB data transfer. Network flow records (such as Zeek's `conn.log`) can capture cumulative byte volume and connection duration, establishing whether significant data movement occurred. However, determining whether that traffic constitutes authorized activity or unauthorized exfiltration requires destination service logs or decrypted payload analysis.

## Detection and investigation strategies

### Host process hunting and loopback correlation

Defenders hunting for forwarders in environments collecting loopback events should query Sysmon Event 3 records grouped by `HostName` and `ProcessGuid`, searching for processes that participate in an external socket connection and subsequently initiate an outbound connection to `127.0.0.1` or `::1` within a defined time window. While this behavioral correlation detects utilities relaying traffic into local services, defenders must account for its scope: it will not alert on fully embedded applications that handle traffic in memory, nor will it catch cross-process relays where external and loopback sockets are split across separate binaries (such as `netsh interface portproxy` or inline build tasks).

Because intrusions like MythicRatatoskr relied on execution delays and generic filenames, process hunting should prioritize process hashes (SHA-256, SHA-1, or MD5 in Event 1) rather than image names or file paths. Searches should expand backwards across parent process GUIDs rather than restricting queries to narrow windows around network events. Within a single execution, pairing the host identity with Sysmon's `ProcessGuid` reliably links network events to the responsible process instance. Across executions or host restarts, correlation must rely on executable hashes, deployment history, and process lineage. Overlay addresses cannot serve as persistent endpoint identifiers because generating a new configuration rotates the node's keys and IPv6 address (for example, regenerating keys during testing rotated `201:25f3:4142:2996:6604:a4bc:7a5f:1047` to `200:5f4d:2b2b:f8ec:4670:27a1:283d:393c`).

When an adversary runs the full TUN daemon, the installation leaves distinct host artifacts. Defenders can inspect system inventory for the Wintun adapter hardware ID, Windows services configured for `yggdrasil.exe`, or registry keys referencing the standard Wintun interface GUID (`{8f59971a-7872-4aa6-b2eb-061fc4e9d0a7}`). Unprivileged local responders can also query the default local administrative socket via `yggdrasilctl getself` on `tcp://localhost:9001` to dump the node's overlay address and public key. However, running `yggstack` sets `AdminListen: "none"` and avoids installing Wintun altogether, removing all of these host-level artifacts.

### Wire signatures and protocol characteristics

On unencrypted TCP (`tcp://`) links, Yggdrasil begins with a distinctive 123-byte `meta` frame containing the 4-byte ASCII string `meta` (`6d 65 74 61`), protocol version `0.5`, and the node's 32-byte Ed25519 public key and signature. Reliably identifying this handshake on the wire requires TCP stream reassembly and structural validation of these fields, rather than matching raw isolated packets across the network. On WebSocket (`ws://`) transports, this same `meta` frame is encapsulated within WebSocket binary frames following an initial HTTP upgrade request (`Sec-WebSocket-Protocol: ygg-ws`), allowing detection via HTTP proxy logs or WebSocket inspection.

On local broadcast domains, nodes broadcast 104-byte discovery beacons to IPv6 multicast address `[ff02::114]:9001` every few seconds unless explicitly disabled in configuration (`MulticastInterfaces: []`). These packets carry protocol version 5 and the node's public key in cleartext, providing a dependable local network indicator.

When peer links use QUIC (`quic://`), cryptographic and transport parameters can provide investigative leads, though their specific values depend on the compiled toolchain and library versions. In my test environment, the Yggdrasil binary (compiled with Go 1.25.0 and `quic-go` v0.60.0) generated QUIC ClientHello packets advertising post-quantum key agreement (`X25519MLKEM768`, code point `0x11ec`) with a 1,216-byte key share, omitted ALPN and SNI extensions, and advertised transport parameters using the standard QUIC transport-parameters extension (extension ID 57) and a 26 ms maximum ACK delay. While these observed QUIC parameters provide useful investigative context, they cannot independently identify Yggdrasil or establish authorization.

For TLS links (`tls://`), source review of `config.go` indicates that Yggdrasil nodes generate an ephemeral self-signed certificate with serial number `1`, an expiration date of `9999-12-31`, and a Common Name matching the node's 64-character hex public key. Under standard TLS 1.3, these certificate fields remain encrypted during the handshake and cannot be observed in passive packet captures. While an enterprise TLS-terminating inspection proxy could theoretically inspect these fields, this interception was not executed in these tests, and passive network monitoring cannot extract overlay keys from TLS-encrypted links.

### Practical investigation workflow

When investigating a suspected peer connection or forwarder binary:

1. Map the socket to its host process. Extract the `ProcessGuid` from the Event 3 XML payload (ignoring the event provider PID in CSV exports) and correlate it with Event 1 on the same host. Review the full process lineage, binary hash, and command-line parameters, expanding the search window backwards to account for startup delays.
2. Check for local port forwarding. Search the same `ProcessGuid` for outbound connections to `127.0.0.1` or `::1`. If loopback connections exist, resolve the destination port to identify the targeted local service and review that service's authentication logs for requests originating from localhost.
3. Quantify data volume and inspect wire artifacts. If no loopback connections exist, the host may be running an embedded in-process stack. Query network flow records (such as Zeek `conn.log`) for the external peer IP and port, searching both source and destination port fields to account for UDP/QUIC port orientation. Measure total connection duration and transferred byte volume to assess whether significant data movement occurred, and examine raw packet captures for cleartext `meta` frames or WebSocket headers.

## Conclusion

Running Yggdrasil in userspace does not conceal all endpoint network activity on Windows. Every tested variant, from standard TUN daemons to embedded in-process stacks across TCP, TLS, QUIC, and WebSockets, opens a standard underlay transport socket that Sysmon attributes to the host process in Event 3.

The visibility boundary occurs because the operating system loses socket telemetry for inner overlay traffic. By replacing the kernel virtual adapter with an in-process gVisor stack, `yggstack` and embedded clients handle `0200::/7` network flows outside Windows socket and WFP monitoring. While local port forwarding leaves a distinct loopback handoff that can be correlated in Sysmon, embedding the application layer directly into the in-process network stack removes even that indicator; in my tests, three 1 MiB uploads over an established peer connection generated no additional Sysmon Event 3 records.

Detecting this behavior requires looking at both endpoint and network boundaries. Host monitoring captures process creation, external peer sockets, and loopback forwarding handoffs, but once application traffic runs through an in-process network stack, endpoint socket visibility ends. Confirming transfer volume or active command-and-control requires pairing Sysmon process attribution with perimeter network flow records and destination service logs.

## References

ESET's [MythicRatatoskr analysis](https://www.welivesecurity.com/en/eset-research/mythicratatoskr-yggdrasil-enabled-backdoor-deployed-uac0099-sandworm-collaboration/) and [IOC repository](https://github.com/eset/malware-ioc/blob/master/mythicratatoskr/README.adoc) (`5974550`); [yggdrasil-go v0.5.14](https://github.com/yggdrasil-network/yggdrasil-go/tree/v0.5.14) (`b99b180`), [yggstack `c39db65`](https://github.com/yggdrasil-network/yggstack/tree/c39db65e5bccac4cbcf712331a87ea1952cca98b), and [public-peers](https://github.com/yggdrasil-network/public-peers) (`51c81be`); [Yggdrasil FAQ](https://yggdrasil-network.github.io/faq.html), [Sysmon documentation](https://learn.microsoft.com/en-us/sysinternals/downloads/sysmon), [WFP Event 5156](https://learn.microsoft.com/en-us/windows/security/threat-protection/auditing/event-5156), [Zeek conn.log reference](https://docs.zeek.org/en/current/reference/logs/conn.html), [Go crypto/tls documentation](https://go.dev/doc/go1.24#crypto/tls), and [RFC 9001 §5.2](https://www.rfc-editor.org/rfc/rfc9001.html#section-5.2).

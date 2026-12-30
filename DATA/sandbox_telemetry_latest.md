# sandbox_telemetry_parse — 2026-12-30 16:59:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3391143 lines=4815
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2189 |
| `process_role_sample` | 2189 |
| `store_fuse_start` | 429 |
| `boot_stage` | 4 |
| `egress_tunnel` | 3 |
| `host_boot_fetch` | 1 |

## schema (key → value types) by kind

### `boot_stage`

| key | types |
|-----|-------|
| `durationMs` | {'int': 4} |
| `kind` | {'str': 4} |
| `stage` | {'str': 4} |

### `egress_tunnel`

| key | types |
|-----|-------|
| `attempt` | {'int': 3} |
| `exitStatus` | {'int': 1} |
| `kind` | {'str': 3} |
| `outcome` | {'str': 3} |
| `runtimeS` | {'int': 1} |

### `host_boot_fetch`

| key | types |
|-----|-------|
| `durationMs` | {'int': 1} |
| `fromVersion` | {'str': 1} |
| `kind` | {'str': 1} |
| `outcome` | {'str': 1} |
| `reason` | {'str': 1} |
| `swapMs` | {'int': 1} |
| `toVersion` | {'str': 1} |

### `memory_sample`

| key | types |
|-----|-------|
| `chromeBrowserPssKb` | {'int': 2189} |
| `chromeGpuPssKb` | {'int': 2189} |
| `chromeOtherPssKb` | {'int': 2189} |
| `chromeProcesses` | {'int': 2189} |
| `chromeProfiles` | {'int': 2189} |
| `chromeRendererMaxPssKb` | {'int': 2189} |
| `chromeRendererPssKb` | {'int': 2189} |
| `chromeRenderers` | {'int': 2189} |
| `chromeTabs` | {'int': 2189} |
| `chromeTabsProbedProfiles` | {'int': 2189} |
| `chromeUtilityPssKb` | {'int': 2189} |
| `desktopPssKb` | {'int': 2189} |
| `hostPssKb` | {'int': 2189} |
| `initMode` | {'str': 2189} |
| `kind` | {'str': 2189} |
| `memAvailableKb` | {'int': 2189} |
| `memTotalKb` | {'int': 2189} |
| `memoryTuning` | {'bool': 2189} |
| `otherPssKb` | {'int': 2189} |
| `processes` | {'int': 2189} |
| `pssFallbackProcesses` | {'int': 2189} |
| `pssShmemKb` | {'int': 2189} |
| `shmemKb` | {'int': 2189} |
| `systemdProcesses` | {'int': 2189} |
| `systemdPssKb` | {'int': 2189} |
| `tmpfsDevShmKb` | {'int': 2189} |
| `tmpfsOtherKb` | {'int': 2189} |
| `tmpfsRunKb` | {'int': 2189} |
| `tmpfsRunUserKb` | {'int': 2189} |
| `tmpfsTailnetKb` | {'int': 2189} |
| `tmpfsTotalUsedKb` | {'int': 2189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2189} |
| `boundedLogPssKb` | {'int': 2189} |
| `boxNodeOtherPssKb` | {'int': 2189} |
| `boxSystemPssKb` | {'int': 2189} |
| `cookiePersistPssKb` | {'int': 2189} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2189} |
| `desktopOtherPssKb` | {'int': 2189} |
| `egressTunnelPssKb` | {'int': 2189} |
| `execDaemonPrimaryPssKb` | {'int': 2189} |
| `execDaemonWindowProcesses` | {'int': 2189} |
| `execDaemonWindowPssKb` | {'int': 2189} |
| `exitWatchPssKb` | {'int': 2189} |
| `kind` | {'str': 2189} |
| `memoryTuning` | {'bool': 2189} |
| `memoryWatchPssKb` | {'int': 2189} |
| `picomPssKb` | {'int': 2189} |
| `playwrightServerPssKb` | {'int': 2189} |
| `playwrightWorkerPssKb` | {'int': 2189} |
| `sandHostPssKb` | {'int': 2189} |
| `sessionSyncPssKb` | {'int': 2189} |
| `storeFusePssKb` | {'int': 2189} |
| `supervisorPssKb` | {'int': 2189} |
| `systemdJournaldPssKb` | {'int': 2189} |
| `systemdOtherPssKb` | {'int': 2189} |
| `trustAnchorsPssKb` | {'int': 2189} |
| `uaGovernorPssKb` | {'int': 2189} |
| `unrecognizedNodeProcesses` | {'int': 2189} |
| `unrecognizedNodePssKb` | {'int': 2189} |
| `unrecognizedOtherPssKb` | {'int': 2189} |
| `webBotAuthPssKb` | {'int': 2189} |
| `websockifyPssKb` | {'int': 2189} |
| `windowRouterPssKb` | {'int': 2189} |
| `x11vncPssKb` | {'int': 2189} |
| `xfcePanelPssKb` | {'int': 2189} |
| `xfwm4PssKb` | {'int': 2189} |
| `xvfbPssKb` | {'int': 2189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 429} |
| `kind` | {'str': 429} |
| `source` | {'str': 429} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

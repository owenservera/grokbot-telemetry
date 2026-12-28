# sandbox_telemetry_parse — 2026-12-28 18:40:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=293630 lines=427
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 189 |
| `process_role_sample` | 189 |
| `store_fuse_start` | 41 |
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
| `chromeBrowserPssKb` | {'int': 189} |
| `chromeGpuPssKb` | {'int': 189} |
| `chromeOtherPssKb` | {'int': 189} |
| `chromeProcesses` | {'int': 189} |
| `chromeProfiles` | {'int': 189} |
| `chromeRendererMaxPssKb` | {'int': 189} |
| `chromeRendererPssKb` | {'int': 189} |
| `chromeRenderers` | {'int': 189} |
| `chromeTabs` | {'int': 189} |
| `chromeTabsProbedProfiles` | {'int': 189} |
| `chromeUtilityPssKb` | {'int': 189} |
| `desktopPssKb` | {'int': 189} |
| `hostPssKb` | {'int': 189} |
| `initMode` | {'str': 189} |
| `kind` | {'str': 189} |
| `memAvailableKb` | {'int': 189} |
| `memTotalKb` | {'int': 189} |
| `memoryTuning` | {'bool': 189} |
| `otherPssKb` | {'int': 189} |
| `processes` | {'int': 189} |
| `pssFallbackProcesses` | {'int': 189} |
| `pssShmemKb` | {'int': 189} |
| `shmemKb` | {'int': 189} |
| `systemdProcesses` | {'int': 189} |
| `systemdPssKb` | {'int': 189} |
| `tmpfsDevShmKb` | {'int': 189} |
| `tmpfsOtherKb` | {'int': 189} |
| `tmpfsRunKb` | {'int': 189} |
| `tmpfsRunUserKb` | {'int': 189} |
| `tmpfsTailnetKb` | {'int': 189} |
| `tmpfsTotalUsedKb` | {'int': 189} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 189} |
| `boundedLogPssKb` | {'int': 189} |
| `boxNodeOtherPssKb` | {'int': 189} |
| `boxSystemPssKb` | {'int': 189} |
| `cookiePersistPssKb` | {'int': 189} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 189} |
| `desktopOtherPssKb` | {'int': 189} |
| `egressTunnelPssKb` | {'int': 189} |
| `execDaemonPrimaryPssKb` | {'int': 189} |
| `execDaemonWindowProcesses` | {'int': 189} |
| `execDaemonWindowPssKb` | {'int': 189} |
| `exitWatchPssKb` | {'int': 189} |
| `kind` | {'str': 189} |
| `memoryTuning` | {'bool': 189} |
| `memoryWatchPssKb` | {'int': 189} |
| `picomPssKb` | {'int': 189} |
| `playwrightServerPssKb` | {'int': 189} |
| `playwrightWorkerPssKb` | {'int': 189} |
| `sandHostPssKb` | {'int': 189} |
| `sessionSyncPssKb` | {'int': 189} |
| `storeFusePssKb` | {'int': 189} |
| `supervisorPssKb` | {'int': 189} |
| `systemdJournaldPssKb` | {'int': 189} |
| `systemdOtherPssKb` | {'int': 189} |
| `trustAnchorsPssKb` | {'int': 189} |
| `uaGovernorPssKb` | {'int': 189} |
| `unrecognizedNodeProcesses` | {'int': 189} |
| `unrecognizedNodePssKb` | {'int': 189} |
| `unrecognizedOtherPssKb` | {'int': 189} |
| `webBotAuthPssKb` | {'int': 189} |
| `websockifyPssKb` | {'int': 189} |
| `windowRouterPssKb` | {'int': 189} |
| `x11vncPssKb` | {'int': 189} |
| `xfcePanelPssKb` | {'int': 189} |
| `xfwm4PssKb` | {'int': 189} |
| `xvfbPssKb` | {'int': 189} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 41} |
| `kind` | {'str': 41} |
| `source` | {'str': 41} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=189 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

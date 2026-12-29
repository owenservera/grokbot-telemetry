# sandbox_telemetry_parse — 2026-12-29 06:35:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1102557 lines=1576
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 711 |
| `process_role_sample` | 711 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 711} |
| `chromeGpuPssKb` | {'int': 711} |
| `chromeOtherPssKb` | {'int': 711} |
| `chromeProcesses` | {'int': 711} |
| `chromeProfiles` | {'int': 711} |
| `chromeRendererMaxPssKb` | {'int': 711} |
| `chromeRendererPssKb` | {'int': 711} |
| `chromeRenderers` | {'int': 711} |
| `chromeTabs` | {'int': 711} |
| `chromeTabsProbedProfiles` | {'int': 711} |
| `chromeUtilityPssKb` | {'int': 711} |
| `desktopPssKb` | {'int': 711} |
| `hostPssKb` | {'int': 711} |
| `initMode` | {'str': 711} |
| `kind` | {'str': 711} |
| `memAvailableKb` | {'int': 711} |
| `memTotalKb` | {'int': 711} |
| `memoryTuning` | {'bool': 711} |
| `otherPssKb` | {'int': 711} |
| `processes` | {'int': 711} |
| `pssFallbackProcesses` | {'int': 711} |
| `pssShmemKb` | {'int': 711} |
| `shmemKb` | {'int': 711} |
| `systemdProcesses` | {'int': 711} |
| `systemdPssKb` | {'int': 711} |
| `tmpfsDevShmKb` | {'int': 711} |
| `tmpfsOtherKb` | {'int': 711} |
| `tmpfsRunKb` | {'int': 711} |
| `tmpfsRunUserKb` | {'int': 711} |
| `tmpfsTailnetKb` | {'int': 711} |
| `tmpfsTotalUsedKb` | {'int': 711} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 711} |
| `boundedLogPssKb` | {'int': 711} |
| `boxNodeOtherPssKb` | {'int': 711} |
| `boxSystemPssKb` | {'int': 711} |
| `cookiePersistPssKb` | {'int': 711} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 711} |
| `desktopOtherPssKb` | {'int': 711} |
| `egressTunnelPssKb` | {'int': 711} |
| `execDaemonPrimaryPssKb` | {'int': 711} |
| `execDaemonWindowProcesses` | {'int': 711} |
| `execDaemonWindowPssKb` | {'int': 711} |
| `exitWatchPssKb` | {'int': 711} |
| `kind` | {'str': 711} |
| `memoryTuning` | {'bool': 711} |
| `memoryWatchPssKb` | {'int': 711} |
| `picomPssKb` | {'int': 711} |
| `playwrightServerPssKb` | {'int': 711} |
| `playwrightWorkerPssKb` | {'int': 711} |
| `sandHostPssKb` | {'int': 711} |
| `sessionSyncPssKb` | {'int': 711} |
| `storeFusePssKb` | {'int': 711} |
| `supervisorPssKb` | {'int': 711} |
| `systemdJournaldPssKb` | {'int': 711} |
| `systemdOtherPssKb` | {'int': 711} |
| `trustAnchorsPssKb` | {'int': 711} |
| `uaGovernorPssKb` | {'int': 711} |
| `unrecognizedNodeProcesses` | {'int': 711} |
| `unrecognizedNodePssKb` | {'int': 711} |
| `unrecognizedOtherPssKb` | {'int': 711} |
| `webBotAuthPssKb` | {'int': 711} |
| `websockifyPssKb` | {'int': 711} |
| `windowRouterPssKb` | {'int': 711} |
| `x11vncPssKb` | {'int': 711} |
| `xfcePanelPssKb` | {'int': 711} |
| `xfwm4PssKb` | {'int': 711} |
| `xvfbPssKb` | {'int': 711} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=711 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

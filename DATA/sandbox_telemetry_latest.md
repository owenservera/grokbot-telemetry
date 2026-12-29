# sandbox_telemetry_parse — 2026-12-29 23:17:36 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2210786 lines=3141
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1427 |
| `process_role_sample` | 1427 |
| `store_fuse_start` | 279 |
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
| `chromeBrowserPssKb` | {'int': 1427} |
| `chromeGpuPssKb` | {'int': 1427} |
| `chromeOtherPssKb` | {'int': 1427} |
| `chromeProcesses` | {'int': 1427} |
| `chromeProfiles` | {'int': 1427} |
| `chromeRendererMaxPssKb` | {'int': 1427} |
| `chromeRendererPssKb` | {'int': 1427} |
| `chromeRenderers` | {'int': 1427} |
| `chromeTabs` | {'int': 1427} |
| `chromeTabsProbedProfiles` | {'int': 1427} |
| `chromeUtilityPssKb` | {'int': 1427} |
| `desktopPssKb` | {'int': 1427} |
| `hostPssKb` | {'int': 1427} |
| `initMode` | {'str': 1427} |
| `kind` | {'str': 1427} |
| `memAvailableKb` | {'int': 1427} |
| `memTotalKb` | {'int': 1427} |
| `memoryTuning` | {'bool': 1427} |
| `otherPssKb` | {'int': 1427} |
| `processes` | {'int': 1427} |
| `pssFallbackProcesses` | {'int': 1427} |
| `pssShmemKb` | {'int': 1427} |
| `shmemKb` | {'int': 1427} |
| `systemdProcesses` | {'int': 1427} |
| `systemdPssKb` | {'int': 1427} |
| `tmpfsDevShmKb` | {'int': 1427} |
| `tmpfsOtherKb` | {'int': 1427} |
| `tmpfsRunKb` | {'int': 1427} |
| `tmpfsRunUserKb` | {'int': 1427} |
| `tmpfsTailnetKb` | {'int': 1427} |
| `tmpfsTotalUsedKb` | {'int': 1427} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1427} |
| `boundedLogPssKb` | {'int': 1427} |
| `boxNodeOtherPssKb` | {'int': 1427} |
| `boxSystemPssKb` | {'int': 1427} |
| `cookiePersistPssKb` | {'int': 1427} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1427} |
| `desktopOtherPssKb` | {'int': 1427} |
| `egressTunnelPssKb` | {'int': 1427} |
| `execDaemonPrimaryPssKb` | {'int': 1427} |
| `execDaemonWindowProcesses` | {'int': 1427} |
| `execDaemonWindowPssKb` | {'int': 1427} |
| `exitWatchPssKb` | {'int': 1427} |
| `kind` | {'str': 1427} |
| `memoryTuning` | {'bool': 1427} |
| `memoryWatchPssKb` | {'int': 1427} |
| `picomPssKb` | {'int': 1427} |
| `playwrightServerPssKb` | {'int': 1427} |
| `playwrightWorkerPssKb` | {'int': 1427} |
| `sandHostPssKb` | {'int': 1427} |
| `sessionSyncPssKb` | {'int': 1427} |
| `storeFusePssKb` | {'int': 1427} |
| `supervisorPssKb` | {'int': 1427} |
| `systemdJournaldPssKb` | {'int': 1427} |
| `systemdOtherPssKb` | {'int': 1427} |
| `trustAnchorsPssKb` | {'int': 1427} |
| `uaGovernorPssKb` | {'int': 1427} |
| `unrecognizedNodeProcesses` | {'int': 1427} |
| `unrecognizedNodePssKb` | {'int': 1427} |
| `unrecognizedOtherPssKb` | {'int': 1427} |
| `webBotAuthPssKb` | {'int': 1427} |
| `websockifyPssKb` | {'int': 1427} |
| `windowRouterPssKb` | {'int': 1427} |
| `x11vncPssKb` | {'int': 1427} |
| `xfcePanelPssKb` | {'int': 1427} |
| `xfwm4PssKb` | {'int': 1427} |
| `xvfbPssKb` | {'int': 1427} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 279} |
| `kind` | {'str': 279} |
| `source` | {'str': 279} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1427 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

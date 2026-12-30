# sandbox_telemetry_parse — 2026-12-30 15:46:17 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3308969 lines=4697
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2136 |
| `process_role_sample` | 2136 |
| `store_fuse_start` | 417 |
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
| `chromeBrowserPssKb` | {'int': 2136} |
| `chromeGpuPssKb` | {'int': 2136} |
| `chromeOtherPssKb` | {'int': 2136} |
| `chromeProcesses` | {'int': 2136} |
| `chromeProfiles` | {'int': 2136} |
| `chromeRendererMaxPssKb` | {'int': 2136} |
| `chromeRendererPssKb` | {'int': 2136} |
| `chromeRenderers` | {'int': 2136} |
| `chromeTabs` | {'int': 2136} |
| `chromeTabsProbedProfiles` | {'int': 2136} |
| `chromeUtilityPssKb` | {'int': 2136} |
| `desktopPssKb` | {'int': 2136} |
| `hostPssKb` | {'int': 2136} |
| `initMode` | {'str': 2136} |
| `kind` | {'str': 2136} |
| `memAvailableKb` | {'int': 2136} |
| `memTotalKb` | {'int': 2136} |
| `memoryTuning` | {'bool': 2136} |
| `otherPssKb` | {'int': 2136} |
| `processes` | {'int': 2136} |
| `pssFallbackProcesses` | {'int': 2136} |
| `pssShmemKb` | {'int': 2136} |
| `shmemKb` | {'int': 2136} |
| `systemdProcesses` | {'int': 2136} |
| `systemdPssKb` | {'int': 2136} |
| `tmpfsDevShmKb` | {'int': 2136} |
| `tmpfsOtherKb` | {'int': 2136} |
| `tmpfsRunKb` | {'int': 2136} |
| `tmpfsRunUserKb` | {'int': 2136} |
| `tmpfsTailnetKb` | {'int': 2136} |
| `tmpfsTotalUsedKb` | {'int': 2136} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2136} |
| `boundedLogPssKb` | {'int': 2136} |
| `boxNodeOtherPssKb` | {'int': 2136} |
| `boxSystemPssKb` | {'int': 2136} |
| `cookiePersistPssKb` | {'int': 2136} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2136} |
| `desktopOtherPssKb` | {'int': 2136} |
| `egressTunnelPssKb` | {'int': 2136} |
| `execDaemonPrimaryPssKb` | {'int': 2136} |
| `execDaemonWindowProcesses` | {'int': 2136} |
| `execDaemonWindowPssKb` | {'int': 2136} |
| `exitWatchPssKb` | {'int': 2136} |
| `kind` | {'str': 2136} |
| `memoryTuning` | {'bool': 2136} |
| `memoryWatchPssKb` | {'int': 2136} |
| `picomPssKb` | {'int': 2136} |
| `playwrightServerPssKb` | {'int': 2136} |
| `playwrightWorkerPssKb` | {'int': 2136} |
| `sandHostPssKb` | {'int': 2136} |
| `sessionSyncPssKb` | {'int': 2136} |
| `storeFusePssKb` | {'int': 2136} |
| `supervisorPssKb` | {'int': 2136} |
| `systemdJournaldPssKb` | {'int': 2136} |
| `systemdOtherPssKb` | {'int': 2136} |
| `trustAnchorsPssKb` | {'int': 2136} |
| `uaGovernorPssKb` | {'int': 2136} |
| `unrecognizedNodeProcesses` | {'int': 2136} |
| `unrecognizedNodePssKb` | {'int': 2136} |
| `unrecognizedOtherPssKb` | {'int': 2136} |
| `webBotAuthPssKb` | {'int': 2136} |
| `websockifyPssKb` | {'int': 2136} |
| `windowRouterPssKb` | {'int': 2136} |
| `x11vncPssKb` | {'int': 2136} |
| `xfcePanelPssKb` | {'int': 2136} |
| `xfwm4PssKb` | {'int': 2136} |
| `xvfbPssKb` | {'int': 2136} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 417} |
| `kind` | {'str': 417} |
| `source` | {'str': 417} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2136 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

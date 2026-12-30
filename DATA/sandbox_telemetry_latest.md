# sandbox_telemetry_parse — 2026-12-30 03:58:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2514532 lines=3573
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1623 |
| `process_role_sample` | 1623 |
| `store_fuse_start` | 319 |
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
| `chromeBrowserPssKb` | {'int': 1623} |
| `chromeGpuPssKb` | {'int': 1623} |
| `chromeOtherPssKb` | {'int': 1623} |
| `chromeProcesses` | {'int': 1623} |
| `chromeProfiles` | {'int': 1623} |
| `chromeRendererMaxPssKb` | {'int': 1623} |
| `chromeRendererPssKb` | {'int': 1623} |
| `chromeRenderers` | {'int': 1623} |
| `chromeTabs` | {'int': 1623} |
| `chromeTabsProbedProfiles` | {'int': 1623} |
| `chromeUtilityPssKb` | {'int': 1623} |
| `desktopPssKb` | {'int': 1623} |
| `hostPssKb` | {'int': 1623} |
| `initMode` | {'str': 1623} |
| `kind` | {'str': 1623} |
| `memAvailableKb` | {'int': 1623} |
| `memTotalKb` | {'int': 1623} |
| `memoryTuning` | {'bool': 1623} |
| `otherPssKb` | {'int': 1623} |
| `processes` | {'int': 1623} |
| `pssFallbackProcesses` | {'int': 1623} |
| `pssShmemKb` | {'int': 1623} |
| `shmemKb` | {'int': 1623} |
| `systemdProcesses` | {'int': 1623} |
| `systemdPssKb` | {'int': 1623} |
| `tmpfsDevShmKb` | {'int': 1623} |
| `tmpfsOtherKb` | {'int': 1623} |
| `tmpfsRunKb` | {'int': 1623} |
| `tmpfsRunUserKb` | {'int': 1623} |
| `tmpfsTailnetKb` | {'int': 1623} |
| `tmpfsTotalUsedKb` | {'int': 1623} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1623} |
| `boundedLogPssKb` | {'int': 1623} |
| `boxNodeOtherPssKb` | {'int': 1623} |
| `boxSystemPssKb` | {'int': 1623} |
| `cookiePersistPssKb` | {'int': 1623} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1623} |
| `desktopOtherPssKb` | {'int': 1623} |
| `egressTunnelPssKb` | {'int': 1623} |
| `execDaemonPrimaryPssKb` | {'int': 1623} |
| `execDaemonWindowProcesses` | {'int': 1623} |
| `execDaemonWindowPssKb` | {'int': 1623} |
| `exitWatchPssKb` | {'int': 1623} |
| `kind` | {'str': 1623} |
| `memoryTuning` | {'bool': 1623} |
| `memoryWatchPssKb` | {'int': 1623} |
| `picomPssKb` | {'int': 1623} |
| `playwrightServerPssKb` | {'int': 1623} |
| `playwrightWorkerPssKb` | {'int': 1623} |
| `sandHostPssKb` | {'int': 1623} |
| `sessionSyncPssKb` | {'int': 1623} |
| `storeFusePssKb` | {'int': 1623} |
| `supervisorPssKb` | {'int': 1623} |
| `systemdJournaldPssKb` | {'int': 1623} |
| `systemdOtherPssKb` | {'int': 1623} |
| `trustAnchorsPssKb` | {'int': 1623} |
| `uaGovernorPssKb` | {'int': 1623} |
| `unrecognizedNodeProcesses` | {'int': 1623} |
| `unrecognizedNodePssKb` | {'int': 1623} |
| `unrecognizedOtherPssKb` | {'int': 1623} |
| `webBotAuthPssKb` | {'int': 1623} |
| `websockifyPssKb` | {'int': 1623} |
| `windowRouterPssKb` | {'int': 1623} |
| `x11vncPssKb` | {'int': 1623} |
| `xfcePanelPssKb` | {'int': 1623} |
| `xfwm4PssKb` | {'int': 1623} |
| `xvfbPssKb` | {'int': 1623} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 319} |
| `kind` | {'str': 319} |
| `source` | {'str': 319} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1623 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

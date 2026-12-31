# sandbox_telemetry_parse — 2026-12-31 21:20:13 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5203471 lines=7423
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3357 |
| `process_role_sample` | 3357 |
| `store_fuse_start` | 697 |
| `egress_tunnel` | 7 |
| `boot_stage` | 4 |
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
| `attempt` | {'int': 7} |
| `exitStatus` | {'int': 3} |
| `kind` | {'str': 7} |
| `outcome` | {'str': 7} |
| `runtimeS` | {'int': 3} |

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
| `chromeBrowserPssKb` | {'int': 3357} |
| `chromeGpuPssKb` | {'int': 3357} |
| `chromeOtherPssKb` | {'int': 3357} |
| `chromeProcesses` | {'int': 3357} |
| `chromeProfiles` | {'int': 3357} |
| `chromeRendererMaxPssKb` | {'int': 3357} |
| `chromeRendererPssKb` | {'int': 3357} |
| `chromeRenderers` | {'int': 3357} |
| `chromeTabs` | {'int': 3357} |
| `chromeTabsProbedProfiles` | {'int': 3357} |
| `chromeUtilityPssKb` | {'int': 3357} |
| `desktopPssKb` | {'int': 3357} |
| `hostPssKb` | {'int': 3357} |
| `initMode` | {'str': 3357} |
| `kind` | {'str': 3357} |
| `memAvailableKb` | {'int': 3357} |
| `memTotalKb` | {'int': 3357} |
| `memoryTuning` | {'bool': 3357} |
| `otherPssKb` | {'int': 3357} |
| `processes` | {'int': 3357} |
| `pssFallbackProcesses` | {'int': 3357} |
| `pssShmemKb` | {'int': 3357} |
| `shmemKb` | {'int': 3357} |
| `systemdProcesses` | {'int': 3357} |
| `systemdPssKb` | {'int': 3357} |
| `tmpfsDevShmKb` | {'int': 3357} |
| `tmpfsOtherKb` | {'int': 3357} |
| `tmpfsRunKb` | {'int': 3357} |
| `tmpfsRunUserKb` | {'int': 3357} |
| `tmpfsTailnetKb` | {'int': 3357} |
| `tmpfsTotalUsedKb` | {'int': 3357} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3357} |
| `boundedLogPssKb` | {'int': 3357} |
| `boxNodeOtherPssKb` | {'int': 3357} |
| `boxSystemPssKb` | {'int': 3357} |
| `cookiePersistPssKb` | {'int': 3357} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3357} |
| `desktopOtherPssKb` | {'int': 3357} |
| `egressTunnelPssKb` | {'int': 3357} |
| `execDaemonPrimaryPssKb` | {'int': 3357} |
| `execDaemonWindowProcesses` | {'int': 3357} |
| `execDaemonWindowPssKb` | {'int': 3357} |
| `exitWatchPssKb` | {'int': 3357} |
| `kind` | {'str': 3357} |
| `memoryTuning` | {'bool': 3357} |
| `memoryWatchPssKb` | {'int': 3357} |
| `picomPssKb` | {'int': 3357} |
| `playwrightServerPssKb` | {'int': 3357} |
| `playwrightWorkerPssKb` | {'int': 3357} |
| `sandHostPssKb` | {'int': 3357} |
| `sessionSyncPssKb` | {'int': 3357} |
| `storeFusePssKb` | {'int': 3357} |
| `supervisorPssKb` | {'int': 3357} |
| `systemdJournaldPssKb` | {'int': 3357} |
| `systemdOtherPssKb` | {'int': 3357} |
| `trustAnchorsPssKb` | {'int': 3357} |
| `uaGovernorPssKb` | {'int': 3357} |
| `unrecognizedNodeProcesses` | {'int': 3357} |
| `unrecognizedNodePssKb` | {'int': 3357} |
| `unrecognizedOtherPssKb` | {'int': 3357} |
| `webBotAuthPssKb` | {'int': 3357} |
| `websockifyPssKb` | {'int': 3357} |
| `windowRouterPssKb` | {'int': 3357} |
| `x11vncPssKb` | {'int': 3357} |
| `xfcePanelPssKb` | {'int': 3357} |
| `xfwm4PssKb` | {'int': 3357} |
| `xvfbPssKb` | {'int': 3357} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 697} |
| `kind` | {'str': 697} |
| `source` | {'str': 697} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3357 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

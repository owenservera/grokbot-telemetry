# sandbox_telemetry_parse — 2026-12-29 08:32:20 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1223275 lines=1746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 789 |
| `process_role_sample` | 789 |
| `store_fuse_start` | 160 |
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
| `chromeBrowserPssKb` | {'int': 789} |
| `chromeGpuPssKb` | {'int': 789} |
| `chromeOtherPssKb` | {'int': 789} |
| `chromeProcesses` | {'int': 789} |
| `chromeProfiles` | {'int': 789} |
| `chromeRendererMaxPssKb` | {'int': 789} |
| `chromeRendererPssKb` | {'int': 789} |
| `chromeRenderers` | {'int': 789} |
| `chromeTabs` | {'int': 789} |
| `chromeTabsProbedProfiles` | {'int': 789} |
| `chromeUtilityPssKb` | {'int': 789} |
| `desktopPssKb` | {'int': 789} |
| `hostPssKb` | {'int': 789} |
| `initMode` | {'str': 789} |
| `kind` | {'str': 789} |
| `memAvailableKb` | {'int': 789} |
| `memTotalKb` | {'int': 789} |
| `memoryTuning` | {'bool': 789} |
| `otherPssKb` | {'int': 789} |
| `processes` | {'int': 789} |
| `pssFallbackProcesses` | {'int': 789} |
| `pssShmemKb` | {'int': 789} |
| `shmemKb` | {'int': 789} |
| `systemdProcesses` | {'int': 789} |
| `systemdPssKb` | {'int': 789} |
| `tmpfsDevShmKb` | {'int': 789} |
| `tmpfsOtherKb` | {'int': 789} |
| `tmpfsRunKb` | {'int': 789} |
| `tmpfsRunUserKb` | {'int': 789} |
| `tmpfsTailnetKb` | {'int': 789} |
| `tmpfsTotalUsedKb` | {'int': 789} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 789} |
| `boundedLogPssKb` | {'int': 789} |
| `boxNodeOtherPssKb` | {'int': 789} |
| `boxSystemPssKb` | {'int': 789} |
| `cookiePersistPssKb` | {'int': 789} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 789} |
| `desktopOtherPssKb` | {'int': 789} |
| `egressTunnelPssKb` | {'int': 789} |
| `execDaemonPrimaryPssKb` | {'int': 789} |
| `execDaemonWindowProcesses` | {'int': 789} |
| `execDaemonWindowPssKb` | {'int': 789} |
| `exitWatchPssKb` | {'int': 789} |
| `kind` | {'str': 789} |
| `memoryTuning` | {'bool': 789} |
| `memoryWatchPssKb` | {'int': 789} |
| `picomPssKb` | {'int': 789} |
| `playwrightServerPssKb` | {'int': 789} |
| `playwrightWorkerPssKb` | {'int': 789} |
| `sandHostPssKb` | {'int': 789} |
| `sessionSyncPssKb` | {'int': 789} |
| `storeFusePssKb` | {'int': 789} |
| `supervisorPssKb` | {'int': 789} |
| `systemdJournaldPssKb` | {'int': 789} |
| `systemdOtherPssKb` | {'int': 789} |
| `trustAnchorsPssKb` | {'int': 789} |
| `uaGovernorPssKb` | {'int': 789} |
| `unrecognizedNodeProcesses` | {'int': 789} |
| `unrecognizedNodePssKb` | {'int': 789} |
| `unrecognizedOtherPssKb` | {'int': 789} |
| `webBotAuthPssKb` | {'int': 789} |
| `websockifyPssKb` | {'int': 789} |
| `windowRouterPssKb` | {'int': 789} |
| `x11vncPssKb` | {'int': 789} |
| `xfcePanelPssKb` | {'int': 789} |
| `xfwm4PssKb` | {'int': 789} |
| `xvfbPssKb` | {'int': 789} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 160} |
| `kind` | {'str': 160} |
| `source` | {'str': 160} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=789 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

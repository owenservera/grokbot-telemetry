# sandbox_telemetry_parse — 2027-01-01 06:35:47 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5807086 lines=8293
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3746 |
| `process_role_sample` | 3746 |
| `store_fuse_start` | 789 |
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
| `chromeBrowserPssKb` | {'int': 3746} |
| `chromeGpuPssKb` | {'int': 3746} |
| `chromeOtherPssKb` | {'int': 3746} |
| `chromeProcesses` | {'int': 3746} |
| `chromeProfiles` | {'int': 3746} |
| `chromeRendererMaxPssKb` | {'int': 3746} |
| `chromeRendererPssKb` | {'int': 3746} |
| `chromeRenderers` | {'int': 3746} |
| `chromeTabs` | {'int': 3746} |
| `chromeTabsProbedProfiles` | {'int': 3746} |
| `chromeUtilityPssKb` | {'int': 3746} |
| `desktopPssKb` | {'int': 3746} |
| `hostPssKb` | {'int': 3746} |
| `initMode` | {'str': 3746} |
| `kind` | {'str': 3746} |
| `memAvailableKb` | {'int': 3746} |
| `memTotalKb` | {'int': 3746} |
| `memoryTuning` | {'bool': 3746} |
| `otherPssKb` | {'int': 3746} |
| `processes` | {'int': 3746} |
| `pssFallbackProcesses` | {'int': 3746} |
| `pssShmemKb` | {'int': 3746} |
| `shmemKb` | {'int': 3746} |
| `systemdProcesses` | {'int': 3746} |
| `systemdPssKb` | {'int': 3746} |
| `tmpfsDevShmKb` | {'int': 3746} |
| `tmpfsOtherKb` | {'int': 3746} |
| `tmpfsRunKb` | {'int': 3746} |
| `tmpfsRunUserKb` | {'int': 3746} |
| `tmpfsTailnetKb` | {'int': 3746} |
| `tmpfsTotalUsedKb` | {'int': 3746} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3746} |
| `boundedLogPssKb` | {'int': 3746} |
| `boxNodeOtherPssKb` | {'int': 3746} |
| `boxSystemPssKb` | {'int': 3746} |
| `cookiePersistPssKb` | {'int': 3746} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3746} |
| `desktopOtherPssKb` | {'int': 3746} |
| `egressTunnelPssKb` | {'int': 3746} |
| `execDaemonPrimaryPssKb` | {'int': 3746} |
| `execDaemonWindowProcesses` | {'int': 3746} |
| `execDaemonWindowPssKb` | {'int': 3746} |
| `exitWatchPssKb` | {'int': 3746} |
| `kind` | {'str': 3746} |
| `memoryTuning` | {'bool': 3746} |
| `memoryWatchPssKb` | {'int': 3746} |
| `picomPssKb` | {'int': 3746} |
| `playwrightServerPssKb` | {'int': 3746} |
| `playwrightWorkerPssKb` | {'int': 3746} |
| `sandHostPssKb` | {'int': 3746} |
| `sessionSyncPssKb` | {'int': 3746} |
| `storeFusePssKb` | {'int': 3746} |
| `supervisorPssKb` | {'int': 3746} |
| `systemdJournaldPssKb` | {'int': 3746} |
| `systemdOtherPssKb` | {'int': 3746} |
| `trustAnchorsPssKb` | {'int': 3746} |
| `uaGovernorPssKb` | {'int': 3746} |
| `unrecognizedNodeProcesses` | {'int': 3746} |
| `unrecognizedNodePssKb` | {'int': 3746} |
| `unrecognizedOtherPssKb` | {'int': 3746} |
| `webBotAuthPssKb` | {'int': 3746} |
| `websockifyPssKb` | {'int': 3746} |
| `windowRouterPssKb` | {'int': 3746} |
| `x11vncPssKb` | {'int': 3746} |
| `xfcePanelPssKb` | {'int': 3746} |
| `xfwm4PssKb` | {'int': 3746} |
| `xvfbPssKb` | {'int': 3746} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 789} |
| `kind` | {'str': 789} |
| `source` | {'str': 789} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3746 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

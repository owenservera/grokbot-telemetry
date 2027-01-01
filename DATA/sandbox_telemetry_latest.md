# sandbox_telemetry_parse — 2027-01-01 05:35:37 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5740332 lines=8196
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3703 |
| `process_role_sample` | 3703 |
| `store_fuse_start` | 778 |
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
| `chromeBrowserPssKb` | {'int': 3703} |
| `chromeGpuPssKb` | {'int': 3703} |
| `chromeOtherPssKb` | {'int': 3703} |
| `chromeProcesses` | {'int': 3703} |
| `chromeProfiles` | {'int': 3703} |
| `chromeRendererMaxPssKb` | {'int': 3703} |
| `chromeRendererPssKb` | {'int': 3703} |
| `chromeRenderers` | {'int': 3703} |
| `chromeTabs` | {'int': 3703} |
| `chromeTabsProbedProfiles` | {'int': 3703} |
| `chromeUtilityPssKb` | {'int': 3703} |
| `desktopPssKb` | {'int': 3703} |
| `hostPssKb` | {'int': 3703} |
| `initMode` | {'str': 3703} |
| `kind` | {'str': 3703} |
| `memAvailableKb` | {'int': 3703} |
| `memTotalKb` | {'int': 3703} |
| `memoryTuning` | {'bool': 3703} |
| `otherPssKb` | {'int': 3703} |
| `processes` | {'int': 3703} |
| `pssFallbackProcesses` | {'int': 3703} |
| `pssShmemKb` | {'int': 3703} |
| `shmemKb` | {'int': 3703} |
| `systemdProcesses` | {'int': 3703} |
| `systemdPssKb` | {'int': 3703} |
| `tmpfsDevShmKb` | {'int': 3703} |
| `tmpfsOtherKb` | {'int': 3703} |
| `tmpfsRunKb` | {'int': 3703} |
| `tmpfsRunUserKb` | {'int': 3703} |
| `tmpfsTailnetKb` | {'int': 3703} |
| `tmpfsTotalUsedKb` | {'int': 3703} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3703} |
| `boundedLogPssKb` | {'int': 3703} |
| `boxNodeOtherPssKb` | {'int': 3703} |
| `boxSystemPssKb` | {'int': 3703} |
| `cookiePersistPssKb` | {'int': 3703} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3703} |
| `desktopOtherPssKb` | {'int': 3703} |
| `egressTunnelPssKb` | {'int': 3703} |
| `execDaemonPrimaryPssKb` | {'int': 3703} |
| `execDaemonWindowProcesses` | {'int': 3703} |
| `execDaemonWindowPssKb` | {'int': 3703} |
| `exitWatchPssKb` | {'int': 3703} |
| `kind` | {'str': 3703} |
| `memoryTuning` | {'bool': 3703} |
| `memoryWatchPssKb` | {'int': 3703} |
| `picomPssKb` | {'int': 3703} |
| `playwrightServerPssKb` | {'int': 3703} |
| `playwrightWorkerPssKb` | {'int': 3703} |
| `sandHostPssKb` | {'int': 3703} |
| `sessionSyncPssKb` | {'int': 3703} |
| `storeFusePssKb` | {'int': 3703} |
| `supervisorPssKb` | {'int': 3703} |
| `systemdJournaldPssKb` | {'int': 3703} |
| `systemdOtherPssKb` | {'int': 3703} |
| `trustAnchorsPssKb` | {'int': 3703} |
| `uaGovernorPssKb` | {'int': 3703} |
| `unrecognizedNodeProcesses` | {'int': 3703} |
| `unrecognizedNodePssKb` | {'int': 3703} |
| `unrecognizedOtherPssKb` | {'int': 3703} |
| `webBotAuthPssKb` | {'int': 3703} |
| `websockifyPssKb` | {'int': 3703} |
| `windowRouterPssKb` | {'int': 3703} |
| `x11vncPssKb` | {'int': 3703} |
| `xfcePanelPssKb` | {'int': 3703} |
| `xfwm4PssKb` | {'int': 3703} |
| `xvfbPssKb` | {'int': 3703} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 778} |
| `kind` | {'str': 778} |
| `source` | {'str': 778} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3703 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

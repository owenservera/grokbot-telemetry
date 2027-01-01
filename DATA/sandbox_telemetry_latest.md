# sandbox_telemetry_parse — 2027-01-01 05:03:41 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5707594 lines=8147
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3682 |
| `process_role_sample` | 3682 |
| `store_fuse_start` | 771 |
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
| `chromeBrowserPssKb` | {'int': 3682} |
| `chromeGpuPssKb` | {'int': 3682} |
| `chromeOtherPssKb` | {'int': 3682} |
| `chromeProcesses` | {'int': 3682} |
| `chromeProfiles` | {'int': 3682} |
| `chromeRendererMaxPssKb` | {'int': 3682} |
| `chromeRendererPssKb` | {'int': 3682} |
| `chromeRenderers` | {'int': 3682} |
| `chromeTabs` | {'int': 3682} |
| `chromeTabsProbedProfiles` | {'int': 3682} |
| `chromeUtilityPssKb` | {'int': 3682} |
| `desktopPssKb` | {'int': 3682} |
| `hostPssKb` | {'int': 3682} |
| `initMode` | {'str': 3682} |
| `kind` | {'str': 3682} |
| `memAvailableKb` | {'int': 3682} |
| `memTotalKb` | {'int': 3682} |
| `memoryTuning` | {'bool': 3682} |
| `otherPssKb` | {'int': 3682} |
| `processes` | {'int': 3682} |
| `pssFallbackProcesses` | {'int': 3682} |
| `pssShmemKb` | {'int': 3682} |
| `shmemKb` | {'int': 3682} |
| `systemdProcesses` | {'int': 3682} |
| `systemdPssKb` | {'int': 3682} |
| `tmpfsDevShmKb` | {'int': 3682} |
| `tmpfsOtherKb` | {'int': 3682} |
| `tmpfsRunKb` | {'int': 3682} |
| `tmpfsRunUserKb` | {'int': 3682} |
| `tmpfsTailnetKb` | {'int': 3682} |
| `tmpfsTotalUsedKb` | {'int': 3682} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3682} |
| `boundedLogPssKb` | {'int': 3682} |
| `boxNodeOtherPssKb` | {'int': 3682} |
| `boxSystemPssKb` | {'int': 3682} |
| `cookiePersistPssKb` | {'int': 3682} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3682} |
| `desktopOtherPssKb` | {'int': 3682} |
| `egressTunnelPssKb` | {'int': 3682} |
| `execDaemonPrimaryPssKb` | {'int': 3682} |
| `execDaemonWindowProcesses` | {'int': 3682} |
| `execDaemonWindowPssKb` | {'int': 3682} |
| `exitWatchPssKb` | {'int': 3682} |
| `kind` | {'str': 3682} |
| `memoryTuning` | {'bool': 3682} |
| `memoryWatchPssKb` | {'int': 3682} |
| `picomPssKb` | {'int': 3682} |
| `playwrightServerPssKb` | {'int': 3682} |
| `playwrightWorkerPssKb` | {'int': 3682} |
| `sandHostPssKb` | {'int': 3682} |
| `sessionSyncPssKb` | {'int': 3682} |
| `storeFusePssKb` | {'int': 3682} |
| `supervisorPssKb` | {'int': 3682} |
| `systemdJournaldPssKb` | {'int': 3682} |
| `systemdOtherPssKb` | {'int': 3682} |
| `trustAnchorsPssKb` | {'int': 3682} |
| `uaGovernorPssKb` | {'int': 3682} |
| `unrecognizedNodeProcesses` | {'int': 3682} |
| `unrecognizedNodePssKb` | {'int': 3682} |
| `unrecognizedOtherPssKb` | {'int': 3682} |
| `webBotAuthPssKb` | {'int': 3682} |
| `websockifyPssKb` | {'int': 3682} |
| `windowRouterPssKb` | {'int': 3682} |
| `x11vncPssKb` | {'int': 3682} |
| `xfcePanelPssKb` | {'int': 3682} |
| `xfwm4PssKb` | {'int': 3682} |
| `xvfbPssKb` | {'int': 3682} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 771} |
| `kind` | {'str': 771} |
| `source` | {'str': 771} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3682 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

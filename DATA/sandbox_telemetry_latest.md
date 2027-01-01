# sandbox_telemetry_parse — 2027-01-01 03:07:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5581783 lines=7965
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3601 |
| `process_role_sample` | 3601 |
| `store_fuse_start` | 751 |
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
| `chromeBrowserPssKb` | {'int': 3601} |
| `chromeGpuPssKb` | {'int': 3601} |
| `chromeOtherPssKb` | {'int': 3601} |
| `chromeProcesses` | {'int': 3601} |
| `chromeProfiles` | {'int': 3601} |
| `chromeRendererMaxPssKb` | {'int': 3601} |
| `chromeRendererPssKb` | {'int': 3601} |
| `chromeRenderers` | {'int': 3601} |
| `chromeTabs` | {'int': 3601} |
| `chromeTabsProbedProfiles` | {'int': 3601} |
| `chromeUtilityPssKb` | {'int': 3601} |
| `desktopPssKb` | {'int': 3601} |
| `hostPssKb` | {'int': 3601} |
| `initMode` | {'str': 3601} |
| `kind` | {'str': 3601} |
| `memAvailableKb` | {'int': 3601} |
| `memTotalKb` | {'int': 3601} |
| `memoryTuning` | {'bool': 3601} |
| `otherPssKb` | {'int': 3601} |
| `processes` | {'int': 3601} |
| `pssFallbackProcesses` | {'int': 3601} |
| `pssShmemKb` | {'int': 3601} |
| `shmemKb` | {'int': 3601} |
| `systemdProcesses` | {'int': 3601} |
| `systemdPssKb` | {'int': 3601} |
| `tmpfsDevShmKb` | {'int': 3601} |
| `tmpfsOtherKb` | {'int': 3601} |
| `tmpfsRunKb` | {'int': 3601} |
| `tmpfsRunUserKb` | {'int': 3601} |
| `tmpfsTailnetKb` | {'int': 3601} |
| `tmpfsTotalUsedKb` | {'int': 3601} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3601} |
| `boundedLogPssKb` | {'int': 3601} |
| `boxNodeOtherPssKb` | {'int': 3601} |
| `boxSystemPssKb` | {'int': 3601} |
| `cookiePersistPssKb` | {'int': 3601} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3601} |
| `desktopOtherPssKb` | {'int': 3601} |
| `egressTunnelPssKb` | {'int': 3601} |
| `execDaemonPrimaryPssKb` | {'int': 3601} |
| `execDaemonWindowProcesses` | {'int': 3601} |
| `execDaemonWindowPssKb` | {'int': 3601} |
| `exitWatchPssKb` | {'int': 3601} |
| `kind` | {'str': 3601} |
| `memoryTuning` | {'bool': 3601} |
| `memoryWatchPssKb` | {'int': 3601} |
| `picomPssKb` | {'int': 3601} |
| `playwrightServerPssKb` | {'int': 3601} |
| `playwrightWorkerPssKb` | {'int': 3601} |
| `sandHostPssKb` | {'int': 3601} |
| `sessionSyncPssKb` | {'int': 3601} |
| `storeFusePssKb` | {'int': 3601} |
| `supervisorPssKb` | {'int': 3601} |
| `systemdJournaldPssKb` | {'int': 3601} |
| `systemdOtherPssKb` | {'int': 3601} |
| `trustAnchorsPssKb` | {'int': 3601} |
| `uaGovernorPssKb` | {'int': 3601} |
| `unrecognizedNodeProcesses` | {'int': 3601} |
| `unrecognizedNodePssKb` | {'int': 3601} |
| `unrecognizedOtherPssKb` | {'int': 3601} |
| `webBotAuthPssKb` | {'int': 3601} |
| `websockifyPssKb` | {'int': 3601} |
| `windowRouterPssKb` | {'int': 3601} |
| `x11vncPssKb` | {'int': 3601} |
| `xfcePanelPssKb` | {'int': 3601} |
| `xfwm4PssKb` | {'int': 3601} |
| `xvfbPssKb` | {'int': 3601} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 751} |
| `kind` | {'str': 751} |
| `source` | {'str': 751} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3601 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

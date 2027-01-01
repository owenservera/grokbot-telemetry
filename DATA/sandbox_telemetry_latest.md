# sandbox_telemetry_parse — 2027-01-01 15:22:02 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6356376 lines=9084
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4100 |
| `process_role_sample` | 4100 |
| `store_fuse_start` | 872 |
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
| `chromeBrowserPssKb` | {'int': 4100} |
| `chromeGpuPssKb` | {'int': 4100} |
| `chromeOtherPssKb` | {'int': 4100} |
| `chromeProcesses` | {'int': 4100} |
| `chromeProfiles` | {'int': 4100} |
| `chromeRendererMaxPssKb` | {'int': 4100} |
| `chromeRendererPssKb` | {'int': 4100} |
| `chromeRenderers` | {'int': 4100} |
| `chromeTabs` | {'int': 4100} |
| `chromeTabsProbedProfiles` | {'int': 4100} |
| `chromeUtilityPssKb` | {'int': 4100} |
| `desktopPssKb` | {'int': 4100} |
| `hostPssKb` | {'int': 4100} |
| `initMode` | {'str': 4100} |
| `kind` | {'str': 4100} |
| `memAvailableKb` | {'int': 4100} |
| `memTotalKb` | {'int': 4100} |
| `memoryTuning` | {'bool': 4100} |
| `otherPssKb` | {'int': 4100} |
| `processes` | {'int': 4100} |
| `pssFallbackProcesses` | {'int': 4100} |
| `pssShmemKb` | {'int': 4100} |
| `shmemKb` | {'int': 4100} |
| `systemdProcesses` | {'int': 4100} |
| `systemdPssKb` | {'int': 4100} |
| `tmpfsDevShmKb` | {'int': 4100} |
| `tmpfsOtherKb` | {'int': 4100} |
| `tmpfsRunKb` | {'int': 4100} |
| `tmpfsRunUserKb` | {'int': 4100} |
| `tmpfsTailnetKb` | {'int': 4100} |
| `tmpfsTotalUsedKb` | {'int': 4100} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4100} |
| `boundedLogPssKb` | {'int': 4100} |
| `boxNodeOtherPssKb` | {'int': 4100} |
| `boxSystemPssKb` | {'int': 4100} |
| `cookiePersistPssKb` | {'int': 4100} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4100} |
| `desktopOtherPssKb` | {'int': 4100} |
| `egressTunnelPssKb` | {'int': 4100} |
| `execDaemonPrimaryPssKb` | {'int': 4100} |
| `execDaemonWindowProcesses` | {'int': 4100} |
| `execDaemonWindowPssKb` | {'int': 4100} |
| `exitWatchPssKb` | {'int': 4100} |
| `kind` | {'str': 4100} |
| `memoryTuning` | {'bool': 4100} |
| `memoryWatchPssKb` | {'int': 4100} |
| `picomPssKb` | {'int': 4100} |
| `playwrightServerPssKb` | {'int': 4100} |
| `playwrightWorkerPssKb` | {'int': 4100} |
| `sandHostPssKb` | {'int': 4100} |
| `sessionSyncPssKb` | {'int': 4100} |
| `storeFusePssKb` | {'int': 4100} |
| `supervisorPssKb` | {'int': 4100} |
| `systemdJournaldPssKb` | {'int': 4100} |
| `systemdOtherPssKb` | {'int': 4100} |
| `trustAnchorsPssKb` | {'int': 4100} |
| `uaGovernorPssKb` | {'int': 4100} |
| `unrecognizedNodeProcesses` | {'int': 4100} |
| `unrecognizedNodePssKb` | {'int': 4100} |
| `unrecognizedOtherPssKb` | {'int': 4100} |
| `webBotAuthPssKb` | {'int': 4100} |
| `websockifyPssKb` | {'int': 4100} |
| `windowRouterPssKb` | {'int': 4100} |
| `x11vncPssKb` | {'int': 4100} |
| `xfcePanelPssKb` | {'int': 4100} |
| `xfwm4PssKb` | {'int': 4100} |
| `xvfbPssKb` | {'int': 4100} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 872} |
| `kind` | {'str': 872} |
| `source` | {'str': 872} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4100 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

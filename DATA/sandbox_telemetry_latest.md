# sandbox_telemetry_parse — 2027-01-01 06:04:18 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5769683 lines=8237
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3722 |
| `process_role_sample` | 3722 |
| `store_fuse_start` | 781 |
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
| `chromeBrowserPssKb` | {'int': 3722} |
| `chromeGpuPssKb` | {'int': 3722} |
| `chromeOtherPssKb` | {'int': 3722} |
| `chromeProcesses` | {'int': 3722} |
| `chromeProfiles` | {'int': 3722} |
| `chromeRendererMaxPssKb` | {'int': 3722} |
| `chromeRendererPssKb` | {'int': 3722} |
| `chromeRenderers` | {'int': 3722} |
| `chromeTabs` | {'int': 3722} |
| `chromeTabsProbedProfiles` | {'int': 3722} |
| `chromeUtilityPssKb` | {'int': 3722} |
| `desktopPssKb` | {'int': 3722} |
| `hostPssKb` | {'int': 3722} |
| `initMode` | {'str': 3722} |
| `kind` | {'str': 3722} |
| `memAvailableKb` | {'int': 3722} |
| `memTotalKb` | {'int': 3722} |
| `memoryTuning` | {'bool': 3722} |
| `otherPssKb` | {'int': 3722} |
| `processes` | {'int': 3722} |
| `pssFallbackProcesses` | {'int': 3722} |
| `pssShmemKb` | {'int': 3722} |
| `shmemKb` | {'int': 3722} |
| `systemdProcesses` | {'int': 3722} |
| `systemdPssKb` | {'int': 3722} |
| `tmpfsDevShmKb` | {'int': 3722} |
| `tmpfsOtherKb` | {'int': 3722} |
| `tmpfsRunKb` | {'int': 3722} |
| `tmpfsRunUserKb` | {'int': 3722} |
| `tmpfsTailnetKb` | {'int': 3722} |
| `tmpfsTotalUsedKb` | {'int': 3722} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3722} |
| `boundedLogPssKb` | {'int': 3722} |
| `boxNodeOtherPssKb` | {'int': 3722} |
| `boxSystemPssKb` | {'int': 3722} |
| `cookiePersistPssKb` | {'int': 3722} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3722} |
| `desktopOtherPssKb` | {'int': 3722} |
| `egressTunnelPssKb` | {'int': 3722} |
| `execDaemonPrimaryPssKb` | {'int': 3722} |
| `execDaemonWindowProcesses` | {'int': 3722} |
| `execDaemonWindowPssKb` | {'int': 3722} |
| `exitWatchPssKb` | {'int': 3722} |
| `kind` | {'str': 3722} |
| `memoryTuning` | {'bool': 3722} |
| `memoryWatchPssKb` | {'int': 3722} |
| `picomPssKb` | {'int': 3722} |
| `playwrightServerPssKb` | {'int': 3722} |
| `playwrightWorkerPssKb` | {'int': 3722} |
| `sandHostPssKb` | {'int': 3722} |
| `sessionSyncPssKb` | {'int': 3722} |
| `storeFusePssKb` | {'int': 3722} |
| `supervisorPssKb` | {'int': 3722} |
| `systemdJournaldPssKb` | {'int': 3722} |
| `systemdOtherPssKb` | {'int': 3722} |
| `trustAnchorsPssKb` | {'int': 3722} |
| `uaGovernorPssKb` | {'int': 3722} |
| `unrecognizedNodeProcesses` | {'int': 3722} |
| `unrecognizedNodePssKb` | {'int': 3722} |
| `unrecognizedOtherPssKb` | {'int': 3722} |
| `webBotAuthPssKb` | {'int': 3722} |
| `websockifyPssKb` | {'int': 3722} |
| `windowRouterPssKb` | {'int': 3722} |
| `x11vncPssKb` | {'int': 3722} |
| `xfcePanelPssKb` | {'int': 3722} |
| `xfwm4PssKb` | {'int': 3722} |
| `xvfbPssKb` | {'int': 3722} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 781} |
| `kind` | {'str': 781} |
| `source` | {'str': 781} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3722 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

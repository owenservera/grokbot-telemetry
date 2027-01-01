# sandbox_telemetry_parse — 2027-01-01 12:41:54 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6188909 lines=8844
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3992 |
| `process_role_sample` | 3992 |
| `store_fuse_start` | 848 |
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
| `chromeBrowserPssKb` | {'int': 3992} |
| `chromeGpuPssKb` | {'int': 3992} |
| `chromeOtherPssKb` | {'int': 3992} |
| `chromeProcesses` | {'int': 3992} |
| `chromeProfiles` | {'int': 3992} |
| `chromeRendererMaxPssKb` | {'int': 3992} |
| `chromeRendererPssKb` | {'int': 3992} |
| `chromeRenderers` | {'int': 3992} |
| `chromeTabs` | {'int': 3992} |
| `chromeTabsProbedProfiles` | {'int': 3992} |
| `chromeUtilityPssKb` | {'int': 3992} |
| `desktopPssKb` | {'int': 3992} |
| `hostPssKb` | {'int': 3992} |
| `initMode` | {'str': 3992} |
| `kind` | {'str': 3992} |
| `memAvailableKb` | {'int': 3992} |
| `memTotalKb` | {'int': 3992} |
| `memoryTuning` | {'bool': 3992} |
| `otherPssKb` | {'int': 3992} |
| `processes` | {'int': 3992} |
| `pssFallbackProcesses` | {'int': 3992} |
| `pssShmemKb` | {'int': 3992} |
| `shmemKb` | {'int': 3992} |
| `systemdProcesses` | {'int': 3992} |
| `systemdPssKb` | {'int': 3992} |
| `tmpfsDevShmKb` | {'int': 3992} |
| `tmpfsOtherKb` | {'int': 3992} |
| `tmpfsRunKb` | {'int': 3992} |
| `tmpfsRunUserKb` | {'int': 3992} |
| `tmpfsTailnetKb` | {'int': 3992} |
| `tmpfsTotalUsedKb` | {'int': 3992} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3992} |
| `boundedLogPssKb` | {'int': 3992} |
| `boxNodeOtherPssKb` | {'int': 3992} |
| `boxSystemPssKb` | {'int': 3992} |
| `cookiePersistPssKb` | {'int': 3992} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3992} |
| `desktopOtherPssKb` | {'int': 3992} |
| `egressTunnelPssKb` | {'int': 3992} |
| `execDaemonPrimaryPssKb` | {'int': 3992} |
| `execDaemonWindowProcesses` | {'int': 3992} |
| `execDaemonWindowPssKb` | {'int': 3992} |
| `exitWatchPssKb` | {'int': 3992} |
| `kind` | {'str': 3992} |
| `memoryTuning` | {'bool': 3992} |
| `memoryWatchPssKb` | {'int': 3992} |
| `picomPssKb` | {'int': 3992} |
| `playwrightServerPssKb` | {'int': 3992} |
| `playwrightWorkerPssKb` | {'int': 3992} |
| `sandHostPssKb` | {'int': 3992} |
| `sessionSyncPssKb` | {'int': 3992} |
| `storeFusePssKb` | {'int': 3992} |
| `supervisorPssKb` | {'int': 3992} |
| `systemdJournaldPssKb` | {'int': 3992} |
| `systemdOtherPssKb` | {'int': 3992} |
| `trustAnchorsPssKb` | {'int': 3992} |
| `uaGovernorPssKb` | {'int': 3992} |
| `unrecognizedNodeProcesses` | {'int': 3992} |
| `unrecognizedNodePssKb` | {'int': 3992} |
| `unrecognizedOtherPssKb` | {'int': 3992} |
| `webBotAuthPssKb` | {'int': 3992} |
| `websockifyPssKb` | {'int': 3992} |
| `windowRouterPssKb` | {'int': 3992} |
| `x11vncPssKb` | {'int': 3992} |
| `xfcePanelPssKb` | {'int': 3992} |
| `xfwm4PssKb` | {'int': 3992} |
| `xvfbPssKb` | {'int': 3992} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 848} |
| `kind` | {'str': 848} |
| `source` | {'str': 848} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3992 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

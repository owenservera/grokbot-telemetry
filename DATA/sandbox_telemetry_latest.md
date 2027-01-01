# sandbox_telemetry_parse — 2027-01-01 15:57:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6404244 lines=9150
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 4131 |
| `process_role_sample` | 4131 |
| `store_fuse_start` | 876 |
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
| `chromeBrowserPssKb` | {'int': 4131} |
| `chromeGpuPssKb` | {'int': 4131} |
| `chromeOtherPssKb` | {'int': 4131} |
| `chromeProcesses` | {'int': 4131} |
| `chromeProfiles` | {'int': 4131} |
| `chromeRendererMaxPssKb` | {'int': 4131} |
| `chromeRendererPssKb` | {'int': 4131} |
| `chromeRenderers` | {'int': 4131} |
| `chromeTabs` | {'int': 4131} |
| `chromeTabsProbedProfiles` | {'int': 4131} |
| `chromeUtilityPssKb` | {'int': 4131} |
| `desktopPssKb` | {'int': 4131} |
| `hostPssKb` | {'int': 4131} |
| `initMode` | {'str': 4131} |
| `kind` | {'str': 4131} |
| `memAvailableKb` | {'int': 4131} |
| `memTotalKb` | {'int': 4131} |
| `memoryTuning` | {'bool': 4131} |
| `otherPssKb` | {'int': 4131} |
| `processes` | {'int': 4131} |
| `pssFallbackProcesses` | {'int': 4131} |
| `pssShmemKb` | {'int': 4131} |
| `shmemKb` | {'int': 4131} |
| `systemdProcesses` | {'int': 4131} |
| `systemdPssKb` | {'int': 4131} |
| `tmpfsDevShmKb` | {'int': 4131} |
| `tmpfsOtherKb` | {'int': 4131} |
| `tmpfsRunKb` | {'int': 4131} |
| `tmpfsRunUserKb` | {'int': 4131} |
| `tmpfsTailnetKb` | {'int': 4131} |
| `tmpfsTotalUsedKb` | {'int': 4131} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 4131} |
| `boundedLogPssKb` | {'int': 4131} |
| `boxNodeOtherPssKb` | {'int': 4131} |
| `boxSystemPssKb` | {'int': 4131} |
| `cookiePersistPssKb` | {'int': 4131} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 4131} |
| `desktopOtherPssKb` | {'int': 4131} |
| `egressTunnelPssKb` | {'int': 4131} |
| `execDaemonPrimaryPssKb` | {'int': 4131} |
| `execDaemonWindowProcesses` | {'int': 4131} |
| `execDaemonWindowPssKb` | {'int': 4131} |
| `exitWatchPssKb` | {'int': 4131} |
| `kind` | {'str': 4131} |
| `memoryTuning` | {'bool': 4131} |
| `memoryWatchPssKb` | {'int': 4131} |
| `picomPssKb` | {'int': 4131} |
| `playwrightServerPssKb` | {'int': 4131} |
| `playwrightWorkerPssKb` | {'int': 4131} |
| `sandHostPssKb` | {'int': 4131} |
| `sessionSyncPssKb` | {'int': 4131} |
| `storeFusePssKb` | {'int': 4131} |
| `supervisorPssKb` | {'int': 4131} |
| `systemdJournaldPssKb` | {'int': 4131} |
| `systemdOtherPssKb` | {'int': 4131} |
| `trustAnchorsPssKb` | {'int': 4131} |
| `uaGovernorPssKb` | {'int': 4131} |
| `unrecognizedNodeProcesses` | {'int': 4131} |
| `unrecognizedNodePssKb` | {'int': 4131} |
| `unrecognizedOtherPssKb` | {'int': 4131} |
| `webBotAuthPssKb` | {'int': 4131} |
| `websockifyPssKb` | {'int': 4131} |
| `windowRouterPssKb` | {'int': 4131} |
| `x11vncPssKb` | {'int': 4131} |
| `xfcePanelPssKb` | {'int': 4131} |
| `xfwm4PssKb` | {'int': 4131} |
| `xvfbPssKb` | {'int': 4131} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 876} |
| `kind` | {'str': 876} |
| `source` | {'str': 876} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=4131 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

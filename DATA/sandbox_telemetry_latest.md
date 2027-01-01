# sandbox_telemetry_parse — 2027-01-01 11:38:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=6132882 lines=8761
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3956 |
| `process_role_sample` | 3956 |
| `store_fuse_start` | 837 |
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
| `chromeBrowserPssKb` | {'int': 3956} |
| `chromeGpuPssKb` | {'int': 3956} |
| `chromeOtherPssKb` | {'int': 3956} |
| `chromeProcesses` | {'int': 3956} |
| `chromeProfiles` | {'int': 3956} |
| `chromeRendererMaxPssKb` | {'int': 3956} |
| `chromeRendererPssKb` | {'int': 3956} |
| `chromeRenderers` | {'int': 3956} |
| `chromeTabs` | {'int': 3956} |
| `chromeTabsProbedProfiles` | {'int': 3956} |
| `chromeUtilityPssKb` | {'int': 3956} |
| `desktopPssKb` | {'int': 3956} |
| `hostPssKb` | {'int': 3956} |
| `initMode` | {'str': 3956} |
| `kind` | {'str': 3956} |
| `memAvailableKb` | {'int': 3956} |
| `memTotalKb` | {'int': 3956} |
| `memoryTuning` | {'bool': 3956} |
| `otherPssKb` | {'int': 3956} |
| `processes` | {'int': 3956} |
| `pssFallbackProcesses` | {'int': 3956} |
| `pssShmemKb` | {'int': 3956} |
| `shmemKb` | {'int': 3956} |
| `systemdProcesses` | {'int': 3956} |
| `systemdPssKb` | {'int': 3956} |
| `tmpfsDevShmKb` | {'int': 3956} |
| `tmpfsOtherKb` | {'int': 3956} |
| `tmpfsRunKb` | {'int': 3956} |
| `tmpfsRunUserKb` | {'int': 3956} |
| `tmpfsTailnetKb` | {'int': 3956} |
| `tmpfsTotalUsedKb` | {'int': 3956} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3956} |
| `boundedLogPssKb` | {'int': 3956} |
| `boxNodeOtherPssKb` | {'int': 3956} |
| `boxSystemPssKb` | {'int': 3956} |
| `cookiePersistPssKb` | {'int': 3956} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3956} |
| `desktopOtherPssKb` | {'int': 3956} |
| `egressTunnelPssKb` | {'int': 3956} |
| `execDaemonPrimaryPssKb` | {'int': 3956} |
| `execDaemonWindowProcesses` | {'int': 3956} |
| `execDaemonWindowPssKb` | {'int': 3956} |
| `exitWatchPssKb` | {'int': 3956} |
| `kind` | {'str': 3956} |
| `memoryTuning` | {'bool': 3956} |
| `memoryWatchPssKb` | {'int': 3956} |
| `picomPssKb` | {'int': 3956} |
| `playwrightServerPssKb` | {'int': 3956} |
| `playwrightWorkerPssKb` | {'int': 3956} |
| `sandHostPssKb` | {'int': 3956} |
| `sessionSyncPssKb` | {'int': 3956} |
| `storeFusePssKb` | {'int': 3956} |
| `supervisorPssKb` | {'int': 3956} |
| `systemdJournaldPssKb` | {'int': 3956} |
| `systemdOtherPssKb` | {'int': 3956} |
| `trustAnchorsPssKb` | {'int': 3956} |
| `uaGovernorPssKb` | {'int': 3956} |
| `unrecognizedNodeProcesses` | {'int': 3956} |
| `unrecognizedNodePssKb` | {'int': 3956} |
| `unrecognizedOtherPssKb` | {'int': 3956} |
| `webBotAuthPssKb` | {'int': 3956} |
| `websockifyPssKb` | {'int': 3956} |
| `windowRouterPssKb` | {'int': 3956} |
| `x11vncPssKb` | {'int': 3956} |
| `xfcePanelPssKb` | {'int': 3956} |
| `xfwm4PssKb` | {'int': 3956} |
| `xvfbPssKb` | {'int': 3956} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 837} |
| `kind` | {'str': 837} |
| `source` | {'str': 837} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3956 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

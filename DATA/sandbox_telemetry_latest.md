# sandbox_telemetry_parse — 2026-12-29 14:57:08 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1635489 lines=2336
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1055 |
| `process_role_sample` | 1055 |
| `store_fuse_start` | 218 |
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
| `chromeBrowserPssKb` | {'int': 1055} |
| `chromeGpuPssKb` | {'int': 1055} |
| `chromeOtherPssKb` | {'int': 1055} |
| `chromeProcesses` | {'int': 1055} |
| `chromeProfiles` | {'int': 1055} |
| `chromeRendererMaxPssKb` | {'int': 1055} |
| `chromeRendererPssKb` | {'int': 1055} |
| `chromeRenderers` | {'int': 1055} |
| `chromeTabs` | {'int': 1055} |
| `chromeTabsProbedProfiles` | {'int': 1055} |
| `chromeUtilityPssKb` | {'int': 1055} |
| `desktopPssKb` | {'int': 1055} |
| `hostPssKb` | {'int': 1055} |
| `initMode` | {'str': 1055} |
| `kind` | {'str': 1055} |
| `memAvailableKb` | {'int': 1055} |
| `memTotalKb` | {'int': 1055} |
| `memoryTuning` | {'bool': 1055} |
| `otherPssKb` | {'int': 1055} |
| `processes` | {'int': 1055} |
| `pssFallbackProcesses` | {'int': 1055} |
| `pssShmemKb` | {'int': 1055} |
| `shmemKb` | {'int': 1055} |
| `systemdProcesses` | {'int': 1055} |
| `systemdPssKb` | {'int': 1055} |
| `tmpfsDevShmKb` | {'int': 1055} |
| `tmpfsOtherKb` | {'int': 1055} |
| `tmpfsRunKb` | {'int': 1055} |
| `tmpfsRunUserKb` | {'int': 1055} |
| `tmpfsTailnetKb` | {'int': 1055} |
| `tmpfsTotalUsedKb` | {'int': 1055} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1055} |
| `boundedLogPssKb` | {'int': 1055} |
| `boxNodeOtherPssKb` | {'int': 1055} |
| `boxSystemPssKb` | {'int': 1055} |
| `cookiePersistPssKb` | {'int': 1055} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1055} |
| `desktopOtherPssKb` | {'int': 1055} |
| `egressTunnelPssKb` | {'int': 1055} |
| `execDaemonPrimaryPssKb` | {'int': 1055} |
| `execDaemonWindowProcesses` | {'int': 1055} |
| `execDaemonWindowPssKb` | {'int': 1055} |
| `exitWatchPssKb` | {'int': 1055} |
| `kind` | {'str': 1055} |
| `memoryTuning` | {'bool': 1055} |
| `memoryWatchPssKb` | {'int': 1055} |
| `picomPssKb` | {'int': 1055} |
| `playwrightServerPssKb` | {'int': 1055} |
| `playwrightWorkerPssKb` | {'int': 1055} |
| `sandHostPssKb` | {'int': 1055} |
| `sessionSyncPssKb` | {'int': 1055} |
| `storeFusePssKb` | {'int': 1055} |
| `supervisorPssKb` | {'int': 1055} |
| `systemdJournaldPssKb` | {'int': 1055} |
| `systemdOtherPssKb` | {'int': 1055} |
| `trustAnchorsPssKb` | {'int': 1055} |
| `uaGovernorPssKb` | {'int': 1055} |
| `unrecognizedNodeProcesses` | {'int': 1055} |
| `unrecognizedNodePssKb` | {'int': 1055} |
| `unrecognizedOtherPssKb` | {'int': 1055} |
| `webBotAuthPssKb` | {'int': 1055} |
| `websockifyPssKb` | {'int': 1055} |
| `windowRouterPssKb` | {'int': 1055} |
| `x11vncPssKb` | {'int': 1055} |
| `xfcePanelPssKb` | {'int': 1055} |
| `xfwm4PssKb` | {'int': 1055} |
| `xvfbPssKb` | {'int': 1055} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 218} |
| `kind` | {'str': 218} |
| `source` | {'str': 218} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1055 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

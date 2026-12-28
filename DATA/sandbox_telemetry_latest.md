# sandbox_telemetry_parse — 2026-12-28 23:17:32 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=612697 lines=879
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 395 |
| `process_role_sample` | 395 |
| `store_fuse_start` | 81 |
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
| `chromeBrowserPssKb` | {'int': 395} |
| `chromeGpuPssKb` | {'int': 395} |
| `chromeOtherPssKb` | {'int': 395} |
| `chromeProcesses` | {'int': 395} |
| `chromeProfiles` | {'int': 395} |
| `chromeRendererMaxPssKb` | {'int': 395} |
| `chromeRendererPssKb` | {'int': 395} |
| `chromeRenderers` | {'int': 395} |
| `chromeTabs` | {'int': 395} |
| `chromeTabsProbedProfiles` | {'int': 395} |
| `chromeUtilityPssKb` | {'int': 395} |
| `desktopPssKb` | {'int': 395} |
| `hostPssKb` | {'int': 395} |
| `initMode` | {'str': 395} |
| `kind` | {'str': 395} |
| `memAvailableKb` | {'int': 395} |
| `memTotalKb` | {'int': 395} |
| `memoryTuning` | {'bool': 395} |
| `otherPssKb` | {'int': 395} |
| `processes` | {'int': 395} |
| `pssFallbackProcesses` | {'int': 395} |
| `pssShmemKb` | {'int': 395} |
| `shmemKb` | {'int': 395} |
| `systemdProcesses` | {'int': 395} |
| `systemdPssKb` | {'int': 395} |
| `tmpfsDevShmKb` | {'int': 395} |
| `tmpfsOtherKb` | {'int': 395} |
| `tmpfsRunKb` | {'int': 395} |
| `tmpfsRunUserKb` | {'int': 395} |
| `tmpfsTailnetKb` | {'int': 395} |
| `tmpfsTotalUsedKb` | {'int': 395} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 395} |
| `boundedLogPssKb` | {'int': 395} |
| `boxNodeOtherPssKb` | {'int': 395} |
| `boxSystemPssKb` | {'int': 395} |
| `cookiePersistPssKb` | {'int': 395} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 395} |
| `desktopOtherPssKb` | {'int': 395} |
| `egressTunnelPssKb` | {'int': 395} |
| `execDaemonPrimaryPssKb` | {'int': 395} |
| `execDaemonWindowProcesses` | {'int': 395} |
| `execDaemonWindowPssKb` | {'int': 395} |
| `exitWatchPssKb` | {'int': 395} |
| `kind` | {'str': 395} |
| `memoryTuning` | {'bool': 395} |
| `memoryWatchPssKb` | {'int': 395} |
| `picomPssKb` | {'int': 395} |
| `playwrightServerPssKb` | {'int': 395} |
| `playwrightWorkerPssKb` | {'int': 395} |
| `sandHostPssKb` | {'int': 395} |
| `sessionSyncPssKb` | {'int': 395} |
| `storeFusePssKb` | {'int': 395} |
| `supervisorPssKb` | {'int': 395} |
| `systemdJournaldPssKb` | {'int': 395} |
| `systemdOtherPssKb` | {'int': 395} |
| `trustAnchorsPssKb` | {'int': 395} |
| `uaGovernorPssKb` | {'int': 395} |
| `unrecognizedNodeProcesses` | {'int': 395} |
| `unrecognizedNodePssKb` | {'int': 395} |
| `unrecognizedOtherPssKb` | {'int': 395} |
| `webBotAuthPssKb` | {'int': 395} |
| `websockifyPssKb` | {'int': 395} |
| `windowRouterPssKb` | {'int': 395} |
| `x11vncPssKb` | {'int': 395} |
| `xfcePanelPssKb` | {'int': 395} |
| `xfwm4PssKb` | {'int': 395} |
| `xvfbPssKb` | {'int': 395} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 81} |
| `kind` | {'str': 81} |
| `source` | {'str': 81} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=395 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

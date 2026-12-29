# sandbox_telemetry_parse — 2026-12-29 19:37:50 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1963195 lines=2793
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1267 |
| `process_role_sample` | 1267 |
| `store_fuse_start` | 251 |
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
| `chromeBrowserPssKb` | {'int': 1267} |
| `chromeGpuPssKb` | {'int': 1267} |
| `chromeOtherPssKb` | {'int': 1267} |
| `chromeProcesses` | {'int': 1267} |
| `chromeProfiles` | {'int': 1267} |
| `chromeRendererMaxPssKb` | {'int': 1267} |
| `chromeRendererPssKb` | {'int': 1267} |
| `chromeRenderers` | {'int': 1267} |
| `chromeTabs` | {'int': 1267} |
| `chromeTabsProbedProfiles` | {'int': 1267} |
| `chromeUtilityPssKb` | {'int': 1267} |
| `desktopPssKb` | {'int': 1267} |
| `hostPssKb` | {'int': 1267} |
| `initMode` | {'str': 1267} |
| `kind` | {'str': 1267} |
| `memAvailableKb` | {'int': 1267} |
| `memTotalKb` | {'int': 1267} |
| `memoryTuning` | {'bool': 1267} |
| `otherPssKb` | {'int': 1267} |
| `processes` | {'int': 1267} |
| `pssFallbackProcesses` | {'int': 1267} |
| `pssShmemKb` | {'int': 1267} |
| `shmemKb` | {'int': 1267} |
| `systemdProcesses` | {'int': 1267} |
| `systemdPssKb` | {'int': 1267} |
| `tmpfsDevShmKb` | {'int': 1267} |
| `tmpfsOtherKb` | {'int': 1267} |
| `tmpfsRunKb` | {'int': 1267} |
| `tmpfsRunUserKb` | {'int': 1267} |
| `tmpfsTailnetKb` | {'int': 1267} |
| `tmpfsTotalUsedKb` | {'int': 1267} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1267} |
| `boundedLogPssKb` | {'int': 1267} |
| `boxNodeOtherPssKb` | {'int': 1267} |
| `boxSystemPssKb` | {'int': 1267} |
| `cookiePersistPssKb` | {'int': 1267} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1267} |
| `desktopOtherPssKb` | {'int': 1267} |
| `egressTunnelPssKb` | {'int': 1267} |
| `execDaemonPrimaryPssKb` | {'int': 1267} |
| `execDaemonWindowProcesses` | {'int': 1267} |
| `execDaemonWindowPssKb` | {'int': 1267} |
| `exitWatchPssKb` | {'int': 1267} |
| `kind` | {'str': 1267} |
| `memoryTuning` | {'bool': 1267} |
| `memoryWatchPssKb` | {'int': 1267} |
| `picomPssKb` | {'int': 1267} |
| `playwrightServerPssKb` | {'int': 1267} |
| `playwrightWorkerPssKb` | {'int': 1267} |
| `sandHostPssKb` | {'int': 1267} |
| `sessionSyncPssKb` | {'int': 1267} |
| `storeFusePssKb` | {'int': 1267} |
| `supervisorPssKb` | {'int': 1267} |
| `systemdJournaldPssKb` | {'int': 1267} |
| `systemdOtherPssKb` | {'int': 1267} |
| `trustAnchorsPssKb` | {'int': 1267} |
| `uaGovernorPssKb` | {'int': 1267} |
| `unrecognizedNodeProcesses` | {'int': 1267} |
| `unrecognizedNodePssKb` | {'int': 1267} |
| `unrecognizedOtherPssKb` | {'int': 1267} |
| `webBotAuthPssKb` | {'int': 1267} |
| `websockifyPssKb` | {'int': 1267} |
| `windowRouterPssKb` | {'int': 1267} |
| `x11vncPssKb` | {'int': 1267} |
| `xfcePanelPssKb` | {'int': 1267} |
| `xfwm4PssKb` | {'int': 1267} |
| `xvfbPssKb` | {'int': 1267} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 251} |
| `kind` | {'str': 251} |
| `source` | {'str': 251} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1267 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-30 16:37:10 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3363327 lines=4776
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2171 |
| `process_role_sample` | 2171 |
| `store_fuse_start` | 426 |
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
| `chromeBrowserPssKb` | {'int': 2171} |
| `chromeGpuPssKb` | {'int': 2171} |
| `chromeOtherPssKb` | {'int': 2171} |
| `chromeProcesses` | {'int': 2171} |
| `chromeProfiles` | {'int': 2171} |
| `chromeRendererMaxPssKb` | {'int': 2171} |
| `chromeRendererPssKb` | {'int': 2171} |
| `chromeRenderers` | {'int': 2171} |
| `chromeTabs` | {'int': 2171} |
| `chromeTabsProbedProfiles` | {'int': 2171} |
| `chromeUtilityPssKb` | {'int': 2171} |
| `desktopPssKb` | {'int': 2171} |
| `hostPssKb` | {'int': 2171} |
| `initMode` | {'str': 2171} |
| `kind` | {'str': 2171} |
| `memAvailableKb` | {'int': 2171} |
| `memTotalKb` | {'int': 2171} |
| `memoryTuning` | {'bool': 2171} |
| `otherPssKb` | {'int': 2171} |
| `processes` | {'int': 2171} |
| `pssFallbackProcesses` | {'int': 2171} |
| `pssShmemKb` | {'int': 2171} |
| `shmemKb` | {'int': 2171} |
| `systemdProcesses` | {'int': 2171} |
| `systemdPssKb` | {'int': 2171} |
| `tmpfsDevShmKb` | {'int': 2171} |
| `tmpfsOtherKb` | {'int': 2171} |
| `tmpfsRunKb` | {'int': 2171} |
| `tmpfsRunUserKb` | {'int': 2171} |
| `tmpfsTailnetKb` | {'int': 2171} |
| `tmpfsTotalUsedKb` | {'int': 2171} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2171} |
| `boundedLogPssKb` | {'int': 2171} |
| `boxNodeOtherPssKb` | {'int': 2171} |
| `boxSystemPssKb` | {'int': 2171} |
| `cookiePersistPssKb` | {'int': 2171} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2171} |
| `desktopOtherPssKb` | {'int': 2171} |
| `egressTunnelPssKb` | {'int': 2171} |
| `execDaemonPrimaryPssKb` | {'int': 2171} |
| `execDaemonWindowProcesses` | {'int': 2171} |
| `execDaemonWindowPssKb` | {'int': 2171} |
| `exitWatchPssKb` | {'int': 2171} |
| `kind` | {'str': 2171} |
| `memoryTuning` | {'bool': 2171} |
| `memoryWatchPssKb` | {'int': 2171} |
| `picomPssKb` | {'int': 2171} |
| `playwrightServerPssKb` | {'int': 2171} |
| `playwrightWorkerPssKb` | {'int': 2171} |
| `sandHostPssKb` | {'int': 2171} |
| `sessionSyncPssKb` | {'int': 2171} |
| `storeFusePssKb` | {'int': 2171} |
| `supervisorPssKb` | {'int': 2171} |
| `systemdJournaldPssKb` | {'int': 2171} |
| `systemdOtherPssKb` | {'int': 2171} |
| `trustAnchorsPssKb` | {'int': 2171} |
| `uaGovernorPssKb` | {'int': 2171} |
| `unrecognizedNodeProcesses` | {'int': 2171} |
| `unrecognizedNodePssKb` | {'int': 2171} |
| `unrecognizedOtherPssKb` | {'int': 2171} |
| `webBotAuthPssKb` | {'int': 2171} |
| `websockifyPssKb` | {'int': 2171} |
| `windowRouterPssKb` | {'int': 2171} |
| `x11vncPssKb` | {'int': 2171} |
| `xfcePanelPssKb` | {'int': 2171} |
| `xfwm4PssKb` | {'int': 2171} |
| `xvfbPssKb` | {'int': 2171} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 426} |
| `kind` | {'str': 426} |
| `source` | {'str': 426} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2171 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

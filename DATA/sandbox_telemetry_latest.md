# sandbox_telemetry_parse — 2026-12-29 15:18:27 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1660234 lines=2371
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1071 |
| `process_role_sample` | 1071 |
| `store_fuse_start` | 221 |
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
| `chromeBrowserPssKb` | {'int': 1071} |
| `chromeGpuPssKb` | {'int': 1071} |
| `chromeOtherPssKb` | {'int': 1071} |
| `chromeProcesses` | {'int': 1071} |
| `chromeProfiles` | {'int': 1071} |
| `chromeRendererMaxPssKb` | {'int': 1071} |
| `chromeRendererPssKb` | {'int': 1071} |
| `chromeRenderers` | {'int': 1071} |
| `chromeTabs` | {'int': 1071} |
| `chromeTabsProbedProfiles` | {'int': 1071} |
| `chromeUtilityPssKb` | {'int': 1071} |
| `desktopPssKb` | {'int': 1071} |
| `hostPssKb` | {'int': 1071} |
| `initMode` | {'str': 1071} |
| `kind` | {'str': 1071} |
| `memAvailableKb` | {'int': 1071} |
| `memTotalKb` | {'int': 1071} |
| `memoryTuning` | {'bool': 1071} |
| `otherPssKb` | {'int': 1071} |
| `processes` | {'int': 1071} |
| `pssFallbackProcesses` | {'int': 1071} |
| `pssShmemKb` | {'int': 1071} |
| `shmemKb` | {'int': 1071} |
| `systemdProcesses` | {'int': 1071} |
| `systemdPssKb` | {'int': 1071} |
| `tmpfsDevShmKb` | {'int': 1071} |
| `tmpfsOtherKb` | {'int': 1071} |
| `tmpfsRunKb` | {'int': 1071} |
| `tmpfsRunUserKb` | {'int': 1071} |
| `tmpfsTailnetKb` | {'int': 1071} |
| `tmpfsTotalUsedKb` | {'int': 1071} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1071} |
| `boundedLogPssKb` | {'int': 1071} |
| `boxNodeOtherPssKb` | {'int': 1071} |
| `boxSystemPssKb` | {'int': 1071} |
| `cookiePersistPssKb` | {'int': 1071} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1071} |
| `desktopOtherPssKb` | {'int': 1071} |
| `egressTunnelPssKb` | {'int': 1071} |
| `execDaemonPrimaryPssKb` | {'int': 1071} |
| `execDaemonWindowProcesses` | {'int': 1071} |
| `execDaemonWindowPssKb` | {'int': 1071} |
| `exitWatchPssKb` | {'int': 1071} |
| `kind` | {'str': 1071} |
| `memoryTuning` | {'bool': 1071} |
| `memoryWatchPssKb` | {'int': 1071} |
| `picomPssKb` | {'int': 1071} |
| `playwrightServerPssKb` | {'int': 1071} |
| `playwrightWorkerPssKb` | {'int': 1071} |
| `sandHostPssKb` | {'int': 1071} |
| `sessionSyncPssKb` | {'int': 1071} |
| `storeFusePssKb` | {'int': 1071} |
| `supervisorPssKb` | {'int': 1071} |
| `systemdJournaldPssKb` | {'int': 1071} |
| `systemdOtherPssKb` | {'int': 1071} |
| `trustAnchorsPssKb` | {'int': 1071} |
| `uaGovernorPssKb` | {'int': 1071} |
| `unrecognizedNodeProcesses` | {'int': 1071} |
| `unrecognizedNodePssKb` | {'int': 1071} |
| `unrecognizedOtherPssKb` | {'int': 1071} |
| `webBotAuthPssKb` | {'int': 1071} |
| `websockifyPssKb` | {'int': 1071} |
| `windowRouterPssKb` | {'int': 1071} |
| `x11vncPssKb` | {'int': 1071} |
| `xfcePanelPssKb` | {'int': 1071} |
| `xfwm4PssKb` | {'int': 1071} |
| `xvfbPssKb` | {'int': 1071} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 221} |
| `kind` | {'str': 221} |
| `source` | {'str': 221} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1071 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

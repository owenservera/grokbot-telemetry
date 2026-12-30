# sandbox_telemetry_parse — 2026-12-30 18:36:07 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=3488886 lines=4956
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2252 |
| `process_role_sample` | 2252 |
| `store_fuse_start` | 444 |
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
| `chromeBrowserPssKb` | {'int': 2252} |
| `chromeGpuPssKb` | {'int': 2252} |
| `chromeOtherPssKb` | {'int': 2252} |
| `chromeProcesses` | {'int': 2252} |
| `chromeProfiles` | {'int': 2252} |
| `chromeRendererMaxPssKb` | {'int': 2252} |
| `chromeRendererPssKb` | {'int': 2252} |
| `chromeRenderers` | {'int': 2252} |
| `chromeTabs` | {'int': 2252} |
| `chromeTabsProbedProfiles` | {'int': 2252} |
| `chromeUtilityPssKb` | {'int': 2252} |
| `desktopPssKb` | {'int': 2252} |
| `hostPssKb` | {'int': 2252} |
| `initMode` | {'str': 2252} |
| `kind` | {'str': 2252} |
| `memAvailableKb` | {'int': 2252} |
| `memTotalKb` | {'int': 2252} |
| `memoryTuning` | {'bool': 2252} |
| `otherPssKb` | {'int': 2252} |
| `processes` | {'int': 2252} |
| `pssFallbackProcesses` | {'int': 2252} |
| `pssShmemKb` | {'int': 2252} |
| `shmemKb` | {'int': 2252} |
| `systemdProcesses` | {'int': 2252} |
| `systemdPssKb` | {'int': 2252} |
| `tmpfsDevShmKb` | {'int': 2252} |
| `tmpfsOtherKb` | {'int': 2252} |
| `tmpfsRunKb` | {'int': 2252} |
| `tmpfsRunUserKb` | {'int': 2252} |
| `tmpfsTailnetKb` | {'int': 2252} |
| `tmpfsTotalUsedKb` | {'int': 2252} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2252} |
| `boundedLogPssKb` | {'int': 2252} |
| `boxNodeOtherPssKb` | {'int': 2252} |
| `boxSystemPssKb` | {'int': 2252} |
| `cookiePersistPssKb` | {'int': 2252} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2252} |
| `desktopOtherPssKb` | {'int': 2252} |
| `egressTunnelPssKb` | {'int': 2252} |
| `execDaemonPrimaryPssKb` | {'int': 2252} |
| `execDaemonWindowProcesses` | {'int': 2252} |
| `execDaemonWindowPssKb` | {'int': 2252} |
| `exitWatchPssKb` | {'int': 2252} |
| `kind` | {'str': 2252} |
| `memoryTuning` | {'bool': 2252} |
| `memoryWatchPssKb` | {'int': 2252} |
| `picomPssKb` | {'int': 2252} |
| `playwrightServerPssKb` | {'int': 2252} |
| `playwrightWorkerPssKb` | {'int': 2252} |
| `sandHostPssKb` | {'int': 2252} |
| `sessionSyncPssKb` | {'int': 2252} |
| `storeFusePssKb` | {'int': 2252} |
| `supervisorPssKb` | {'int': 2252} |
| `systemdJournaldPssKb` | {'int': 2252} |
| `systemdOtherPssKb` | {'int': 2252} |
| `trustAnchorsPssKb` | {'int': 2252} |
| `uaGovernorPssKb` | {'int': 2252} |
| `unrecognizedNodeProcesses` | {'int': 2252} |
| `unrecognizedNodePssKb` | {'int': 2252} |
| `unrecognizedOtherPssKb` | {'int': 2252} |
| `webBotAuthPssKb` | {'int': 2252} |
| `websockifyPssKb` | {'int': 2252} |
| `windowRouterPssKb` | {'int': 2252} |
| `x11vncPssKb` | {'int': 2252} |
| `xfcePanelPssKb` | {'int': 2252} |
| `xfwm4PssKb` | {'int': 2252} |
| `xvfbPssKb` | {'int': 2252} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 444} |
| `kind` | {'str': 444} |
| `source` | {'str': 444} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2252 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

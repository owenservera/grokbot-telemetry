# sandbox_telemetry_parse — 2026-12-30 00:26:48 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2283808 lines=3247
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1474 |
| `process_role_sample` | 1474 |
| `store_fuse_start` | 291 |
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
| `chromeBrowserPssKb` | {'int': 1474} |
| `chromeGpuPssKb` | {'int': 1474} |
| `chromeOtherPssKb` | {'int': 1474} |
| `chromeProcesses` | {'int': 1474} |
| `chromeProfiles` | {'int': 1474} |
| `chromeRendererMaxPssKb` | {'int': 1474} |
| `chromeRendererPssKb` | {'int': 1474} |
| `chromeRenderers` | {'int': 1474} |
| `chromeTabs` | {'int': 1474} |
| `chromeTabsProbedProfiles` | {'int': 1474} |
| `chromeUtilityPssKb` | {'int': 1474} |
| `desktopPssKb` | {'int': 1474} |
| `hostPssKb` | {'int': 1474} |
| `initMode` | {'str': 1474} |
| `kind` | {'str': 1474} |
| `memAvailableKb` | {'int': 1474} |
| `memTotalKb` | {'int': 1474} |
| `memoryTuning` | {'bool': 1474} |
| `otherPssKb` | {'int': 1474} |
| `processes` | {'int': 1474} |
| `pssFallbackProcesses` | {'int': 1474} |
| `pssShmemKb` | {'int': 1474} |
| `shmemKb` | {'int': 1474} |
| `systemdProcesses` | {'int': 1474} |
| `systemdPssKb` | {'int': 1474} |
| `tmpfsDevShmKb` | {'int': 1474} |
| `tmpfsOtherKb` | {'int': 1474} |
| `tmpfsRunKb` | {'int': 1474} |
| `tmpfsRunUserKb` | {'int': 1474} |
| `tmpfsTailnetKb` | {'int': 1474} |
| `tmpfsTotalUsedKb` | {'int': 1474} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1474} |
| `boundedLogPssKb` | {'int': 1474} |
| `boxNodeOtherPssKb` | {'int': 1474} |
| `boxSystemPssKb` | {'int': 1474} |
| `cookiePersistPssKb` | {'int': 1474} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1474} |
| `desktopOtherPssKb` | {'int': 1474} |
| `egressTunnelPssKb` | {'int': 1474} |
| `execDaemonPrimaryPssKb` | {'int': 1474} |
| `execDaemonWindowProcesses` | {'int': 1474} |
| `execDaemonWindowPssKb` | {'int': 1474} |
| `exitWatchPssKb` | {'int': 1474} |
| `kind` | {'str': 1474} |
| `memoryTuning` | {'bool': 1474} |
| `memoryWatchPssKb` | {'int': 1474} |
| `picomPssKb` | {'int': 1474} |
| `playwrightServerPssKb` | {'int': 1474} |
| `playwrightWorkerPssKb` | {'int': 1474} |
| `sandHostPssKb` | {'int': 1474} |
| `sessionSyncPssKb` | {'int': 1474} |
| `storeFusePssKb` | {'int': 1474} |
| `supervisorPssKb` | {'int': 1474} |
| `systemdJournaldPssKb` | {'int': 1474} |
| `systemdOtherPssKb` | {'int': 1474} |
| `trustAnchorsPssKb` | {'int': 1474} |
| `uaGovernorPssKb` | {'int': 1474} |
| `unrecognizedNodeProcesses` | {'int': 1474} |
| `unrecognizedNodePssKb` | {'int': 1474} |
| `unrecognizedOtherPssKb` | {'int': 1474} |
| `webBotAuthPssKb` | {'int': 1474} |
| `websockifyPssKb` | {'int': 1474} |
| `windowRouterPssKb` | {'int': 1474} |
| `x11vncPssKb` | {'int': 1474} |
| `xfcePanelPssKb` | {'int': 1474} |
| `xfwm4PssKb` | {'int': 1474} |
| `xvfbPssKb` | {'int': 1474} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 291} |
| `kind` | {'str': 291} |
| `source` | {'str': 291} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1474 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

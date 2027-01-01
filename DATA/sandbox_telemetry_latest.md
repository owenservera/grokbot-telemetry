# sandbox_telemetry_parse — 2027-01-01 08:35:56 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=5943419 lines=8486
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3834 |
| `process_role_sample` | 3834 |
| `store_fuse_start` | 806 |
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
| `chromeBrowserPssKb` | {'int': 3834} |
| `chromeGpuPssKb` | {'int': 3834} |
| `chromeOtherPssKb` | {'int': 3834} |
| `chromeProcesses` | {'int': 3834} |
| `chromeProfiles` | {'int': 3834} |
| `chromeRendererMaxPssKb` | {'int': 3834} |
| `chromeRendererPssKb` | {'int': 3834} |
| `chromeRenderers` | {'int': 3834} |
| `chromeTabs` | {'int': 3834} |
| `chromeTabsProbedProfiles` | {'int': 3834} |
| `chromeUtilityPssKb` | {'int': 3834} |
| `desktopPssKb` | {'int': 3834} |
| `hostPssKb` | {'int': 3834} |
| `initMode` | {'str': 3834} |
| `kind` | {'str': 3834} |
| `memAvailableKb` | {'int': 3834} |
| `memTotalKb` | {'int': 3834} |
| `memoryTuning` | {'bool': 3834} |
| `otherPssKb` | {'int': 3834} |
| `processes` | {'int': 3834} |
| `pssFallbackProcesses` | {'int': 3834} |
| `pssShmemKb` | {'int': 3834} |
| `shmemKb` | {'int': 3834} |
| `systemdProcesses` | {'int': 3834} |
| `systemdPssKb` | {'int': 3834} |
| `tmpfsDevShmKb` | {'int': 3834} |
| `tmpfsOtherKb` | {'int': 3834} |
| `tmpfsRunKb` | {'int': 3834} |
| `tmpfsRunUserKb` | {'int': 3834} |
| `tmpfsTailnetKb` | {'int': 3834} |
| `tmpfsTotalUsedKb` | {'int': 3834} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3834} |
| `boundedLogPssKb` | {'int': 3834} |
| `boxNodeOtherPssKb` | {'int': 3834} |
| `boxSystemPssKb` | {'int': 3834} |
| `cookiePersistPssKb` | {'int': 3834} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3834} |
| `desktopOtherPssKb` | {'int': 3834} |
| `egressTunnelPssKb` | {'int': 3834} |
| `execDaemonPrimaryPssKb` | {'int': 3834} |
| `execDaemonWindowProcesses` | {'int': 3834} |
| `execDaemonWindowPssKb` | {'int': 3834} |
| `exitWatchPssKb` | {'int': 3834} |
| `kind` | {'str': 3834} |
| `memoryTuning` | {'bool': 3834} |
| `memoryWatchPssKb` | {'int': 3834} |
| `picomPssKb` | {'int': 3834} |
| `playwrightServerPssKb` | {'int': 3834} |
| `playwrightWorkerPssKb` | {'int': 3834} |
| `sandHostPssKb` | {'int': 3834} |
| `sessionSyncPssKb` | {'int': 3834} |
| `storeFusePssKb` | {'int': 3834} |
| `supervisorPssKb` | {'int': 3834} |
| `systemdJournaldPssKb` | {'int': 3834} |
| `systemdOtherPssKb` | {'int': 3834} |
| `trustAnchorsPssKb` | {'int': 3834} |
| `uaGovernorPssKb` | {'int': 3834} |
| `unrecognizedNodeProcesses` | {'int': 3834} |
| `unrecognizedNodePssKb` | {'int': 3834} |
| `unrecognizedOtherPssKb` | {'int': 3834} |
| `webBotAuthPssKb` | {'int': 3834} |
| `websockifyPssKb` | {'int': 3834} |
| `windowRouterPssKb` | {'int': 3834} |
| `x11vncPssKb` | {'int': 3834} |
| `xfcePanelPssKb` | {'int': 3834} |
| `xfwm4PssKb` | {'int': 3834} |
| `xvfbPssKb` | {'int': 3834} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 806} |
| `kind` | {'str': 806} |
| `source` | {'str': 806} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3834 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

# sandbox_telemetry_parse — 2026-12-31 04:42:44 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4142097 lines=5895
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2673 |
| `process_role_sample` | 2673 |
| `store_fuse_start` | 537 |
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
| `chromeBrowserPssKb` | {'int': 2673} |
| `chromeGpuPssKb` | {'int': 2673} |
| `chromeOtherPssKb` | {'int': 2673} |
| `chromeProcesses` | {'int': 2673} |
| `chromeProfiles` | {'int': 2673} |
| `chromeRendererMaxPssKb` | {'int': 2673} |
| `chromeRendererPssKb` | {'int': 2673} |
| `chromeRenderers` | {'int': 2673} |
| `chromeTabs` | {'int': 2673} |
| `chromeTabsProbedProfiles` | {'int': 2673} |
| `chromeUtilityPssKb` | {'int': 2673} |
| `desktopPssKb` | {'int': 2673} |
| `hostPssKb` | {'int': 2673} |
| `initMode` | {'str': 2673} |
| `kind` | {'str': 2673} |
| `memAvailableKb` | {'int': 2673} |
| `memTotalKb` | {'int': 2673} |
| `memoryTuning` | {'bool': 2673} |
| `otherPssKb` | {'int': 2673} |
| `processes` | {'int': 2673} |
| `pssFallbackProcesses` | {'int': 2673} |
| `pssShmemKb` | {'int': 2673} |
| `shmemKb` | {'int': 2673} |
| `systemdProcesses` | {'int': 2673} |
| `systemdPssKb` | {'int': 2673} |
| `tmpfsDevShmKb` | {'int': 2673} |
| `tmpfsOtherKb` | {'int': 2673} |
| `tmpfsRunKb` | {'int': 2673} |
| `tmpfsRunUserKb` | {'int': 2673} |
| `tmpfsTailnetKb` | {'int': 2673} |
| `tmpfsTotalUsedKb` | {'int': 2673} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2673} |
| `boundedLogPssKb` | {'int': 2673} |
| `boxNodeOtherPssKb` | {'int': 2673} |
| `boxSystemPssKb` | {'int': 2673} |
| `cookiePersistPssKb` | {'int': 2673} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2673} |
| `desktopOtherPssKb` | {'int': 2673} |
| `egressTunnelPssKb` | {'int': 2673} |
| `execDaemonPrimaryPssKb` | {'int': 2673} |
| `execDaemonWindowProcesses` | {'int': 2673} |
| `execDaemonWindowPssKb` | {'int': 2673} |
| `exitWatchPssKb` | {'int': 2673} |
| `kind` | {'str': 2673} |
| `memoryTuning` | {'bool': 2673} |
| `memoryWatchPssKb` | {'int': 2673} |
| `picomPssKb` | {'int': 2673} |
| `playwrightServerPssKb` | {'int': 2673} |
| `playwrightWorkerPssKb` | {'int': 2673} |
| `sandHostPssKb` | {'int': 2673} |
| `sessionSyncPssKb` | {'int': 2673} |
| `storeFusePssKb` | {'int': 2673} |
| `supervisorPssKb` | {'int': 2673} |
| `systemdJournaldPssKb` | {'int': 2673} |
| `systemdOtherPssKb` | {'int': 2673} |
| `trustAnchorsPssKb` | {'int': 2673} |
| `uaGovernorPssKb` | {'int': 2673} |
| `unrecognizedNodeProcesses` | {'int': 2673} |
| `unrecognizedNodePssKb` | {'int': 2673} |
| `unrecognizedOtherPssKb` | {'int': 2673} |
| `webBotAuthPssKb` | {'int': 2673} |
| `websockifyPssKb` | {'int': 2673} |
| `windowRouterPssKb` | {'int': 2673} |
| `x11vncPssKb` | {'int': 2673} |
| `xfcePanelPssKb` | {'int': 2673} |
| `xfwm4PssKb` | {'int': 2673} |
| `xvfbPssKb` | {'int': 2673} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 537} |
| `kind` | {'str': 537} |
| `source` | {'str': 537} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2673 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

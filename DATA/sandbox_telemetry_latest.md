# sandbox_telemetry_parse — 2026-12-31 15:32:53 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4855128 lines=6912
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 3133 |
| `process_role_sample` | 3133 |
| `store_fuse_start` | 634 |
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
| `chromeBrowserPssKb` | {'int': 3133} |
| `chromeGpuPssKb` | {'int': 3133} |
| `chromeOtherPssKb` | {'int': 3133} |
| `chromeProcesses` | {'int': 3133} |
| `chromeProfiles` | {'int': 3133} |
| `chromeRendererMaxPssKb` | {'int': 3133} |
| `chromeRendererPssKb` | {'int': 3133} |
| `chromeRenderers` | {'int': 3133} |
| `chromeTabs` | {'int': 3133} |
| `chromeTabsProbedProfiles` | {'int': 3133} |
| `chromeUtilityPssKb` | {'int': 3133} |
| `desktopPssKb` | {'int': 3133} |
| `hostPssKb` | {'int': 3133} |
| `initMode` | {'str': 3133} |
| `kind` | {'str': 3133} |
| `memAvailableKb` | {'int': 3133} |
| `memTotalKb` | {'int': 3133} |
| `memoryTuning` | {'bool': 3133} |
| `otherPssKb` | {'int': 3133} |
| `processes` | {'int': 3133} |
| `pssFallbackProcesses` | {'int': 3133} |
| `pssShmemKb` | {'int': 3133} |
| `shmemKb` | {'int': 3133} |
| `systemdProcesses` | {'int': 3133} |
| `systemdPssKb` | {'int': 3133} |
| `tmpfsDevShmKb` | {'int': 3133} |
| `tmpfsOtherKb` | {'int': 3133} |
| `tmpfsRunKb` | {'int': 3133} |
| `tmpfsRunUserKb` | {'int': 3133} |
| `tmpfsTailnetKb` | {'int': 3133} |
| `tmpfsTotalUsedKb` | {'int': 3133} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 3133} |
| `boundedLogPssKb` | {'int': 3133} |
| `boxNodeOtherPssKb` | {'int': 3133} |
| `boxSystemPssKb` | {'int': 3133} |
| `cookiePersistPssKb` | {'int': 3133} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 3133} |
| `desktopOtherPssKb` | {'int': 3133} |
| `egressTunnelPssKb` | {'int': 3133} |
| `execDaemonPrimaryPssKb` | {'int': 3133} |
| `execDaemonWindowProcesses` | {'int': 3133} |
| `execDaemonWindowPssKb` | {'int': 3133} |
| `exitWatchPssKb` | {'int': 3133} |
| `kind` | {'str': 3133} |
| `memoryTuning` | {'bool': 3133} |
| `memoryWatchPssKb` | {'int': 3133} |
| `picomPssKb` | {'int': 3133} |
| `playwrightServerPssKb` | {'int': 3133} |
| `playwrightWorkerPssKb` | {'int': 3133} |
| `sandHostPssKb` | {'int': 3133} |
| `sessionSyncPssKb` | {'int': 3133} |
| `storeFusePssKb` | {'int': 3133} |
| `supervisorPssKb` | {'int': 3133} |
| `systemdJournaldPssKb` | {'int': 3133} |
| `systemdOtherPssKb` | {'int': 3133} |
| `trustAnchorsPssKb` | {'int': 3133} |
| `uaGovernorPssKb` | {'int': 3133} |
| `unrecognizedNodeProcesses` | {'int': 3133} |
| `unrecognizedNodePssKb` | {'int': 3133} |
| `unrecognizedOtherPssKb` | {'int': 3133} |
| `webBotAuthPssKb` | {'int': 3133} |
| `websockifyPssKb` | {'int': 3133} |
| `windowRouterPssKb` | {'int': 3133} |
| `x11vncPssKb` | {'int': 3133} |
| `xfcePanelPssKb` | {'int': 3133} |
| `xfwm4PssKb` | {'int': 3133} |
| `xvfbPssKb` | {'int': 3133} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 634} |
| `kind` | {'str': 634} |
| `source` | {'str': 634} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=3133 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

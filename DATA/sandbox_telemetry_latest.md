# sandbox_telemetry_parse — 2026-12-29 05:22:06 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1026518 lines=1466
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 662 |
| `process_role_sample` | 662 |
| `store_fuse_start` | 134 |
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
| `chromeBrowserPssKb` | {'int': 662} |
| `chromeGpuPssKb` | {'int': 662} |
| `chromeOtherPssKb` | {'int': 662} |
| `chromeProcesses` | {'int': 662} |
| `chromeProfiles` | {'int': 662} |
| `chromeRendererMaxPssKb` | {'int': 662} |
| `chromeRendererPssKb` | {'int': 662} |
| `chromeRenderers` | {'int': 662} |
| `chromeTabs` | {'int': 662} |
| `chromeTabsProbedProfiles` | {'int': 662} |
| `chromeUtilityPssKb` | {'int': 662} |
| `desktopPssKb` | {'int': 662} |
| `hostPssKb` | {'int': 662} |
| `initMode` | {'str': 662} |
| `kind` | {'str': 662} |
| `memAvailableKb` | {'int': 662} |
| `memTotalKb` | {'int': 662} |
| `memoryTuning` | {'bool': 662} |
| `otherPssKb` | {'int': 662} |
| `processes` | {'int': 662} |
| `pssFallbackProcesses` | {'int': 662} |
| `pssShmemKb` | {'int': 662} |
| `shmemKb` | {'int': 662} |
| `systemdProcesses` | {'int': 662} |
| `systemdPssKb` | {'int': 662} |
| `tmpfsDevShmKb` | {'int': 662} |
| `tmpfsOtherKb` | {'int': 662} |
| `tmpfsRunKb` | {'int': 662} |
| `tmpfsRunUserKb` | {'int': 662} |
| `tmpfsTailnetKb` | {'int': 662} |
| `tmpfsTotalUsedKb` | {'int': 662} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 662} |
| `boundedLogPssKb` | {'int': 662} |
| `boxNodeOtherPssKb` | {'int': 662} |
| `boxSystemPssKb` | {'int': 662} |
| `cookiePersistPssKb` | {'int': 662} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 662} |
| `desktopOtherPssKb` | {'int': 662} |
| `egressTunnelPssKb` | {'int': 662} |
| `execDaemonPrimaryPssKb` | {'int': 662} |
| `execDaemonWindowProcesses` | {'int': 662} |
| `execDaemonWindowPssKb` | {'int': 662} |
| `exitWatchPssKb` | {'int': 662} |
| `kind` | {'str': 662} |
| `memoryTuning` | {'bool': 662} |
| `memoryWatchPssKb` | {'int': 662} |
| `picomPssKb` | {'int': 662} |
| `playwrightServerPssKb` | {'int': 662} |
| `playwrightWorkerPssKb` | {'int': 662} |
| `sandHostPssKb` | {'int': 662} |
| `sessionSyncPssKb` | {'int': 662} |
| `storeFusePssKb` | {'int': 662} |
| `supervisorPssKb` | {'int': 662} |
| `systemdJournaldPssKb` | {'int': 662} |
| `systemdOtherPssKb` | {'int': 662} |
| `trustAnchorsPssKb` | {'int': 662} |
| `uaGovernorPssKb` | {'int': 662} |
| `unrecognizedNodeProcesses` | {'int': 662} |
| `unrecognizedNodePssKb` | {'int': 662} |
| `unrecognizedOtherPssKb` | {'int': 662} |
| `webBotAuthPssKb` | {'int': 662} |
| `websockifyPssKb` | {'int': 662} |
| `windowRouterPssKb` | {'int': 662} |
| `x11vncPssKb` | {'int': 662} |
| `xfcePanelPssKb` | {'int': 662} |
| `xfwm4PssKb` | {'int': 662} |
| `xvfbPssKb` | {'int': 662} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 134} |
| `kind` | {'str': 134} |
| `source` | {'str': 134} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=662 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

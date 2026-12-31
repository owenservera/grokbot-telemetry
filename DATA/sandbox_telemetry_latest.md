# sandbox_telemetry_parse — 2026-12-31 03:04:19 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4036809 lines=5746
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2605 |
| `process_role_sample` | 2605 |
| `store_fuse_start` | 524 |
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
| `chromeBrowserPssKb` | {'int': 2605} |
| `chromeGpuPssKb` | {'int': 2605} |
| `chromeOtherPssKb` | {'int': 2605} |
| `chromeProcesses` | {'int': 2605} |
| `chromeProfiles` | {'int': 2605} |
| `chromeRendererMaxPssKb` | {'int': 2605} |
| `chromeRendererPssKb` | {'int': 2605} |
| `chromeRenderers` | {'int': 2605} |
| `chromeTabs` | {'int': 2605} |
| `chromeTabsProbedProfiles` | {'int': 2605} |
| `chromeUtilityPssKb` | {'int': 2605} |
| `desktopPssKb` | {'int': 2605} |
| `hostPssKb` | {'int': 2605} |
| `initMode` | {'str': 2605} |
| `kind` | {'str': 2605} |
| `memAvailableKb` | {'int': 2605} |
| `memTotalKb` | {'int': 2605} |
| `memoryTuning` | {'bool': 2605} |
| `otherPssKb` | {'int': 2605} |
| `processes` | {'int': 2605} |
| `pssFallbackProcesses` | {'int': 2605} |
| `pssShmemKb` | {'int': 2605} |
| `shmemKb` | {'int': 2605} |
| `systemdProcesses` | {'int': 2605} |
| `systemdPssKb` | {'int': 2605} |
| `tmpfsDevShmKb` | {'int': 2605} |
| `tmpfsOtherKb` | {'int': 2605} |
| `tmpfsRunKb` | {'int': 2605} |
| `tmpfsRunUserKb` | {'int': 2605} |
| `tmpfsTailnetKb` | {'int': 2605} |
| `tmpfsTotalUsedKb` | {'int': 2605} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2605} |
| `boundedLogPssKb` | {'int': 2605} |
| `boxNodeOtherPssKb` | {'int': 2605} |
| `boxSystemPssKb` | {'int': 2605} |
| `cookiePersistPssKb` | {'int': 2605} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2605} |
| `desktopOtherPssKb` | {'int': 2605} |
| `egressTunnelPssKb` | {'int': 2605} |
| `execDaemonPrimaryPssKb` | {'int': 2605} |
| `execDaemonWindowProcesses` | {'int': 2605} |
| `execDaemonWindowPssKb` | {'int': 2605} |
| `exitWatchPssKb` | {'int': 2605} |
| `kind` | {'str': 2605} |
| `memoryTuning` | {'bool': 2605} |
| `memoryWatchPssKb` | {'int': 2605} |
| `picomPssKb` | {'int': 2605} |
| `playwrightServerPssKb` | {'int': 2605} |
| `playwrightWorkerPssKb` | {'int': 2605} |
| `sandHostPssKb` | {'int': 2605} |
| `sessionSyncPssKb` | {'int': 2605} |
| `storeFusePssKb` | {'int': 2605} |
| `supervisorPssKb` | {'int': 2605} |
| `systemdJournaldPssKb` | {'int': 2605} |
| `systemdOtherPssKb` | {'int': 2605} |
| `trustAnchorsPssKb` | {'int': 2605} |
| `uaGovernorPssKb` | {'int': 2605} |
| `unrecognizedNodeProcesses` | {'int': 2605} |
| `unrecognizedNodePssKb` | {'int': 2605} |
| `unrecognizedOtherPssKb` | {'int': 2605} |
| `webBotAuthPssKb` | {'int': 2605} |
| `websockifyPssKb` | {'int': 2605} |
| `windowRouterPssKb` | {'int': 2605} |
| `x11vncPssKb` | {'int': 2605} |
| `xfcePanelPssKb` | {'int': 2605} |
| `xfwm4PssKb` | {'int': 2605} |
| `xvfbPssKb` | {'int': 2605} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 524} |
| `kind` | {'str': 524} |
| `source` | {'str': 524} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2605 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

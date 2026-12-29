# sandbox_telemetry_parse — 2026-12-29 02:16:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=812709 lines=1162
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 524 |
| `process_role_sample` | 524 |
| `store_fuse_start` | 106 |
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
| `chromeBrowserPssKb` | {'int': 524} |
| `chromeGpuPssKb` | {'int': 524} |
| `chromeOtherPssKb` | {'int': 524} |
| `chromeProcesses` | {'int': 524} |
| `chromeProfiles` | {'int': 524} |
| `chromeRendererMaxPssKb` | {'int': 524} |
| `chromeRendererPssKb` | {'int': 524} |
| `chromeRenderers` | {'int': 524} |
| `chromeTabs` | {'int': 524} |
| `chromeTabsProbedProfiles` | {'int': 524} |
| `chromeUtilityPssKb` | {'int': 524} |
| `desktopPssKb` | {'int': 524} |
| `hostPssKb` | {'int': 524} |
| `initMode` | {'str': 524} |
| `kind` | {'str': 524} |
| `memAvailableKb` | {'int': 524} |
| `memTotalKb` | {'int': 524} |
| `memoryTuning` | {'bool': 524} |
| `otherPssKb` | {'int': 524} |
| `processes` | {'int': 524} |
| `pssFallbackProcesses` | {'int': 524} |
| `pssShmemKb` | {'int': 524} |
| `shmemKb` | {'int': 524} |
| `systemdProcesses` | {'int': 524} |
| `systemdPssKb` | {'int': 524} |
| `tmpfsDevShmKb` | {'int': 524} |
| `tmpfsOtherKb` | {'int': 524} |
| `tmpfsRunKb` | {'int': 524} |
| `tmpfsRunUserKb` | {'int': 524} |
| `tmpfsTailnetKb` | {'int': 524} |
| `tmpfsTotalUsedKb` | {'int': 524} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 524} |
| `boundedLogPssKb` | {'int': 524} |
| `boxNodeOtherPssKb` | {'int': 524} |
| `boxSystemPssKb` | {'int': 524} |
| `cookiePersistPssKb` | {'int': 524} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 524} |
| `desktopOtherPssKb` | {'int': 524} |
| `egressTunnelPssKb` | {'int': 524} |
| `execDaemonPrimaryPssKb` | {'int': 524} |
| `execDaemonWindowProcesses` | {'int': 524} |
| `execDaemonWindowPssKb` | {'int': 524} |
| `exitWatchPssKb` | {'int': 524} |
| `kind` | {'str': 524} |
| `memoryTuning` | {'bool': 524} |
| `memoryWatchPssKb` | {'int': 524} |
| `picomPssKb` | {'int': 524} |
| `playwrightServerPssKb` | {'int': 524} |
| `playwrightWorkerPssKb` | {'int': 524} |
| `sandHostPssKb` | {'int': 524} |
| `sessionSyncPssKb` | {'int': 524} |
| `storeFusePssKb` | {'int': 524} |
| `supervisorPssKb` | {'int': 524} |
| `systemdJournaldPssKb` | {'int': 524} |
| `systemdOtherPssKb` | {'int': 524} |
| `trustAnchorsPssKb` | {'int': 524} |
| `uaGovernorPssKb` | {'int': 524} |
| `unrecognizedNodeProcesses` | {'int': 524} |
| `unrecognizedNodePssKb` | {'int': 524} |
| `unrecognizedOtherPssKb` | {'int': 524} |
| `webBotAuthPssKb` | {'int': 524} |
| `websockifyPssKb` | {'int': 524} |
| `windowRouterPssKb` | {'int': 524} |
| `x11vncPssKb` | {'int': 524} |
| `xfcePanelPssKb` | {'int': 524} |
| `xfwm4PssKb` | {'int': 524} |
| `xvfbPssKb` | {'int': 524} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 106} |
| `kind` | {'str': 106} |
| `source` | {'str': 106} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=524 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

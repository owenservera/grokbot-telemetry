# sandbox_telemetry_parse — 2026-12-29 21:15:35 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2076300 lines=2953
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1340 |
| `process_role_sample` | 1340 |
| `store_fuse_start` | 265 |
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
| `chromeBrowserPssKb` | {'int': 1340} |
| `chromeGpuPssKb` | {'int': 1340} |
| `chromeOtherPssKb` | {'int': 1340} |
| `chromeProcesses` | {'int': 1340} |
| `chromeProfiles` | {'int': 1340} |
| `chromeRendererMaxPssKb` | {'int': 1340} |
| `chromeRendererPssKb` | {'int': 1340} |
| `chromeRenderers` | {'int': 1340} |
| `chromeTabs` | {'int': 1340} |
| `chromeTabsProbedProfiles` | {'int': 1340} |
| `chromeUtilityPssKb` | {'int': 1340} |
| `desktopPssKb` | {'int': 1340} |
| `hostPssKb` | {'int': 1340} |
| `initMode` | {'str': 1340} |
| `kind` | {'str': 1340} |
| `memAvailableKb` | {'int': 1340} |
| `memTotalKb` | {'int': 1340} |
| `memoryTuning` | {'bool': 1340} |
| `otherPssKb` | {'int': 1340} |
| `processes` | {'int': 1340} |
| `pssFallbackProcesses` | {'int': 1340} |
| `pssShmemKb` | {'int': 1340} |
| `shmemKb` | {'int': 1340} |
| `systemdProcesses` | {'int': 1340} |
| `systemdPssKb` | {'int': 1340} |
| `tmpfsDevShmKb` | {'int': 1340} |
| `tmpfsOtherKb` | {'int': 1340} |
| `tmpfsRunKb` | {'int': 1340} |
| `tmpfsRunUserKb` | {'int': 1340} |
| `tmpfsTailnetKb` | {'int': 1340} |
| `tmpfsTotalUsedKb` | {'int': 1340} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1340} |
| `boundedLogPssKb` | {'int': 1340} |
| `boxNodeOtherPssKb` | {'int': 1340} |
| `boxSystemPssKb` | {'int': 1340} |
| `cookiePersistPssKb` | {'int': 1340} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1340} |
| `desktopOtherPssKb` | {'int': 1340} |
| `egressTunnelPssKb` | {'int': 1340} |
| `execDaemonPrimaryPssKb` | {'int': 1340} |
| `execDaemonWindowProcesses` | {'int': 1340} |
| `execDaemonWindowPssKb` | {'int': 1340} |
| `exitWatchPssKb` | {'int': 1340} |
| `kind` | {'str': 1340} |
| `memoryTuning` | {'bool': 1340} |
| `memoryWatchPssKb` | {'int': 1340} |
| `picomPssKb` | {'int': 1340} |
| `playwrightServerPssKb` | {'int': 1340} |
| `playwrightWorkerPssKb` | {'int': 1340} |
| `sandHostPssKb` | {'int': 1340} |
| `sessionSyncPssKb` | {'int': 1340} |
| `storeFusePssKb` | {'int': 1340} |
| `supervisorPssKb` | {'int': 1340} |
| `systemdJournaldPssKb` | {'int': 1340} |
| `systemdOtherPssKb` | {'int': 1340} |
| `trustAnchorsPssKb` | {'int': 1340} |
| `uaGovernorPssKb` | {'int': 1340} |
| `unrecognizedNodeProcesses` | {'int': 1340} |
| `unrecognizedNodePssKb` | {'int': 1340} |
| `unrecognizedOtherPssKb` | {'int': 1340} |
| `webBotAuthPssKb` | {'int': 1340} |
| `websockifyPssKb` | {'int': 1340} |
| `windowRouterPssKb` | {'int': 1340} |
| `x11vncPssKb` | {'int': 1340} |
| `xfcePanelPssKb` | {'int': 1340} |
| `xfwm4PssKb` | {'int': 1340} |
| `xvfbPssKb` | {'int': 1340} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 265} |
| `kind` | {'str': 265} |
| `source` | {'str': 265} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1340 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

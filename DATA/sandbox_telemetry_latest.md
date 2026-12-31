# sandbox_telemetry_parse — 2026-12-31 04:21:55 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=4117391 lines=5861
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 2657 |
| `process_role_sample` | 2657 |
| `store_fuse_start` | 535 |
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
| `chromeBrowserPssKb` | {'int': 2657} |
| `chromeGpuPssKb` | {'int': 2657} |
| `chromeOtherPssKb` | {'int': 2657} |
| `chromeProcesses` | {'int': 2657} |
| `chromeProfiles` | {'int': 2657} |
| `chromeRendererMaxPssKb` | {'int': 2657} |
| `chromeRendererPssKb` | {'int': 2657} |
| `chromeRenderers` | {'int': 2657} |
| `chromeTabs` | {'int': 2657} |
| `chromeTabsProbedProfiles` | {'int': 2657} |
| `chromeUtilityPssKb` | {'int': 2657} |
| `desktopPssKb` | {'int': 2657} |
| `hostPssKb` | {'int': 2657} |
| `initMode` | {'str': 2657} |
| `kind` | {'str': 2657} |
| `memAvailableKb` | {'int': 2657} |
| `memTotalKb` | {'int': 2657} |
| `memoryTuning` | {'bool': 2657} |
| `otherPssKb` | {'int': 2657} |
| `processes` | {'int': 2657} |
| `pssFallbackProcesses` | {'int': 2657} |
| `pssShmemKb` | {'int': 2657} |
| `shmemKb` | {'int': 2657} |
| `systemdProcesses` | {'int': 2657} |
| `systemdPssKb` | {'int': 2657} |
| `tmpfsDevShmKb` | {'int': 2657} |
| `tmpfsOtherKb` | {'int': 2657} |
| `tmpfsRunKb` | {'int': 2657} |
| `tmpfsRunUserKb` | {'int': 2657} |
| `tmpfsTailnetKb` | {'int': 2657} |
| `tmpfsTotalUsedKb` | {'int': 2657} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 2657} |
| `boundedLogPssKb` | {'int': 2657} |
| `boxNodeOtherPssKb` | {'int': 2657} |
| `boxSystemPssKb` | {'int': 2657} |
| `cookiePersistPssKb` | {'int': 2657} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 2657} |
| `desktopOtherPssKb` | {'int': 2657} |
| `egressTunnelPssKb` | {'int': 2657} |
| `execDaemonPrimaryPssKb` | {'int': 2657} |
| `execDaemonWindowProcesses` | {'int': 2657} |
| `execDaemonWindowPssKb` | {'int': 2657} |
| `exitWatchPssKb` | {'int': 2657} |
| `kind` | {'str': 2657} |
| `memoryTuning` | {'bool': 2657} |
| `memoryWatchPssKb` | {'int': 2657} |
| `picomPssKb` | {'int': 2657} |
| `playwrightServerPssKb` | {'int': 2657} |
| `playwrightWorkerPssKb` | {'int': 2657} |
| `sandHostPssKb` | {'int': 2657} |
| `sessionSyncPssKb` | {'int': 2657} |
| `storeFusePssKb` | {'int': 2657} |
| `supervisorPssKb` | {'int': 2657} |
| `systemdJournaldPssKb` | {'int': 2657} |
| `systemdOtherPssKb` | {'int': 2657} |
| `trustAnchorsPssKb` | {'int': 2657} |
| `uaGovernorPssKb` | {'int': 2657} |
| `unrecognizedNodeProcesses` | {'int': 2657} |
| `unrecognizedNodePssKb` | {'int': 2657} |
| `unrecognizedOtherPssKb` | {'int': 2657} |
| `webBotAuthPssKb` | {'int': 2657} |
| `websockifyPssKb` | {'int': 2657} |
| `windowRouterPssKb` | {'int': 2657} |
| `x11vncPssKb` | {'int': 2657} |
| `xfcePanelPssKb` | {'int': 2657} |
| `xfwm4PssKb` | {'int': 2657} |
| `xvfbPssKb` | {'int': 2657} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 535} |
| `kind` | {'str': 535} |
| `source` | {'str': 535} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=2657 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

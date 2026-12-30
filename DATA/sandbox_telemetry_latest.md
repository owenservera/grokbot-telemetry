# sandbox_telemetry_parse — 2026-12-30 07:48:03 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2789690 lines=3957
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1801 |
| `process_role_sample` | 1801 |
| `store_fuse_start` | 347 |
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
| `chromeBrowserPssKb` | {'int': 1801} |
| `chromeGpuPssKb` | {'int': 1801} |
| `chromeOtherPssKb` | {'int': 1801} |
| `chromeProcesses` | {'int': 1801} |
| `chromeProfiles` | {'int': 1801} |
| `chromeRendererMaxPssKb` | {'int': 1801} |
| `chromeRendererPssKb` | {'int': 1801} |
| `chromeRenderers` | {'int': 1801} |
| `chromeTabs` | {'int': 1801} |
| `chromeTabsProbedProfiles` | {'int': 1801} |
| `chromeUtilityPssKb` | {'int': 1801} |
| `desktopPssKb` | {'int': 1801} |
| `hostPssKb` | {'int': 1801} |
| `initMode` | {'str': 1801} |
| `kind` | {'str': 1801} |
| `memAvailableKb` | {'int': 1801} |
| `memTotalKb` | {'int': 1801} |
| `memoryTuning` | {'bool': 1801} |
| `otherPssKb` | {'int': 1801} |
| `processes` | {'int': 1801} |
| `pssFallbackProcesses` | {'int': 1801} |
| `pssShmemKb` | {'int': 1801} |
| `shmemKb` | {'int': 1801} |
| `systemdProcesses` | {'int': 1801} |
| `systemdPssKb` | {'int': 1801} |
| `tmpfsDevShmKb` | {'int': 1801} |
| `tmpfsOtherKb` | {'int': 1801} |
| `tmpfsRunKb` | {'int': 1801} |
| `tmpfsRunUserKb` | {'int': 1801} |
| `tmpfsTailnetKb` | {'int': 1801} |
| `tmpfsTotalUsedKb` | {'int': 1801} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1801} |
| `boundedLogPssKb` | {'int': 1801} |
| `boxNodeOtherPssKb` | {'int': 1801} |
| `boxSystemPssKb` | {'int': 1801} |
| `cookiePersistPssKb` | {'int': 1801} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1801} |
| `desktopOtherPssKb` | {'int': 1801} |
| `egressTunnelPssKb` | {'int': 1801} |
| `execDaemonPrimaryPssKb` | {'int': 1801} |
| `execDaemonWindowProcesses` | {'int': 1801} |
| `execDaemonWindowPssKb` | {'int': 1801} |
| `exitWatchPssKb` | {'int': 1801} |
| `kind` | {'str': 1801} |
| `memoryTuning` | {'bool': 1801} |
| `memoryWatchPssKb` | {'int': 1801} |
| `picomPssKb` | {'int': 1801} |
| `playwrightServerPssKb` | {'int': 1801} |
| `playwrightWorkerPssKb` | {'int': 1801} |
| `sandHostPssKb` | {'int': 1801} |
| `sessionSyncPssKb` | {'int': 1801} |
| `storeFusePssKb` | {'int': 1801} |
| `supervisorPssKb` | {'int': 1801} |
| `systemdJournaldPssKb` | {'int': 1801} |
| `systemdOtherPssKb` | {'int': 1801} |
| `trustAnchorsPssKb` | {'int': 1801} |
| `uaGovernorPssKb` | {'int': 1801} |
| `unrecognizedNodeProcesses` | {'int': 1801} |
| `unrecognizedNodePssKb` | {'int': 1801} |
| `unrecognizedOtherPssKb` | {'int': 1801} |
| `webBotAuthPssKb` | {'int': 1801} |
| `websockifyPssKb` | {'int': 1801} |
| `windowRouterPssKb` | {'int': 1801} |
| `x11vncPssKb` | {'int': 1801} |
| `xfcePanelPssKb` | {'int': 1801} |
| `xfwm4PssKb` | {'int': 1801} |
| `xvfbPssKb` | {'int': 1801} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 347} |
| `kind` | {'str': 347} |
| `source` | {'str': 347} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1801 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

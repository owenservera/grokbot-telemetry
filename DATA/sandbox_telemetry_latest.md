# sandbox_telemetry_parse — 2026-12-30 01:24:38 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2344136 lines=3332
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1513 |
| `process_role_sample` | 1513 |
| `store_fuse_start` | 298 |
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
| `chromeBrowserPssKb` | {'int': 1513} |
| `chromeGpuPssKb` | {'int': 1513} |
| `chromeOtherPssKb` | {'int': 1513} |
| `chromeProcesses` | {'int': 1513} |
| `chromeProfiles` | {'int': 1513} |
| `chromeRendererMaxPssKb` | {'int': 1513} |
| `chromeRendererPssKb` | {'int': 1513} |
| `chromeRenderers` | {'int': 1513} |
| `chromeTabs` | {'int': 1513} |
| `chromeTabsProbedProfiles` | {'int': 1513} |
| `chromeUtilityPssKb` | {'int': 1513} |
| `desktopPssKb` | {'int': 1513} |
| `hostPssKb` | {'int': 1513} |
| `initMode` | {'str': 1513} |
| `kind` | {'str': 1513} |
| `memAvailableKb` | {'int': 1513} |
| `memTotalKb` | {'int': 1513} |
| `memoryTuning` | {'bool': 1513} |
| `otherPssKb` | {'int': 1513} |
| `processes` | {'int': 1513} |
| `pssFallbackProcesses` | {'int': 1513} |
| `pssShmemKb` | {'int': 1513} |
| `shmemKb` | {'int': 1513} |
| `systemdProcesses` | {'int': 1513} |
| `systemdPssKb` | {'int': 1513} |
| `tmpfsDevShmKb` | {'int': 1513} |
| `tmpfsOtherKb` | {'int': 1513} |
| `tmpfsRunKb` | {'int': 1513} |
| `tmpfsRunUserKb` | {'int': 1513} |
| `tmpfsTailnetKb` | {'int': 1513} |
| `tmpfsTotalUsedKb` | {'int': 1513} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1513} |
| `boundedLogPssKb` | {'int': 1513} |
| `boxNodeOtherPssKb` | {'int': 1513} |
| `boxSystemPssKb` | {'int': 1513} |
| `cookiePersistPssKb` | {'int': 1513} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1513} |
| `desktopOtherPssKb` | {'int': 1513} |
| `egressTunnelPssKb` | {'int': 1513} |
| `execDaemonPrimaryPssKb` | {'int': 1513} |
| `execDaemonWindowProcesses` | {'int': 1513} |
| `execDaemonWindowPssKb` | {'int': 1513} |
| `exitWatchPssKb` | {'int': 1513} |
| `kind` | {'str': 1513} |
| `memoryTuning` | {'bool': 1513} |
| `memoryWatchPssKb` | {'int': 1513} |
| `picomPssKb` | {'int': 1513} |
| `playwrightServerPssKb` | {'int': 1513} |
| `playwrightWorkerPssKb` | {'int': 1513} |
| `sandHostPssKb` | {'int': 1513} |
| `sessionSyncPssKb` | {'int': 1513} |
| `storeFusePssKb` | {'int': 1513} |
| `supervisorPssKb` | {'int': 1513} |
| `systemdJournaldPssKb` | {'int': 1513} |
| `systemdOtherPssKb` | {'int': 1513} |
| `trustAnchorsPssKb` | {'int': 1513} |
| `uaGovernorPssKb` | {'int': 1513} |
| `unrecognizedNodeProcesses` | {'int': 1513} |
| `unrecognizedNodePssKb` | {'int': 1513} |
| `unrecognizedOtherPssKb` | {'int': 1513} |
| `webBotAuthPssKb` | {'int': 1513} |
| `websockifyPssKb` | {'int': 1513} |
| `windowRouterPssKb` | {'int': 1513} |
| `x11vncPssKb` | {'int': 1513} |
| `xfcePanelPssKb` | {'int': 1513} |
| `xfwm4PssKb` | {'int': 1513} |
| `xvfbPssKb` | {'int': 1513} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 298} |
| `kind` | {'str': 298} |
| `source` | {'str': 298} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1513 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

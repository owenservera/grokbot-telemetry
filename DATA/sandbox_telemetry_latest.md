# sandbox_telemetry_parse — 2026-12-29 06:36:30 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=1105627 lines=1580
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 713 |
| `process_role_sample` | 713 |
| `store_fuse_start` | 146 |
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
| `chromeBrowserPssKb` | {'int': 713} |
| `chromeGpuPssKb` | {'int': 713} |
| `chromeOtherPssKb` | {'int': 713} |
| `chromeProcesses` | {'int': 713} |
| `chromeProfiles` | {'int': 713} |
| `chromeRendererMaxPssKb` | {'int': 713} |
| `chromeRendererPssKb` | {'int': 713} |
| `chromeRenderers` | {'int': 713} |
| `chromeTabs` | {'int': 713} |
| `chromeTabsProbedProfiles` | {'int': 713} |
| `chromeUtilityPssKb` | {'int': 713} |
| `desktopPssKb` | {'int': 713} |
| `hostPssKb` | {'int': 713} |
| `initMode` | {'str': 713} |
| `kind` | {'str': 713} |
| `memAvailableKb` | {'int': 713} |
| `memTotalKb` | {'int': 713} |
| `memoryTuning` | {'bool': 713} |
| `otherPssKb` | {'int': 713} |
| `processes` | {'int': 713} |
| `pssFallbackProcesses` | {'int': 713} |
| `pssShmemKb` | {'int': 713} |
| `shmemKb` | {'int': 713} |
| `systemdProcesses` | {'int': 713} |
| `systemdPssKb` | {'int': 713} |
| `tmpfsDevShmKb` | {'int': 713} |
| `tmpfsOtherKb` | {'int': 713} |
| `tmpfsRunKb` | {'int': 713} |
| `tmpfsRunUserKb` | {'int': 713} |
| `tmpfsTailnetKb` | {'int': 713} |
| `tmpfsTotalUsedKb` | {'int': 713} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 713} |
| `boundedLogPssKb` | {'int': 713} |
| `boxNodeOtherPssKb` | {'int': 713} |
| `boxSystemPssKb` | {'int': 713} |
| `cookiePersistPssKb` | {'int': 713} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 713} |
| `desktopOtherPssKb` | {'int': 713} |
| `egressTunnelPssKb` | {'int': 713} |
| `execDaemonPrimaryPssKb` | {'int': 713} |
| `execDaemonWindowProcesses` | {'int': 713} |
| `execDaemonWindowPssKb` | {'int': 713} |
| `exitWatchPssKb` | {'int': 713} |
| `kind` | {'str': 713} |
| `memoryTuning` | {'bool': 713} |
| `memoryWatchPssKb` | {'int': 713} |
| `picomPssKb` | {'int': 713} |
| `playwrightServerPssKb` | {'int': 713} |
| `playwrightWorkerPssKb` | {'int': 713} |
| `sandHostPssKb` | {'int': 713} |
| `sessionSyncPssKb` | {'int': 713} |
| `storeFusePssKb` | {'int': 713} |
| `supervisorPssKb` | {'int': 713} |
| `systemdJournaldPssKb` | {'int': 713} |
| `systemdOtherPssKb` | {'int': 713} |
| `trustAnchorsPssKb` | {'int': 713} |
| `uaGovernorPssKb` | {'int': 713} |
| `unrecognizedNodeProcesses` | {'int': 713} |
| `unrecognizedNodePssKb` | {'int': 713} |
| `unrecognizedOtherPssKb` | {'int': 713} |
| `webBotAuthPssKb` | {'int': 713} |
| `websockifyPssKb` | {'int': 713} |
| `windowRouterPssKb` | {'int': 713} |
| `x11vncPssKb` | {'int': 713} |
| `xfcePanelPssKb` | {'int': 713} |
| `xfwm4PssKb` | {'int': 713} |
| `xvfbPssKb` | {'int': 713} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 146} |
| `kind` | {'str': 146} |
| `source` | {'str': 146} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=713 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects

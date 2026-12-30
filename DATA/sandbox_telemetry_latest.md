# sandbox_telemetry_parse — 2026-12-30 03:04:21 CET
- Log: `/tmp/sand-box-telemetry.log` bytes=2454070 lines=3487
## kind counts
| kind | count |
|------|------:|
| `memory_sample` | 1584 |
| `process_role_sample` | 1584 |
| `store_fuse_start` | 311 |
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
| `chromeBrowserPssKb` | {'int': 1584} |
| `chromeGpuPssKb` | {'int': 1584} |
| `chromeOtherPssKb` | {'int': 1584} |
| `chromeProcesses` | {'int': 1584} |
| `chromeProfiles` | {'int': 1584} |
| `chromeRendererMaxPssKb` | {'int': 1584} |
| `chromeRendererPssKb` | {'int': 1584} |
| `chromeRenderers` | {'int': 1584} |
| `chromeTabs` | {'int': 1584} |
| `chromeTabsProbedProfiles` | {'int': 1584} |
| `chromeUtilityPssKb` | {'int': 1584} |
| `desktopPssKb` | {'int': 1584} |
| `hostPssKb` | {'int': 1584} |
| `initMode` | {'str': 1584} |
| `kind` | {'str': 1584} |
| `memAvailableKb` | {'int': 1584} |
| `memTotalKb` | {'int': 1584} |
| `memoryTuning` | {'bool': 1584} |
| `otherPssKb` | {'int': 1584} |
| `processes` | {'int': 1584} |
| `pssFallbackProcesses` | {'int': 1584} |
| `pssShmemKb` | {'int': 1584} |
| `shmemKb` | {'int': 1584} |
| `systemdProcesses` | {'int': 1584} |
| `systemdPssKb` | {'int': 1584} |
| `tmpfsDevShmKb` | {'int': 1584} |
| `tmpfsOtherKb` | {'int': 1584} |
| `tmpfsRunKb` | {'int': 1584} |
| `tmpfsRunUserKb` | {'int': 1584} |
| `tmpfsTailnetKb` | {'int': 1584} |
| `tmpfsTotalUsedKb` | {'int': 1584} |

### `process_role_sample`

| key | types |
|-----|-------|
| `boundedLogProcesses` | {'int': 1584} |
| `boundedLogPssKb` | {'int': 1584} |
| `boxNodeOtherPssKb` | {'int': 1584} |
| `boxSystemPssKb` | {'int': 1584} |
| `cookiePersistPssKb` | {'int': 1584} **REDACT values** |
| `daemonSupervisorPssKb` | {'int': 1584} |
| `desktopOtherPssKb` | {'int': 1584} |
| `egressTunnelPssKb` | {'int': 1584} |
| `execDaemonPrimaryPssKb` | {'int': 1584} |
| `execDaemonWindowProcesses` | {'int': 1584} |
| `execDaemonWindowPssKb` | {'int': 1584} |
| `exitWatchPssKb` | {'int': 1584} |
| `kind` | {'str': 1584} |
| `memoryTuning` | {'bool': 1584} |
| `memoryWatchPssKb` | {'int': 1584} |
| `picomPssKb` | {'int': 1584} |
| `playwrightServerPssKb` | {'int': 1584} |
| `playwrightWorkerPssKb` | {'int': 1584} |
| `sandHostPssKb` | {'int': 1584} |
| `sessionSyncPssKb` | {'int': 1584} |
| `storeFusePssKb` | {'int': 1584} |
| `supervisorPssKb` | {'int': 1584} |
| `systemdJournaldPssKb` | {'int': 1584} |
| `systemdOtherPssKb` | {'int': 1584} |
| `trustAnchorsPssKb` | {'int': 1584} |
| `uaGovernorPssKb` | {'int': 1584} |
| `unrecognizedNodeProcesses` | {'int': 1584} |
| `unrecognizedNodePssKb` | {'int': 1584} |
| `unrecognizedOtherPssKb` | {'int': 1584} |
| `webBotAuthPssKb` | {'int': 1584} |
| `websockifyPssKb` | {'int': 1584} |
| `windowRouterPssKb` | {'int': 1584} |
| `x11vncPssKb` | {'int': 1584} |
| `xfcePanelPssKb` | {'int': 1584} |
| `xfwm4PssKb` | {'int': 1584} |
| `xvfbPssKb` | {'int': 1584} |

### `store_fuse_start`

| key | types |
|-----|-------|
| `initialMountEmpty` | {'bool': 311} |
| `kind` | {'str': 311} |
| `source` | {'str': 311} |

## redaction summary

- `process_role_sample.cookiePersistPssKb` type=int seen=1584 (values omitted)

## policy

- Omit values for keys matching token|secret|password|cookie|credential|bearer|otp|seedCookies
- Emit only kind counts, key names, value types, and numeric aggregates
- Do not copy cookie payloads or auth material even if present as ints/objects
